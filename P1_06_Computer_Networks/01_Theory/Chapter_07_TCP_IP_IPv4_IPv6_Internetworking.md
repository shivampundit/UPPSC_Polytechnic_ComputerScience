# Chapter 7: TCP/IP, IPv4, IPv6, and Internetworking

## TCP/IP Protocol Suite

### Architecture Layers

```
┌────────────────────────────────────────────┐
│ Application Layer (HTTP, FTP, SMTP, DNS)   │
├────────────────────────────────────────────┤
│ Transport Layer (TCP, UDP)                 │
├────────────────────────────────────────────┤
│ Internet Layer (IP, ICMP, ARP, RARP)       │
├────────────────────────────────────────────┤
│ Network Access Layer (Ethernet, Wi-Fi)     │
└────────────────────────────────────────────┘
```

---

## IPv4

### IPv4 Packet Header

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
├─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┤
│Version│  IHL  │    ToS    │         Total Length              │
├───────┴───────┼───────────┼───────────────────────────────────┤
│  Identification           │Flags│    Fragment Offset          │
├───────────────┼───────────┼─────┴─────────────────────────────┤
│     TTL       │  Protocol │       Header Checksum             │
├───────────────┴───────────┼───────────────────────────────────┤
│              Source IP Address                                 │
├───────────────────────────────────────────────────────────────┤
│           Destination IP Address                               │
├───────────────────────────────────────────────────────────────┤
│              Options (if any)               │    Padding      │
└───────────────────────────────────────────────────────────────┘
```

| Field | Size | Purpose |
|---|---|---|
| Version | 4 bits | IP version (4) |
| IHL | 4 bits | Header length in 32-bit words (min 5 = 20 bytes) |
| ToS / DSCP | 8 bits | Type of service / differentiated services |
| Total Length | 16 bits | Entire packet size (max 65535 bytes) |
| Identification | 16 bits | Fragment identification |
| Flags | 3 bits | DF (Don't Fragment), MF (More Fragments) |
| Fragment Offset | 13 bits | Position in original datagram (units of 8 bytes) |
| TTL | 8 bits | Hop limit (decremented at each router) |
| Protocol | 8 bits | Upper layer protocol (6=TCP, 17=UDP, 1=ICMP) |
| Header Checksum | 16 bits | Error detection for header |

### IPv4 Address Classes

| Class | First Bits | Range | Network/Host | Default Mask | Networks | Hosts/Network |
|---|---|---|---|---|---|---|
| A | 0 | 1.0.0.0 – 126.255.255.255 | N.H.H.H | 255.0.0.0 (/8) | 126 | ~16.7M |
| B | 10 | 128.0.0.0 – 191.255.255.255 | N.N.H.H | 255.255.0.0 (/16) | ~16K | ~65K |
| C | 110 | 192.0.0.0 – 223.255.255.255 | N.N.N.H | 255.255.255.0 (/24) | ~2M | 254 |
| D | 1110 | 224.0.0.0 – 239.255.255.255 | Multicast | — | — | — |
| E | 1111 | 240.0.0.0 – 255.255.255.255 | Reserved | — | — | — |

### Special Addresses

| Address | Purpose |
|---|---|
| 127.0.0.0/8 | Loopback |
| 10.0.0.0/8 | Private (Class A) |
| 172.16.0.0/12 | Private (Class B range) |
| 192.168.0.0/16 | Private (Class C range) |
| 0.0.0.0 | This host |
| 255.255.255.255 | Limited broadcast |

### Subnetting Example

Given: 192.168.1.0/24, need 4 subnets.

Borrow 2 bits from host → /26 (subnet mask 255.255.255.192)

| Subnet | Network Address | Host Range | Broadcast |
|---|---|---|---|
| 0 | 192.168.1.0/26 | .1 – .62 | 192.168.1.63 |
| 1 | 192.168.1.64/26 | .65 – .126 | 192.168.1.127 |
| 2 | 192.168.1.128/26 | .129 – .190 | 192.168.1.191 |
| 3 | 192.168.1.192/26 | .193 – .254 | 192.168.1.255 |

Hosts per subnet: $2^6 - 2 = 62$

### CIDR (Classless Inter-Domain Routing)

Replaces classful addressing. Notation: address/prefix-length (e.g., 10.0.0.0/20).

Enables route aggregation (supernetting): multiple networks summarized by one routing entry.

---

## IPv6

### Why IPv6?

| Problem (IPv4) | Solution (IPv6) |
|---|---|
| Address exhaustion (32-bit → ~4.3 billion) | 128-bit addresses → $3.4 \times 10^{38}$ addresses |
| Complex header | Simplified fixed 40-byte header |
| No built-in security | IPsec mandatory (in specification) |
| Limited QoS | Flow label field for QoS |

### IPv6 Header

```
┌───────────┬──────────┬────────────────────────┐
│Version (4)│Traffic(8)│     Flow Label (20)     │  ← 40 bytes fixed
├───────────┴──────────┴────────────────────────┤
│  Payload Length (16)  │Next Header(8)│Hop Limit│
├────────────────────────────────────────────────┤
│              Source Address (128 bits)          │
│                                                │
├────────────────────────────────────────────────┤
│          Destination Address (128 bits)         │
│                                                │
└────────────────────────────────────────────────┘
```

### IPv4 vs. IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Notation | Dotted decimal (192.168.1.1) | Hexadecimal colon (2001:db8::1) |
| Header size | 20–60 bytes (variable) | 40 bytes (fixed) |
| Fragmentation | Routers and sender | Sender only |
| Checksum | In header | Removed (handled by upper layers) |
| Broadcast | Yes | No (replaced by multicast/anycast) |
| IPsec | Optional | Mandatory (specification) |
| Auto-configuration | DHCP | SLAAC (Stateless Address Autoconfiguration) + DHCPv6 |

### Transition Mechanisms

| Method | Description |
|---|---|
| **Dual stack** | Nodes run both IPv4 and IPv6 simultaneously |
| **Tunneling** | Encapsulate IPv6 packet inside IPv4 packet (6to4, Teredo) |
| **Translation (NAT64)** | Translate between IPv4 and IPv6 headers |

---

## Internetworking

### Key Protocols

| Protocol | Layer | Function |
|---|---|---|
| **ARP** | Network/Link | Resolve IP address → MAC address |
| **RARP** | Network/Link | Resolve MAC address → IP address |
| **ICMP** | Network | Error reporting (e.g., destination unreachable, TTL exceeded), ping |
| **IGMP** | Network | Multicast group management |
| **DHCP** | Application | Dynamic IP address assignment |
| **NAT** | Network | Translate private IP addresses to public |

### ARP Operation

```
1. Host A wants MAC of IP 192.168.1.5
2. A broadcasts ARP Request: "Who has 192.168.1.5?"
3. Host with 192.168.1.5 replies (unicast): "My MAC is AA:BB:CC:DD:EE:FF"
4. A caches the mapping in ARP table
```
