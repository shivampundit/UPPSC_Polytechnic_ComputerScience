# Chapter 06: Network Layer, Routing & Congestion

## 1. Chapter Objective
Master network layer concepts: IP addressing/subnetting/CIDR, forwarding vs routing (longest‑prefix match), core routing algorithms (distance‑vector and link‑state), interior vs exterior routing (RIP/OSPF/BGP), ICMP and NAT, and congestion control (queue management, ECN, QoS).

## 2. Forwarding vs Routing
- **Forwarding:** Per‑packet decision at routers using FIB (Forwarding Information Base) via longest‑prefix match.
- **Routing:** Protocols compute paths and populate RIB/FIB by exchanging topology or distance information.

## 3. IP Addressing & Subnetting
- **IPv4:** 32‑bit addresses, written as dotted decimal (e.g., 10.1.2.3/24).
- **Subnet mask & CIDR:** Prefix length denotes network bits; `/24` → mask 255.255.255.0.
- **Private ranges:** 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16; used behind NAT.
- **IPv6:** 128‑bit addresses (e.g., 2001:db8::/32); simplified aggregation; no NAT needed but often used.

### 3.1 Subnetting Example
- Given 192.168.10.0/24, need 4 subnets with ≥ 50 hosts.
	- Host bits: 8 → need ≥ 6 bits (2^6−2=62 hosts). Subnet bits = 2 (4 subnets).
	- New prefix: `/26` → subnets: 192.168.10.0/26, .64/26, .128/26, .192/26.

## 4. Longest‑Prefix Match (LPM)
- Router chooses the route with the most specific prefix that matches destination.
- Example order: match `/32` over `/24` over `/16`; default route `0.0.0.0/0` used when no specific match.

## 5. Routing Algorithms

### 5.1 Distance‑Vector (Bellman‑Ford)
- Each router maintains a vector of distances to all destinations; exchanges with neighbors periodically.
- **Update rule:** $D(i, x) = \min_j\{ c(i,j) + D(j,x) \}$ where $c(i,j)$ is link cost to neighbor $j$.
- **Features:** Simple; count‑to‑infinity problem; uses split horizon/poison reverse to mitigate loops.
- **Protocol:** RIP (hop count metric, max 15 hops).

### 5.2 Link‑State (Dijkstra)
- Routers flood link‑state advertisements (LSAs) to build a full topology; then compute shortest paths.
- **Dijkstra’s algorithm:** Repeatedly pick unvisited node with lowest tentative distance; update neighbors.
- **Complexity:** $O(E \log V)$ with binary heap.
- **Protocol:** OSPF/IS‑IS; supports areas, hierarchical design, multiple metrics.

## 6. Interior vs Exterior Routing
- **IGP (Interior Gateway Protocol):** Within an AS (RIP, OSPF, IS‑IS).
- **EGP (Exterior Gateway Protocol):** Between ASes; **BGP** is path‑vector (policy‑based) carrying AS‑paths and attributes.
- **BGP highlights:** Best‑path selection uses attributes (LOCAL_PREF, AS_PATH, MED, ORIGIN, eBGP/iBGP). Implements policy, not shortest metric.

## 7. Congestion & Queue Management
- **Congestion:** Too much traffic for available resources → queue buildup, delay, loss.
- **Buffers & queues:** Output queues per interface; scheduling determines which packet is sent next.

### 7.1 AQM (Active Queue Management)
- **Tail‑drop:** Drops when buffer full → global synchronization in TCP.
- **RED (Random Early Detection):** Probabilistic early drops based on average queue length to signal congestion before full.
- **CoDel:** Time‑based control to combat bufferbloat, dropping when sojourn times exceed a target.
- **ECN:** Explicit Congestion Notification marks packets instead of dropping; endpoints react by reducing rate.

### 7.2 Scheduling & QoS
- **Queuing disciplines:** FIFO, priority, WFQ/CBWFQ, DRR.
- **Classification/marking:** DSCP/CoS tags; policy decides priority/handling.
- **Shaping vs policing:** Shaping smooths bursts; policing drops/exceeds or marks.

## 8. NAT & ICMP
- **NAT/PAT:** Translate private IPs to public; preserves IPv4 space; complicates end‑to‑end connectivity.
- **ICMP:** Control messages (echo request/reply, destination unreachable, time exceeded); used for diagnostics (ping, traceroute).

## 9. Route Summarization & Hierarchy
- Aggregate prefixes (e.g., summarize 10.1.0.0/16 and 10.2.0.0/16 as 10.0.0.0/14) to reduce routing table size.
- OSPF areas (backbone area 0) enable hierarchical scaling; ABRs summarize between areas.

## 10. Example Walkthrough
- **Enterprise edge:** Default route to ISP; internal OSPF across core/distribution; summarize remote site prefixes; NAT at firewall for Internet access.
- **Traffic flow:** Host → default gateway → LPM across core → NAT/firewall → upstream ISP → Internet.

## 11. Key Terms
- **FIB/RIB, LPM, RIP, OSPF, BGP, LSA, AS‑PATH, ECN, RED, CoDel, DSCP, NAT, PAT, ICMP, ABR, summarization**

## 12. Quick Revision
- Forwarding vs routing; LPM selection.
- Distance‑vector vs link‑state; pros/cons and typical protocols.
- Congestion management: AQM, ECN, queuing disciplines.
- NAT and ICMP roles; summarization for scale.

## 13. Advanced Notes: Routing and Congestion
- OSPF: link‑state with areas; LSAs flood within scope; ABRs summarize between areas; SPF (Dijkstra) builds shortest‑path tree; ECMP used for multiple equal costs.
- BGP: path‑vector; attributes (AS‑PATH, LOCAL_PREF, MED, communities) drive policy; iBGP full‑mesh mitigated by route reflectors; prefer shortest AS‑PATH then tie‑breakers.
- Prefix planning: summarize to reduce FIB/RIB sizes; avoid overlapping ambiguous routes—LPM resolves conflicts deterministically.

### 13.1 QoS and AQM Pipeline
- Classification/marking at ingress (DSCP); metering/policing; shaping; scheduling (WFQ/DRR/PQ); AQM (RED/CoDel/PIE) to signal congestion early.
- ECN bits (ECT(0/1), CE) in IP: routers mark CE instead of dropping; TCP echoes ECN and reduces cwnd; improves latency under load.

