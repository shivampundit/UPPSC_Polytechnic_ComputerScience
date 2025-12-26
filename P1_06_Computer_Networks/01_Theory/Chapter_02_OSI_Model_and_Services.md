# Chapter 02: OSI Model & Services

## 1. Chapter Objective
Explain the OSI reference model, roles of each layer, how services and protocols differ, what PDUs are, and how encapsulation/decapsulation works. Map common real‑world protocols to OSI and outline service primitives (request/indication/response/confirm) and SAPs.

## 2. Why OSI (Conceptual)
- **Separation of concerns:** Each layer solves a specific problem to simplify design.
- **Interoperability:** Clear interfaces allow multi‑vendor compatibility.
- **Replaceability:** Protocols can evolve independently within a layer.
- **Troubleshooting:** Issues localized by layer (e.g., Layer‑1 cable vs Layer‑3 routing).

## 3. OSI 7‑Layer Model (Top → Bottom)
- **Layer 7 — Application:** User‑facing protocols/services (HTTP, SMTP). Provides network services to applications.
- **Layer 6 — Presentation:** Data representation, compression, encryption (TLS, ASN.1). Ensures a common format for exchange.
- **Layer 5 — Session:** Dialogue control, session checkpointing/recovery (NetBIOS). Manages sessions between hosts.
- **Layer 4 — Transport:** End‑to‑end delivery, reliability, flow and congestion control (TCP, UDP, QUIC). Multiplexes app streams.
- **Layer 3 — Network:** Logical addressing and routing (IP, ICMP). Finds best path across multiple networks.
- **Layer 2 — Data Link:** Framing, MAC addressing, error detection (Ethernet, PPP, 802.11). Delivers frames within a broadcast domain.
- **Layer 1 — Physical:** Bits on the medium, signaling, connectors (copper, fiber, radio). Defines electrical/optical/mechanical specs.

### Mnemonics
- From bottom: Physical, Data Link, Network, Transport, Session, Presentation, Application → “Please Do Not Throw Sausage Pizza Away”.

## 4. Services vs Protocols vs Interfaces
- **Service:** What a layer offers to the layer above (e.g., reliable delivery, addressing).
- **Protocol:** The rules a layer follows to talk to its peer on the other host (message formats/behaviors).
- **Interface (SAP):** The boundary/API through which an upper layer accesses lower‑layer services.

### Service Primitives
- Typical primitive types: **REQUEST**, **INDICATION**, **RESPONSE**, **CONFIRM**.
	- Example (connection setup): App issues `REQUEST` → peer receives `INDICATION` → peer sends `RESPONSE` → origin gets `CONFIRM`.

### Service Access Point (SAP)
- A named interface where a higher layer binds to lower‑layer services (e.g., `IP SAP` used by `TCP/UDP`).

## 5. Protocol Data Units (PDUs) and Encapsulation
- **PDU names by layer:**
	- L7/L6/L5: Data
	- L4: Segment (TCP) / Datagram (UDP)
	- L3: Packet
	- L2: Frame
	- L1: Bits

### Encapsulation (Send Path)
- App data → +Transport header → +Network header → +Link header → bits on wire.
### Decapsulation (Receive Path)
- Bits → strip L2 header → strip L3 header → strip L4 header → deliver data to app.

## 6. Example Walkthrough (HTTP over TCP/IP on Ethernet)
- **Application:** Browser crafts HTTP GET.
- **Transport:** TCP adds port numbers (src: ephemeral, dst: 80/443), sequence numbers, reliability.
- **Network:** IP adds source/destination IP addresses, handles routing.
- **Data Link:** Ethernet adds source/destination MAC, EtherType; performs local delivery.
- **Physical:** Signals transmitted over copper/fiber/radio.

