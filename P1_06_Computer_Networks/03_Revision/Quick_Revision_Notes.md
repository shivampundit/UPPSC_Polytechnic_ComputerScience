# Quick Revision Notes: Computer Networks

## 1. Network Fundamentals & OSI Model

### Network Goals
1. Resource sharing (files, printers, internet)
2. Communication (email, chat, video conferencing)
3. Reliability (redundancy, fault tolerance)
4. Cost reduction (shared expensive resources)
5. Scalability (grow without redesign)

### Network Classifications
| Type | Coverage | Example |
|------|----------|---------|
| **PAN** | Few meters | Bluetooth, USB |
| **LAN** | Building/campus | Ethernet, Wi-Fi |
| **MAN** | City | Cable TV network |
| **WAN** | Country/continent | Internet, MPLS |

### Network Topologies
```
Bus:     ─────●─────●─────●─────
         Simple, cheap, single failure point

Star:         ●
            / │ \
           ●  ●  ●
         Central hub, easy troubleshooting

Ring:     ●───●
          │   │
          ●───●
         Equal access, node failure breaks ring

Mesh:     ●─●─●
          │X│X│
          ●─●─●
         Redundant paths, expensive
```

### OSI Model (7 Layers)
| Layer | Name | Function | Protocols/Devices |
|-------|------|----------|-------------------|
| **7** | Application | User services | HTTP, FTP, SMTP, DNS |
| **6** | Presentation | Data format, encryption | SSL/TLS, JPEG, MPEG |
| **5** | Session | Dialog control, synchronization | RPC, NetBIOS |
| **4** | Transport | End-to-end delivery, reliability | TCP, UDP |
| **3** | Network | Routing, logical addressing | IP, ICMP, ARP, Routers |
| **2** | Data Link | Framing, MAC addressing, error detection | Ethernet, Wi-Fi, Switches |
| **1** | Physical | Bits on wire | Cables, Hubs, Repeaters |

### TCP/IP Model (4 Layers)
```
Application    ─┐
Presentation    ├─→ Application (HTTP, FTP, DNS)
Session        ─┘
Transport       ──→ Transport (TCP, UDP)
Network         ──→ Internet (IP, ICMP, ARP)
Data Link      ─┐
Physical       ─┴─→ Network Interface (Ethernet, Wi-Fi)
```

---

## 2. Physical & Data Link Layer

### Transmission Media

#### Guided Media
| Medium | BW | Distance | Immunity | Cost | Use |
|--------|----|----- ---|----------|------|-----|
| **Twisted Pair (UTP)** | 100 Mbps - 10 Gbps | 100m | Low | Low | LANs (Cat5e, Cat6) |
| **Coaxial Cable** | 1 Gbps | 1 km | Medium | Medium | Cable TV, old LANs |
| **Fiber Optic** | 100+ Gbps | 100+ km | Very high | High | Backbone, long distance |

**Fiber Types:**
- **Single-Mode:** Narrow core (8-10 μm), long distance, expensive
- **Multi-Mode:** Wide core (50-62.5 μm), short distance, cheaper

#### Unguided Media (Wireless)
- **Radio:** Long range, penetrates obstacles (Wi-Fi, Bluetooth)
- **Microwave:** Line-of-sight, high bandwidth (cellular towers)
- **Infrared:** Short range, line-of-sight (TV remotes)

### Switching Methods
| Method | Description | Pros | Cons |
|--------|-------------|------|------|
| **Circuit Switching** | Dedicated path for duration | Guaranteed BW, low delay | Inefficient (idle time), setup overhead |
| **Packet Switching** | Data in packets, route independently | Efficient (share links), no setup | Variable delay, congestion |
| **Message Switching** | Store-and-forward entire message | No congestion (buffering) | Requires large buffers, high latency |

### MAC Protocols

#### ALOHA
- **Pure ALOHA:** Transmit anytime, collision → wait random time, retransmit
  - **Throughput:** Max 18.4% (at G=0.5)
  - Formula: $S = G \times e^{-2G}$
- **Slotted ALOHA:** Synchronize transmissions to time slots
  - **Throughput:** Max 36.8% (at G=1)
  - Formula: $S = G \times e^{-G}$

#### CSMA (Carrier Sense Multiple Access)
- **Listen before transmit** (reduce collisions)
- **Variants:**
  - **1-persistent:** If idle, transmit immediately (greedy, high collision)
  - **Non-persistent:** If busy, wait random time (lower collision, lower utilization)
  - **P-persistent:** If idle, transmit with probability $p$ (balance)

