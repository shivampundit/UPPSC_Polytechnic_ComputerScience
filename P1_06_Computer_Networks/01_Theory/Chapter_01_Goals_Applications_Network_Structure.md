# Chapter 01: Goals, Applications & Network Structure

## 1. Chapter Objective
Build a strong foundation on why computer networks exist, what problems they solve, where they are used, and how they are structured (layers, components, and topologies) for reliable communication.

## 2. Why Networking Matters
- **Resource sharing:** Share printers, storage, GPUs, and specialized devices across users.
- **Communication:** Email, messaging, collaboration platforms, video conferencing.
- **Scalability:** Add users and services without redesigning systems.
- **Reliability:** Redundant paths and protocols keep services alive during failures.
- **Economic efficiency:** Centralized infrastructure reduces cost per user.

## 3. Real-World Applications
- **Enterprise IT:** LANs in offices, Active Directory, shared storage (NAS/SAN), VoIP.
- **Data Centers & Cloud:** East–west traffic, microservices, load balancers, VPNs.
- **Internet services:** Web, DNS, CDN delivery, streaming media.
- **IoT & Edge:** Sensor networks, smart homes, industrial control (SCADA).
- **Mobile & Wireless:** Wi‑Fi, 4G/5G, handover, roaming, mobile backhaul.
- **High-performance computing:** Cluster interconnects (InfiniBand), MPI, RDMA.

## 4. Network Performance Goals
- **Throughput (goodput):** Useful bits delivered per unit time.
- **Latency:** Time from send to receive (propagation + transmission + queueing + processing).
- **Jitter:** Variability in latency; critical for voice/video.
- **Packet loss:** Due to congestion or errors; impacts TCP retransmissions and QoS.
- **Availability:** Uptime and resilience via redundancy and fast reroute.

## 5. Fundamental Building Blocks
- **Hosts:** End systems (clients, servers, phones, sensors).
- **Switches/Bridges:** Layer‑2 devices forwarding frames based on MAC addresses.
- **Routers:** Layer‑3 forwarding based on IP prefixes; run routing protocols (OSPF, BGP).
- **Access points:** Wireless connectivity, authentication, roaming.
- **Firewalls/NAT:** Policy enforcement, address translation, segmentation.
- **Load balancers:** Distribute traffic across redundant servers (L4/L7).
- **Links & media:** Copper (UTP), fiber (SMF/MMF), wireless (802.11, 5G), satellite.

## 6. Layered Architecture Overview
Networking stacks organize functionality into layers to separate concerns and enable interoperability.

### OSI Model (7 layers)
1. **Physical:** Bits on wire/air; signaling, connectors, modulation.
2. **Data Link:** Framing, MAC addressing, error detection (Ethernet, 802.11).
3. **Network:** Logical addressing, routing (IP, ICMP).
4. **Transport:** End‑to‑end reliability and multiplexing (TCP, UDP, QUIC).
5. **Session:** Dialog control, checkpoints (rarely separate in TCP/IP).
6. **Presentation:** Syntax/semantics, compression/encryption (TLS, codecs).
7. **Application:** Protocols used by apps (HTTP, SMTP, DNS, FTP, SSH).

### TCP/IP Stack (4–5 layers)
- **Link** (Physical + Data Link), **Internet** (IP), **Transport** (TCP/UDP/QUIC), **Application** (HTTP/DNS/etc).

## 7. Addressing & Naming
- **MAC addresses:** Layer‑2 hardware identifiers; used in local networks.
- **IP addresses:** Layer‑3 logical identifiers; IPv4 (32‑bit), IPv6 (128‑bit).
- **Subnets/CIDR:** Prefix‑length routing; e.g., 10.1.0.0/16.
- **DNS:** Hierarchical naming translating hostnames to IP addresses.

## 8. Switching & Routing Basics
- **Layer‑2 switching:** Builds CAM tables; forwards frames within a broadcast domain; uses STP/RSTP to avoid loops.
- **Layer‑3 routing:** Forwards packets across networks; uses dynamic routing (OSPF for intra‑domain, BGP for inter‑domain) and static routes for simplicity.
- **NAT & PAT:** Map private addresses to public; conserves IPv4 space and adds a policy boundary.