## 7. Common Protocols by Layer (Mapping)
- **L7 Application:** HTTP, HTTPS, SMTP, FTP, DNS, SSH, SNMP.
- **L6 Presentation:** TLS/SSL (encryption), MIME (content types), ASN.1.
- **L5 Session:** NetBIOS, RPC session management.
- **L4 Transport:** TCP (reliable), UDP (best effort), QUIC (transport over UDP).
- **L3 Network:** IPv4/IPv6, ICMP, routing protocols (not strictly OSI L3 PDUs but operate at L3): OSPF, BGP, RIP.
- **L2 Data Link:** Ethernet (802.3), Wi‑Fi (802.11), PPP, Frame Relay, ATM.
- **L1 Physical:** IEEE 802.3 PHYs, optical (SDH/SONET), radio specs.

## 8. OSI vs TCP/IP
- **Layer count:** OSI (7) vs TCP/IP (4–5). TCP/IP collapses Session/Presentation into Application and Physical/Data Link into Link.
- **Practicality:** TCP/IP became the de facto model for the Internet; OSI remains a conceptual teaching model.
- **Mapping:** HTTP → App; TLS → Presentation/App; TCP → Transport; IP → Internet/Network; Ethernet/Wi‑Fi → Link; PHY → Physical.

## 9. Addressing & Naming
- **MAC (L2):** Hardware addresses for local delivery.
- **IP (L3):** Logical addresses for global routing; IPv4 32‑bit, IPv6 128‑bit.
- **Ports (L4):** Identify application endpoints (e.g., 80, 443, 53).
- **DNS (L7):** Human‑readable names mapped to IPs.

## 10. Reliability, Ordering, Flow & Congestion (Transport)
- **TCP:** Reliability via ACKs, retransmissions; ordering via sequence numbers; flow control (rwnd); congestion control (AIMD).
- **UDP:** Lightweight, no reliability; used for DNS, streaming, VoIP.
- **QUIC:** Modern transport over UDP with reduces handshake latency and integrated TLS.

## 11. Design Implications
- **Layer independence:** Swap L2 (Ethernet ↔ Wi‑Fi) without changing L4/L7.
- **Performance tuning:** MTU, MSS, window sizes affect throughput and latency.
- **Security placement:** TLS at L6/L7, IPsec at L3, WPA3 at L2.

## 12. Troubleshooting by Layers (Examples)
- **L1:** No link light → check cable/connector/power.
- **L2:** MAC flaps/STP issues → examine switch logs/VLAN configs.
- **L3:** Wrong default gateway/routing → fix routes, check ICMP ping.
- **L4:** Port blocks/firewall → verify ACLs/NAT rules.
- **L7:** App errors/content → test with curl, verify headers/SSL certs.

## 13. Key Terms
- **Service, protocol, interface, SAP, PDU, encapsulation, decapsulation, MTU, MSS, segment, packet, frame, ACK, window, congestion control**

## 14. Quick Revision
- OSI layers: roles and PDU names.
- Service vs protocol vs interface; service primitives.
- Encapsulation path and a typical HTTP/TCP/IP/Ethernet flow.
- Differences between OSI and TCP/IP stacks.

## 15. Advanced Notes: Service/Protocol Semantics
- Service (what) vs protocol (how) distinction helps isolate bugs. E.g., an L4 service may promise ordered delivery even if the network is reordering; protocol achieves it via sequencing and retransmission.
- PDU growth across layers: payload fraction declines; MTU constraints drive MSS selection and encourage header compression or multiplexing where appropriate.

### 15.1 SAP/SDU/PDU Walkthrough (Concrete)
- App SDU (HTTP payload) → L4 PDU (TCP segment with seq/ack/window) → L3 PDU (IP packet with src/dst, TTL, DF/ECN) → L2 PDU (Ethernet frame with MACs, EtherType, FCS).
- Failure mapping: FCS errors (L2), TTL expiry (L3), RTO/dupACK storms (L4), 5xx/timeout (L7).

### 15.2 Encapsulation Costing
- Example: 1200‑byte HTTP body over TLS/TCP/IP/Ethernet (typical headers ~ 20+20+18 bytes; TLS record overhead varies). Payload fraction ≈ 1200/(1200+~58) ≈ 95% (before TLS overhead). Multiple small objects degrade payload fraction—prefer coalescing.