#### CSMA/CD (Collision Detection - Ethernet)
1. Listen before transmit (CS)
2. Transmit while listening (CD)
3. If collision detected: Stop, send jam signal, wait (binary exponential backoff)
4. Backoff: Wait $0$ to $2^k - 1$ time slots (k = min(attempt count, 10))

**Minimum Frame Size:** $T_{frame} \geq 2 \times T_{prop}$ (detect collision before finishing)

#### CSMA/CA (Collision Avoidance - Wi-Fi)
- **Cannot detect collisions** (hidden terminal problem)
- **RTS/CTS handshake:**
  1. Sender sends RTS (Request to Send)
  2. Receiver sends CTS (Clear to Send)
  3. Sender transmits data
  4. Receiver sends ACK
- **NAV (Network Allocation Vector):** Other stations wait

### IEEE 802 Standards
| Standard | Name | Description |
|----------|------|-------------|
| **802.3** | Ethernet | Wired LAN (CSMA/CD) |
| **802.11** | Wi-Fi | Wireless LAN (CSMA/CA) |
| **802.15** | Bluetooth/Zigbee | Wireless PAN |
| **802.16** | WiMAX | Wireless MAN |

### Framing & Error Detection

#### Framing Methods
1. **Byte Count:** Header contains frame length (error-prone)
2. **Flag Bytes:** Start/end delimiters (byte stuffing if data contains flag)
3. **Bit Stuffing:** Insert 0 after five consecutive 1s (remove at receiver)

#### Error Detection
- **Parity:** Single bit (detects odd number of errors)
- **Checksum:** Sum of data segments, add carry, 1's complement
- **CRC (Cyclic Redundancy Check):**
  - **Polynomial division:** Append remainder to data
  - **Generator polynomial:** e.g., CRC-32 in Ethernet
  - **Example:** Data 1101011, Generator 1011
    - Divide → Remainder 001 → Transmit 1101011001

### Flow Control Protocols

#### Sliding Window
- **Window size W:** Number of unacknowledged frames allowed
- **Go-Back-N (GBN):**
  - Sender window: W, Receiver window: 1
  - Error: Discard out-of-order frames, NAK/timeout → resend from error onward
- **Selective Repeat (SR):**
  - Sender window: W, Receiver window: W
  - Error: NAK/timeout → resend only that frame (buffer out-of-order)

**Efficiency:**
- **Stop-and-Wait:** $\frac{1}{1 + 2a}$ where $a = \frac{T_{prop}}{T_{trans}}$
- **Sliding Window:** $\frac{W}{1 + 2a}$ (if $W \geq 1 + 2a$, 100% utilization)

---

## 3. Network Layer

### Routing Algorithms

#### Distance Vector (Bellman-Ford)
- **Each router maintains:** Distance table to all destinations via all neighbors
- **Update:** $D_x(y) = \min_v [c(x,v) + D_v(y)]$ for all neighbors $v$
- **Pros:** Simple, distributed
- **Cons:** Count-to-infinity problem, slow convergence
- **Example:** RIP (Routing Information Protocol)

#### Link State (Dijkstra's Algorithm)
1. **Flood link-state packets** (LSP) to all routers
2. **Each router builds complete topology map**
3. **Run Dijkstra:** Find shortest path to all destinations
4. **Build forwarding table**
- **Pros:** Fast convergence, no loops
- **Cons:** High memory/computation, LSP flooding overhead
- **Example:** OSPF (Open Shortest Path First)

### Routing Protocols
| Protocol | Type | Metric | Update | Max Hops | Use |
|----------|------|--------|--------|----------|-----|
| **RIP** | Distance Vector | Hop count | 30s | 15 | Small networks |
| **OSPF** | Link State | Cost (bandwidth) | Event-driven | None | Enterprise |
| **BGP** | Path Vector | Policy-based | Incremental | None | Internet backbone |

### Congestion Control

#### Traffic Shaping
- **Leaky Bucket:**
  - **Constant output rate** regardless of input bursts
  - Overflow → discard
  ```
  Bucket (queue)
  Input (variable) → || → Output (constant rate)
  ```

- **Token Bucket:**
  - **Tokens generated at constant rate**
  - Transmit only if token available (consume token)
  - Allows bursts (bucket capacity)
  ```
  Token arrives → Bucket (max tokens) → Packet uses token → Transmit
  ```

#### TCP Congestion Control
1. **Slow Start:** cwnd (congestion window) = 1, double each RTT until threshold
2. **Congestion Avoidance:** Increment cwnd linearly (+1 per RTT)
3. **Fast Retransmit:** 3 duplicate ACKs → retransmit immediately
4. **Fast Recovery:** Halve cwnd, enter congestion avoidance

