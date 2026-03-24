# Chapter 1: Goals, Applications, and Network Structure

## Goals of Computer Networks

| Goal | Description |
|---|---|
| **Resource sharing** | Hardware (printers, storage), software, and data accessible to all users |
| **Communication** | Email, messaging, video conferencing, VoIP |
| **Reliability** | Redundant paths and data replication for fault tolerance |
| **Cost reduction** | Shared resources reduce per-user infrastructure costs |
| **Scalability** | Accommodate growth in users and services |

---

## Applications

| Category | Examples |
|---|---|
| **Business** | Client-server systems, VPN, cloud computing, email, ERP |
| **Home** | Internet access, streaming, social media, e-commerce, IoT |
| **Mobile** | Cellular networks, mobile banking, location services, 5G |
| **Social** | Social networks, collaborative platforms, wikis |
| **Government** | E-governance, digital ID, surveillance, defense |

---

## Network Classification

### By Scale

| Type | Span | Example |
|---|---|---|
| **PAN** | ~1 m | Bluetooth, USB |
| **LAN** | Building / campus | Ethernet, Wi-Fi |
| **MAN** | City | Cable TV network, metro Ethernet |
| **WAN** | Country / continent | Internet backbone, leased lines |

### By Architecture

| Model | Description |
|---|---|
| **Client-Server** | Dedicated server provides services; clients request |
| **Peer-to-Peer (P2P)** | All nodes are equal; each can be client and server (BitTorrent, IPFS) |
| **Hybrid** | Combines both (Skype: central login, P2P calls) |

---

## Network Topology

| Topology | Diagram | Advantages | Disadvantages |
|---|---|---|---|
| **Bus** | `──[A]──[B]──[C]──[D]──` | Simple, low cable | Single point of failure (backbone), limited scalability |
| **Star** | All nodes connect to central hub/switch | Easy to add nodes, isolate faults | Hub failure = total failure |
| **Ring** | `[A]→[B]→[C]→[D]→[A]` | Equal access, predictable | Single break disrupts ring (unless dual) |
| **Mesh** | Every node connects to every other | High redundancy, fault tolerant | Expensive: $\frac{n(n-1)}{2}$ links for full mesh |
| **Tree** | Hierarchical star-of-stars | Scalable, structured | Root failure affects all |
| **Hybrid** | Combination of topologies | Flexible | Complex design |

### Star Topology

```
        [B]
         |
  [A]──[Hub]──[C]
         |
        [D]
```

### Full Mesh Topology

```
  [A]────[B]
  |\ \  / /|
  | \ \/ / |
  | / /\ \ |
  |/ /  \ \|
  [C]────[D]

  Links = n(n-1)/2 = 4(3)/2 = 6
```

---

## Network Architecture and Protocol Layers

### Layered Architecture Principles

- Each layer provides services to the layer above
- Each layer uses services of the layer below
- Changes in one layer do not affect other layers (encapsulation)

### Protocol Stack Overview

```
┌───────────────────┐
│ Application Layer  │  End-user services (HTTP, FTP, SMTP)
├───────────────────┤
│ Transport Layer    │  End-to-end delivery (TCP, UDP)
├───────────────────┤
│ Network Layer      │  Routing, addressing (IP)
├───────────────────┤
│ Data Link Layer    │  Framing, error detection (Ethernet, PPP)
├───────────────────┤
│ Physical Layer     │  Bits on the wire (cables, signals)
└───────────────────┘
```

### Key Terminology

| Term | Definition |
|---|---|
| **Protocol** | Set of rules governing communication between entities at the same layer |
| **Service** | Set of operations a layer provides to the layer above |
| **Interface** | Defines how the layer above accesses layer below's services |
| **PDU** | Protocol Data Unit — data unit at each layer (segment, packet, frame, bits) |
| **SAP** | Service Access Point — address identifying the interface between layers |

### Encapsulation

```
Data                           → Application layer
[H_T | Data]                   → Transport: segment
[H_N | H_T | Data]            → Network: packet
[H_DL | H_N | H_T | Data | T_DL] → Data Link: frame
[01101...]                     → Physical: bit stream
```

---

## Network Devices

| Device | OSI Layer | Function |
|---|---|---|
| **Repeater** | Physical (1) | Amplifies/regenerates signal |
| **Hub** | Physical (1) | Multi-port repeater; broadcasts to all ports |
| **Bridge** | Data Link (2) | Filters frames by MAC address; connects LAN segments |
| **Switch** | Data Link (2) | Multi-port bridge; learns MAC addresses; forwards intelligently |
| **Router** | Network (3) | Routes packets between networks using IP addresses |
| **Gateway** | Application (7) | Protocol conversion between different network architectures |
