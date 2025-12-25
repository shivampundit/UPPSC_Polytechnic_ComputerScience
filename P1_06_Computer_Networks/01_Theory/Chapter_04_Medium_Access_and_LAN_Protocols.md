# Chapter 04: Medium Access & LAN Protocols

## 1. Chapter Objective
Understand how multiple stations share a common medium (MAC), compare key medium access methods (ALOHA family, CSMA/CD, CSMA/CA), and learn core LAN protocol behaviors and framing (IEEE 802.3 Ethernet, IEEE 802.11 Wi‑Fi, FDDI). Apply concepts to LAN design: collision/broadcast domains, VLANs, duplexing, and backoff.

## 2. MAC Layer Motivation
- **Shared medium problem:** Many hosts want to transmit; collisions corrupt frames and waste capacity.
- **Goals:** Efficient utilization, fairness, low delay/jitter for time‑sensitive traffic, scalability.

## 3. Channel Allocation Approaches
- **Static (fixed assignment):** Time/Frequency/Code division; predictable QoS; less flexible.
- **Dynamic (contention based):** Stations compete to send when they have data; higher efficiency for bursty traffic.

## 4. ALOHA Family (Historical Foundations)
- **Pure ALOHA:** Transmit anytime; if collision, wait random time (backoff) and retransmit.
	- Vulnerable period = 2× frame time; max throughput ≈ 18%.
- **Slotted ALOHA:** Time divided into slots; send only at slot boundaries.
	- Vulnerable period = 1× frame time; max throughput ≈ 36%.
- **Takeaway:** Simple but inefficient; inspires modern contention methods.

## 5. CSMA (Carrier Sense Multiple Access)
- **Carrier sense:** Listen before talking; reduce collisions by detecting busy medium.
- **Persistence:** How aggressively a node transmits after the medium becomes idle.
	- 1‑persistent, p‑persistent, non‑persistent variants.

### 5.1 CSMA/CD (Ethernet, half‑duplex legacy)
- **CD = Collision Detection:** Transmit while monitoring medium; if collision detected, stop and send jam signal.
- **Binary exponential backoff:** After k collisions, pick random slot in [0..(2^k−1)] up to max; reduces repeated collisions.
- **Constraints:** Minimum frame size (64 bytes) and maximum network diameter ensure collisions are detected during transmission.
- **Collision domains:** Each shared segment (hub/half‑duplex) is a collision domain.
- **Today:** Full‑duplex switched Ethernet eliminates collisions; CSMA/CD largely historical but important conceptually.

### 5.2 CSMA/CA (Wi‑Fi)
- **CA = Collision Avoidance:** Cannot detect collisions on RF; avoid them via randomized access.
- **DIFS/SIFS:** Inter‑frame spaces; control timing priorities (ACKs/RTS/CTS vs data).
- **Backoff:** Pick random number of time slots (contention window); decrement only when medium idle.
- **RTS/CTS (optional):** Help mitigate hidden node problem; overhead vs benefit trade‑off.
- **ACKs:** Each frame acknowledged to provide reliability at MAC level.

## 6. LAN Protocols & Framing

### 6.1 IEEE 802.3 Ethernet
- **Frame fields:** Dest MAC, Src MAC, 802.1Q tag (optional), EtherType/Length, Payload, FCS.
- **Speeds & media:** 10/100/1G/10G/25G/40G/100G+ over copper/fiber; auto‑negotiation selects speed/duplex.
- **Full vs half duplex:** Full‑duplex on switches (no collisions); half‑duplex on hubs (legacy).
- **Broadcast domains:** All stations in same VLAN see broadcasts (ARP, DHCP).
- **VLANs (802.1Q):** Tag frames to segment L2; trunk ports carry multiple VLANs.

### 6.2 IEEE 802.11 Wi‑Fi
- **MAC features:** CSMA/CA, ACKs, optional RTS/CTS, aggregation (A‑MPDU), QoS (EDCA/WMM).
- **Frame types:** Management (beacons/assoc), control (RTS/CTS/ACK), data.
- **BSS/ESS:** Basic Service Set (AP + stations), Extended Service Set (multiple APs with roaming).
- **Security:** WPA2/WPA3, 802.1X; encryption at MAC.

### 6.3 FDDI (Fiber Distributed Data Interface)
- **Token ring over dual fiber rings:** Deterministic access; high reliability via counter‑rotating rings.
- **Legacy:** Superseded by switched Ethernet; understand as deterministic MAC design.

## 7. LAN Design Concepts
- **Collision vs broadcast domains:**
	- Collision (legacy): segments with hubs/half‑duplex; avoided with switches.
	- Broadcast: VLAN scope; routers/L3 switches bound broadcasts.
- **Spanning Tree (STP/RSTP/MSTP):** Loop avoidance in L2; ensures a tree topology.
- **Link Aggregation (LACP):** Bundle links for capacity and redundancy.
- **QoS:** 802.1p class of service; prioritize voice/video.

## 8. Performance Considerations
- **MTU/MSS:** Frame size impacts efficiency; fragmentation hurts performance.
- **Backoff tuning:** Wi‑Fi contention windows impact fairness and throughput.
- **Hidden/exposed nodes:** Topological RF issues; mitigate via RTS/CTS and channel planning.

## 9. Quick Revision
- ALOHA vs Slotted ALOHA throughput bounds.
- CSMA/CD behavior and why it’s obsolete in full‑duplex switched Ethernet.
- CSMA/CA timing (DIFS/SIFS, backoff) and RTS/CTS use cases.
- Ethernet and Wi‑Fi framing highlights; VLANs and broadcast domains.

## 10. Exam Tips
- Draw contention timelines for CSMA/CA with backoff and ACK.
- Explain binary exponential backoff and minimum Ethernet frame size rationale.
- Compare collision and broadcast domains and how VLANs constrain broadcast.
- Show RTS/CTS sequence and explain hidden/exposed node problems.

## 11. Practice Questions
1. Derive maximum throughput for Pure ALOHA and Slotted ALOHA and explain the vulnerable period.
2. Describe CSMA/CD operation and the role of exponential backoff; why is CD impractical in Wi‑Fi?
3. Outline Wi‑Fi medium access including DIFS/SIFS, contention window, and ACK timing.
4. List Ethernet frame fields and explain when 802.1Q tagging is used; how do trunk ports operate?
5. Contrast FDDI token passing with Ethernet contention; what are the reliability trade‑offs?
