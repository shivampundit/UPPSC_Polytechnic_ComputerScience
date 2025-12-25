# Computer Networks – Tables Summary

## OSI vs TCP/IP Mapping
| OSI Layer | PDU | Key Functions | Typical Protocols | TCP/IP Layer |
|---|---|---|---|---|
| Application | Data | Services (HTTP, DNS, SMTP) | HTTP, DNS, SMTP, FTP | Application |
| Presentation | Data | Syntax, compression, encryption | TLS, ASN.1 | Application |
| Session | Data | Dialog control, sync | RPC | Application |
| Transport | Segment | Reliability, flow control | TCP, UDP | Transport |
| Network | Packet | Routing, logical addressing | IP, ICMP, ARP* | Internet |
| Data Link | Frame | Framing, MAC, error detect | Ethernet (802.3), Wi‑Fi (802.11) | Link |
| Physical | Bits | Signaling, media | Copper, fiber, radio | Link |
\*ARP sits between Link/Internet for L3→L2 resolution.

## Ethernet vs Wi‑Fi
| Feature | Ethernet (CSMA/CD legacy) | Wi‑Fi (CSMA/CA) |
|---|---|---|
| Medium | Copper/Fiber | Radio |
| Access | Sense + collision detect | Sense + collision avoid (RTS/CTS) |
| Duplex | Full-duplex now (no collisions) | Half-duplex shared medium |
| Frame Min | 64 bytes (collision detect) | No collision detect |
| Hidden Terminals | No | Yes (mitigated by RTS/CTS) |

## TCP vs UDP
| Feature | TCP | UDP |
|---|---|---|
| Connection | Oriented (3-way handshake) | Connectionless |
| Reliability | Yes (ACK, retransmit) | No |
| Ordering | In-order stream | Not guaranteed |
| Flow/Congestion | Yes | No |
| Use cases | Web, file transfer | DNS, streaming, VoIP |

## IPv4 Header Highlights
| Field | Purpose |
|---|---|
| Version/IHL | Header format/length |
| DSCP/ECN | QoS and congestion notification |
| Total Length | Packet size |
| Identification/Flags/Frag Offset | Fragmentation control |
| TTL | Hop limit |
| Protocol | Upper-layer (TCP=6, UDP=17) |
| Header Checksum | Validate header |
| Source/Dest IP | Addresses |

## ARQ Protocols Comparison
| Protocol | Retransmit Strategy | Window | Pros | Cons |
|---|---|---|---|---|
| Stop-and-Wait | Previous frame | 1 | Simple | Low efficiency for large RTT |
| Go-Back-N | From error onward | ≤ 2^k−1 | Simple buffers | Wastes good frames |
| Selective Repeat | Only missing frames | ≤ 2^(k−1) | Efficient | Complex, out-of-order handling |

## Routing Protocols
| Protocol | Type | Metric | Scope |
|---|---|---|---|
| RIP | Distance Vector | Hop count | Small LANs |
| OSPF | Link State | Cost (bandwidth) | Enterprise |
| BGP | Path Vector | Policy | Inter-domain (Internet) |

## Common Ports
| Service | Port |
|---|---|
| HTTP | 80 |
| HTTPS | 443 |
| DNS | 53 |
| SMTP | 25 |
| IMAP | 143 |
| POP3 | 110 |
| SSH | 22 |
| FTP (control) | 21 |