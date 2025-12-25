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

## 15. Exam Tips
- Be able to map real protocols to OSI/TCP/IP layers.
- Contrast switching vs routing; explain when each is used.
- Draw and label a small LAN with VLANs, NAT, and routing.
- Define throughput vs latency vs jitter; relate to application QoS.

## 16. Practice Questions
1. Explain the need for layered architectures in networking with examples.
2. Compare star, ring, mesh, and leaf‑spine topologies for scalability and resilience.
3. Describe the role of routers and switches in a campus network and how they interact.
4. What mechanisms provide QoS for voice traffic on a converged network?
5. How do DNS and NAT differ in purpose and operation?