---

## 4. IP Addressing & Internetworking

### IPv4 Header
```
Version | IHL | ToS | Total Length
Identification | Flags | Fragment Offset
TTL | Protocol | Header Checksum
Source IP Address
Destination IP Address
Options | Padding
```
**Key Fields:**
- **TTL:** Hop limit (decremented at each router, discard if 0)
- **Protocol:** TCP (6), UDP (17), ICMP (1)
- **Fragmentation:** If packet > MTU, fragment (reassemble at destination)

### IPv4 Address Classes
| Class | First Bits | Range | Default Mask | Networks | Use |
|-------|------------|-------|--------------|----------|-----|
| **A** | 0 | 0-127 | /8 (255.0.0.0) | 128 | Large orgs |
| **B** | 10 | 128-191 | /16 (255.255.0.0) | 16,384 | Medium orgs |
| **C** | 110 | 192-223 | /24 (255.255.255.0) | 2,097,152 | Small orgs |
| **D** | 1110 | 224-239 | N/A | N/A | Multicast |
| **E** | 1111 | 240-255 | N/A | N/A | Reserved |

### Special IPv4 Addresses
- **0.0.0.0:** This network (only as source)
- **127.0.0.1:** Loopback
- **255.255.255.255:** Broadcast (all hosts on local network)
- **Private:** 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16

### Subnetting
**Example:** 192.168.1.0/24 divided into 4 subnets
- **Subnet bits needed:** $2^2 = 4$ subnets → 2 bits
- **New mask:** /26 (255.255.255.192)
- **Subnets:**
  - 192.168.1.0/26 (0-63)
  - 192.168.1.64/26 (64-127)
  - 192.168.1.128/26 (128-191)
  - 192.168.1.192/26 (192-255)
- **Usable hosts per subnet:** $2^6 - 2 = 62$ (exclude network & broadcast)

### CIDR (Classless Inter-Domain Routing)
- **Variable-length subnet masks (VLSM)**
- **Example:** 200.23.16.0/23 includes 200.23.16.0/24 and 200.23.17.0/24

### IPv6
- **128-bit address** (vs 32-bit IPv4)
- **Format:** 8 groups of 4 hex digits (e.g., 2001:0db8:85a3:0000:0000:8a2e:0370:7334)
- **Compression:** Omit leading zeros, consecutive zeros → ::
- **No fragmentation at routers** (source determines path MTU)
- **No checksum** (rely on link layer)
- **Built-in IPsec** (security)

### ARP (Address Resolution Protocol)
- **Maps IP → MAC address**
- **Process:**
  1. Host broadcasts: "Who has IP 192.168.1.5?"
  2. Target replies: "I have it, my MAC is AA:BB:CC:DD:EE:FF"
  3. Sender caches mapping (ARP table)

---

## 5. Transport Layer

### Transport Layer Functions
1. **Segmentation & Reassembly**
2. **Connection Management** (TCP)
3. **Error Control** (checksums, ACKs)
4. **Flow Control** (sliding window)
5. **Multiplexing** (ports)

### Port Numbers
- **Well-Known Ports (0-1023):** HTTP (80), HTTPS (443), FTP (21), SSH (22), DNS (53)
- **Registered Ports (1024-49151):** Application-specific
- **Dynamic/Private Ports (49152-65535):** Temporary client ports

### UDP (User Datagram Protocol)
- **Connectionless, unreliable**
- **Header:** 8 bytes (Source Port, Dest Port, Length, Checksum)
- **Uses:** DNS, DHCP, streaming, gaming (low latency > reliability)