## 9. Topologies & Design Patterns
- **Bus:** Simple shared medium; legacy LANs; poor scalability.
- **Ring:** Deterministic access (Token Ring); resilient with dual rings.
- **Star:** Central switch; common in Ethernet LANs.
- **Mesh:** Multiple redundant paths; typical in data centers and ISPs.
- **Leaf‑Spine:** Modern data center fabric; equal‑cost multipath (ECMP) provides uniform latency.
- **WAN designs:** Hub‑and‑spoke, full/partial mesh via MPLS/SD‑WAN.

## 10. Reliability & QoS
- **Redundancy:** Dual power, dual links, HSRP/VRRP, ECMP, link aggregation (LACP).
- **QoS:** Classification, marking (DSCP), queuing (WFQ/CBWFQ), shaping/policing to prioritize voice/video and critical apps.
- **Congestion control:** TCP (AIMD), Active Queue Management (RED/CoDel), flow control.

## 11. Security Foundations
- **Segmentation:** VLANs, VRFs, subnets to isolate traffic.
- **Access control:** ACLs, firewalls, zero‑trust principles.
- **Encryption:** TLS/IPsec/WPA3 safeguard data in transit.
- **Monitoring:** IDS/IPS, logs, NetFlow, SIEM for detection and response.

## 12. Example: Small Enterprise LAN
```
Internet ──[ISP]── FW/NAT ── Core L3 Switch ── Access L2 Switches ── Users/Printers/APs
								 │
							 Servers (DNS/DHCP, Web, Files) in DMZ/Internal VLANs
```
- Separate VLANs: `Users (10.10.10.0/24)`, `Servers (10.10.20.0/24)`, `Voice (10.10.30.0/24)`
- Inter‑VLAN routing at core; ACLs control east‑west access; APs bridge wireless to VLANs.

## 13. Key Terms
- **Bandwidth, latency, jitter, MTU, MSS, duplex, collision domain, broadcast domain, ARP, ICMP, DHCP, DNS, VLAN, STP, OSPF, BGP, NAT, ACL**

## 14. Quick Revision
- Goals: sharing, communication, scalability, reliability, efficiency.
- Layers: OSI vs TCP/IP; who does what.
- Devices: switch vs router; L2 vs L3.
- Topologies: star, mesh, leaf‑spine; pros/cons.
- QoS and security basics: why and how.

## 15. Advanced Notes: Latency, Throughput, and BDP
- Total one‑way latency ≈ processing + queuing + transmission + propagation.
- Transmission delay (s) = size (bits) / bandwidth (bits/s). Propagation ≈ distance / (2×10^8 m/s in fiber).
- Bandwidth–Delay Product (BDP) = bandwidth × RTT quantifies in‑flight data needed for full utilization.
- Goodput < throughput when headers, handshakes, retransmissions, or encryption overheads dominate; structure apps to minimize round trips and batch small objects.

### 15.1 Queueing Behavior (Intuition)
- As utilization ρ approaches 1, average queuing delay increases rapidly (e.g., M/M/1). Keep headroom and use active queue management (AQM) to curb bufferbloat.
- Latency‑sensitive apps prefer shallow buffers + AQMs; bulk transfers prefer larger BDP‑matching windows.

### 15.2 Topologies for Scale
- Leaf–spine/Clos provides predictable bisection bandwidth; ECMP hashes flows across equal‑cost paths; beware of polarization with few elephant flows.
- Multi‑homing and anycast improve resilience and latency for public services (e.g., DNS, CDN POPs).

## 16. Advanced Notes: Naming, Addressing, and Resolution
- Names (DNS) map to addresses (IP); ARP/ND bind IP→MAC; routing maps prefix→next hop.
- Caches at each step (resolver/host ARP cache/router FIB) reduce latency and chatter; stale entries affect reachability and performance.

## 17. Measurement & Observability Essentials
- Measure DNS, TCP connect, TLS handshake, TTFB, download, render; correlate client and server traces.
- RED/USE: Rate/Errors/Duration and Utilization/Saturation/Errors guide capacity planning and bottleneck triage.

