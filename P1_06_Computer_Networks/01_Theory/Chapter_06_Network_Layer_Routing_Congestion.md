# Chapter 6: Network Layer — Routing and Congestion Control

## Network Layer Functions

| Function | Description |
|---|---|
| **Routing** | Determine the best path from source to destination |
| **Forwarding** | Move packets from input to correct output port based on routing table |
| **Logical addressing** | IP addressing — unique identification across networks |
| **Fragmentation/Reassembly** | Split large packets to fit link MTU |
| **Congestion control** | Prevent network overload |

---

## Routing Algorithms

### Classification

| Type | Description | Examples |
|---|---|---|
| **Static (non-adaptive)** | Routes computed offline, do not change | Shortest path, flooding |
| **Dynamic (adaptive)** | Routes updated based on current network state | Distance vector, link state |
| **Centralized** | Single node computes all routes | SDN controller |
| **Distributed** | Each router computes its own routes | RIP, OSPF |

---

### Distance Vector Routing (Bellman-Ford)

Each router maintains a **distance vector** — estimated cost to every destination.

**Algorithm:**
1. Initialize: distance to self = 0, all others = ∞
2. Periodically send distance vector to neighbors
3. On receiving neighbor's vector, update:

$$D_x(y) = \min_v \{ c(x,v) + D_v(y) \}$$

where $c(x,v)$ = cost of link from x to neighbor v, $D_v(y)$ = neighbor v's distance to y.

**Worked Example:**

```
Network:  A --1-- B --2-- C
          |               |
          4               1
          |               |
          D ------3------ E
```

Router A's table after convergence:

| Dest | Cost | Next Hop |
|---|---|---|
| B | 1 | B |
| C | 3 | B |
| D | 4 | D |
| E | 4 | B |

**Count-to-infinity problem:** When a link goes down, routers may slowly increment distances. Solutions:
- **Split horizon:** Don't advertise route back to the router it was learned from
- **Poison reverse:** Advertise the route back with cost ∞
- **Triggered updates:** Send update immediately when table changes

### Link State Routing (Dijkstra's Algorithm)

Each router:
1. Discovers neighbors using HELLO packets
2. Measures link costs (delay, bandwidth)
3. Builds **Link State Packet (LSP)** with neighbor info
4. Floods LSP to all routers (reliable flooding)
5. Each router constructs complete network topology graph
6. Runs **Dijkstra's shortest path** algorithm

**Dijkstra's Algorithm:**

```
S = {source}
D[source] = 0, D[all others] = ∞

While S ≠ all nodes:
    u = node not in S with minimum D[u]
    Add u to S
    For each neighbor v of u not in S:
        if D[u] + cost(u,v) < D[v]:
            D[v] = D[u] + cost(u,v)
            Next[v] = u
```

### Routing Protocol Comparison

| Feature | Distance Vector | Link State |
|---|---|---|
| Algorithm | Bellman-Ford | Dijkstra |
| Knowledge | Only neighbors' distances | Full topology |
| Updates sent to | Neighbors only | All routers (flooding) |
| Update content | Entire routing table | Link state packets |
| Convergence | Slow | Fast |
| CPU/Memory | Low | Higher |
| Count-to-infinity | Yes (requires mitigation) | No |
| Protocols | RIP, BGP (path vector) | OSPF, IS-IS |

### Routing Protocols

| Protocol | Type | Metric | Scope |
|---|---|---|---|
| **RIP** | Distance vector | Hop count (max 15) | Intra-domain (small networks) |
| **OSPF** | Link state | Cost (bandwidth-based) | Intra-domain (large networks) |
| **BGP** | Path vector | AS path attributes, policies | Inter-domain (Internet backbone) |
| **EIGRP** | Hybrid (advanced DV) | Composite (bandwidth, delay) | Intra-domain (Cisco) |

---

## Congestion Control

### Causes and Effects

```
                   ← Congestion region →
  Throughput  │         ___________
              │        /           \  ← Collapse
              │       /             \
              │      /               \
              │     /                 \
              │    /   Ideal: throughput
              │   /    = offered load
              └──/─────────────────────── Offered Load
```

Congestion occurs when offered load exceeds network capacity → increased delay, packet loss, retransmissions create positive feedback loop.

### Congestion Control Approaches

| Approach | Layer | Description |
|---|---|---|
| **Open-loop** | Prevention | Design to prevent congestion (admission control, traffic shaping) |
| **Closed-loop** | Reaction | Detect and respond to congestion |

### Traffic Shaping

| Technique | Description |
|---|---|
| **Leaky Bucket** | Packets enter bucket; drain at constant rate. Smooths bursty traffic. Bucket overflow = packet drop |
| **Token Bucket** | Tokens generated at rate $r$; bucket holds up to $b$ tokens. Packet transmission consumes a token. Allows bursts up to $b$ |

```
Leaky Bucket:               Token Bucket:
  Packets in                  Tokens generated at rate r
      ↓                            ↓
  ┌─────────┐               ┌─────────────┐
  │ Bucket  │               │Token Bucket │
  │(buffer) │               │ (max b)     │
  └────┬────┘               └──────┬──────┘
       │                           │
  Constant rate out          Tokens consumed when
                             packets transmitted
```

| Feature | Leaky Bucket | Token Bucket |
|---|---|---|
| Output rate | Constant | Variable (up to burst) |
| Burst handling | No bursts allowed | Allows burst up to $b$ |
| Idle accumulation | No | Yes (saves tokens) |
| Max burst size | — | $b$ tokens |

### Congestion Control in TCP

TCP uses end-to-end congestion control:

| Phase | Description | Window Growth |
|---|---|---|
| **Slow Start** | Start with cwnd = 1 MSS; double each RTT | Exponential |
| **Congestion Avoidance** | After reaching ssthresh; increment by 1 MSS per RTT | Linear |
| **Fast Retransmit** | On 3 duplicate ACKs, retransmit without waiting for timeout | — |
| **Fast Recovery** | After fast retransmit, set ssthresh = cwnd/2, cwnd = ssthresh | — |

```
cwnd (MSS)
  16 |              *
     |            *   *
   8 |          *       *
     |        *           * ← Timeout: ssthresh = cwnd/2
   4 |      *               *      cwnd = 1
     |    *                   *
   2 |  *                       *
     |*                           *
   1 |*─────────────────────────────*──→
     └──────────────────────────────── RTT
      Slow Start │ Cong. Avoidance │ SS
```