### TCP (Transmission Control Protocol)
- **Connection-oriented, reliable, ordered delivery**
- **Header:** 20+ bytes (Seq #, ACK #, Flags, Window Size, Checksum)

#### TCP Three-Way Handshake (Connection Establishment)
```
Client                Server
SYN (seq=x)      →
                 ←   SYN-ACK (seq=y, ack=x+1)
ACK (ack=y+1)    →
```

#### TCP Four-Way Termination
```
Client               Server
FIN (seq=x)      →
                 ←   ACK (ack=x+1)
                 ←   FIN (seq=y)
ACK (ack=y+1)    →
```

#### TCP Flow Control (Sliding Window)
- **rwnd (Receive Window):** Receiver advertises available buffer space
- **Sender limits:** Unacknowledged data ≤ min(cwnd, rwnd)

### TCP vs UDP
| Feature | TCP | UDP |
|---------|-----|-----|
| **Connection** | Connection-oriented | Connectionless |
| **Reliability** | Reliable (ACK, retransmit) | Unreliable (best-effort) |
| **Ordering** | Ordered delivery | No ordering |
| **Speed** | Slower (overhead) | Faster |
| **Header** | 20+ bytes | 8 bytes |
| **Use Cases** | HTTP, FTP, Email | DNS, Streaming, VoIP |

---

## 6. Application Layer

### DNS (Domain Name System)
- **Hierarchy:** Root → TLD (.com, .org) → Authoritative (example.com)
- **Record Types:**
  - **A:** IPv4 address
  - **AAAA:** IPv6 address
  - **CNAME:** Canonical name (alias)
  - **MX:** Mail exchange server
  - **NS:** Name server

### HTTP (HyperText Transfer Protocol)
- **Stateless:** Each request independent
- **Methods:** GET, POST, PUT, DELETE, HEAD, OPTIONS
- **Status Codes:**
  - **1xx:** Informational
  - **2xx:** Success (200 OK, 201 Created)
  - **3xx:** Redirection (301 Moved Permanently, 302 Found)
  - **4xx:** Client Error (400 Bad Request, 404 Not Found)
  - **5xx:** Server Error (500 Internal Server Error, 503 Service Unavailable)

**HTTP Versions:**
- **HTTP/1.0:** One request per connection
- **HTTP/1.1:** Persistent connections, pipelining
- **HTTP/2:** Multiplexing, server push, binary protocol
- **HTTP/3:** Built on QUIC (UDP), faster, more reliable

### FTP (File Transfer Protocol)
- **Two connections:** Control (port 21), Data (port 20)
- **Active mode:** Server initiates data connection to client
- **Passive mode:** Client initiates both connections (firewall-friendly)

### Email Protocols
- **SMTP (Simple Mail Transfer Protocol):** Send email (port 25)
- **POP3 (Post Office Protocol):** Download & delete from server (port 110)
- **IMAP (Internet Message Access Protocol):** Sync with server, folders (port 143)

### DHCP (Dynamic Host Configuration Protocol)
- **Automatic IP assignment**
- **DORA process:**
  1. **Discover:** Client broadcasts "Need IP"
  2. **Offer:** Server offers IP
  3. **Request:** Client requests offered IP
  4. **Acknowledge:** Server confirms assignment

---

## Quick Reference Formulas

### ALOHA Throughput
- **Pure:** $S = G \times e^{-2G}$, Max = 18.4% at G=0.5
- **Slotted:** $S = G \times e^{-G}$, Max = 36.8% at G=1

### Sliding Window Efficiency
- $a = \frac{T_{prop}}{T_{trans}}$
- **Stop-and-Wait:** $\eta = \frac{1}{1 + 2a}$
- **Go-Back-N/SR:** $\eta = \frac{W}{1 + 2a}$ (if W ≥ 1+2a, then 100%)

### Subnetting
- **Number of subnets:** $2^n$ (n = subnet bits)
- **Hosts per subnet:** $2^h - 2$ (h = host bits, -2 for network & broadcast)

### TCP Effective Window
- $\text{EffectiveWindow} = \min(\text{cwnd}, \text{rwnd})$

---

## Exam Tips
- ✅ **OSI Layers:** Memorize functions and protocols for each layer
- ✅ **Switching:** Circuit (dedicated path), Packet (share, efficient), Message (store-forward)
- ✅ **CSMA/CD vs CSMA/CA:** CD for wired (detect), CA for wireless (avoid, RTS/CTS)
- ✅ **Distance Vector vs Link State:** DV (slow, count-to-∞), LS (fast, topology map)
- ✅ **Subnetting:** Practice calculating subnets, hosts, masks
- ✅ **IPv4 Classes:** Know class ranges and default masks
- ✅ **TCP Three-Way Handshake:** SYN → SYN-ACK → ACK (remember sequence)
- ✅ **HTTP Status Codes:** 2xx success, 3xx redirect, 4xx client error, 5xx server error
- ✅ **Sliding Window:** Calculate efficiency with propagation/transmission delay ratio

---

**Key Takeaway:** Computer Networks = **Layered Communication + Protocols + Routing**
- Layers: Physical → Data Link → Network → Transport → Application
- Protocols: HTTP, TCP/IP, Ethernet, Wi-Fi
- Routing: Distance Vector, Link State, BGP
- Addressing: IPv4/IPv6, Subnetting, CIDR, DNS
