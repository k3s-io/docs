---
title: Architecture
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

### Servers and Agents

* A server node is defined as a host running the `k3s server` command, with control-plane and datastore components managed by K3s.
* An agent node is defined as a host running the `k3s agent` command, without any datastore or control-plane components.
* Both servers and agents run the kubelet, container runtime, and CNI. See the [Advanced Options](./advanced.md#running-agentless-servers-experimental) documentation for more information on running agentless servers.

![](/img/how-it-works-k3s-revised.svg)

### Single-server Setup with an Embedded DB

The following diagram shows an example of a cluster that has a single-node K3s server with an embedded SQLite database.

In this configuration, each agent node is registered to the same server node. A K3s user can manipulate Kubernetes resources by calling the K3s API on the server node.

<ThemedImage
  alt="K3s Architecture with a Single Server"
  sources={{
    light: useBaseUrl('/img/k3s-architecture-single-server.svg'),
    dark: useBaseUrl('/img/k3s-architecture-single-server-dark.svg'),
  }}
/>

### High-Availability K3s

Single server clusters can meet a variety of use cases, but for environments where uptime of the Kubernetes control plane is critical, you can run K3s in an HA configuration. An HA K3s cluster comprises:

<Tabs>
<TabItem value="Embedded DB">

* Three or more **server nodes** that will serve the Kubernetes API and run other control plane services
* An **embedded etcd datastore** (as opposed to the embedded SQLite datastore used in single-server setups)


<ThemedImage
  alt="K3s Architecture with High-availability Servers"
  sources={{
    light: useBaseUrl('/img/k3s-architecture-ha-embedded.svg'),
    dark: useBaseUrl('/img/k3s-architecture-ha-embedded-dark.svg'),
}} />

</TabItem>
<TabItem value="External DB">

* Two or more **server nodes** that will serve the Kubernetes API and run other control plane services
* An **external datastore** (such as MySQL, PostgreSQL, or etcd)

<ThemedImage
  alt="K3s Architecture with High-availability Servers and an External DB"
  sources={{
    light: useBaseUrl('/img/k3s-architecture-ha-external.svg'),
    dark: useBaseUrl('/img/k3s-architecture-ha-external-dark.svg'),
}} />

</TabItem>
</Tabs>

### Fixed Registration Address for Agent Nodes

In the high-availability server configuration, each node can also register with the Kubernetes API by using a fixed registration address, as shown in the diagram below.

After registration, the agent nodes establish a connection directly to one of the server nodes.

<ThemedImage
  alt="Agent Registration HA"
  sources={{
    light: useBaseUrl('/img/k3s-production-setup.svg'),
    dark: useBaseUrl('/img/k3s-production-setup-dark.svg'),
  }}
/>

### How Agent Node Registration Works

#### Agent load-balancer

Agent nodes are registered with a websocket connection initiated by the `k3s agent` process, and the connection is maintained by a client-side load balancer running as part of the agent process.
Initially, the agent connects to the supervisor (and kube-apiserver) via the local load-balancer on port 6443.
The load-balancer maintains a dynamic list of server endpoints, and uses these as the back-end target pool for the local load-balancer.
The default (and initially only) endpoint is seeded by the hostname from the `--server` address. 
Once connected to the cluster, the agent retrieves a list of kube-apiserver addresses from the Kubernetes service endpoint list in the default namespace.
Endpoint addresses are synced to the load-balancer, which then maintains stable connections to all servers in the cluster, providing a connection to the kube-apiserver that tolerates outages of individual servers.

The load-balancer selects a server for each new connection according to the policy set by the `--apiserver-lb-policy` agent flag:

| Value | Effect |
| ----- | ------ |
| `first` (default) | All connections are sent to the same server. If that server fails, its connections are closed and new connections are sent to another server, preferring one that has recently recovered. |
| `weighted-random` | Each new connection is sent to a healthy server selected at random. A server that has recently recovered is twice as likely to be selected. |

The flag is set on each node individually, and has no effect on servers that run the kube-apiserver, as they connect to the local apiserver directly.

:::info Version Gate
The `apiserver-lb-policy` flag is available as of the December 2026 K3s releases: v1.38.0+k3s1, v1.37.4+k3s1, v1.36.8+k3s1, and v1.35.12+k3s1.
:::

#### Node-password secrets

Agents register to the cluster using the join token as credentials, along with a randomly generated password for the node.
The agent stores its selected password locally at `/etc/rancher/node/password`, and the cluster stores a hash of the password in a Kubernetes secret.
Node password secrets are stored in the `kube-system` namespace with names using the template `<node-name>.node-password.k3s`.
In order to protect the integrity of node identities, any subsequent attempts to re-register or obtain certificates for a node that has a node password secret must use the same password.

Creation of node password secrets fails open, to allow recovery from outages affecting validating webhooks.
Nodes must be allowed to join even during an outage so that pods for the webhook can be started.
Once the outage is resolved, creation of node password secrets is resumed.

Node password secrets are deleted when their owning node resource is deleted.
Node password secrets that never had an owning node resource created are periodically garbage-collected.

If the `/etc/rancher/node` directory of an agent is removed, or you wish to rejoin a node using an existing name, the node should be deleted from the cluster.
This will clean up both the old node entry, and the node password secret, and allow the node to (re)join the cluster.

If you frequently reuse hostnames, but are unable to remove the node password secrets, a unique node ID can be automatically appended to the hostname by launching K3s servers or agents using the `--with-node-id` flag.
When enabled, the node ID is also stored in `/etc/rancher/node/`.
