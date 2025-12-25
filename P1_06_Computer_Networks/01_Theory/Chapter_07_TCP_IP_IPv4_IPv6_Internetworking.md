# Chapter 07: TCP/IP, IPv4, IPv6 & Internetworking

## 1. Chapter Objective
Explain the TCP/IP stack, IPv4 and IPv6 headers and addressing, fragmentation vs Path MTU Discovery (PMTUD), Neighbor Discovery (ND) and ICMP/ICMPv6, address allocation (DHCPv4/DHCPv6/SLAAC), and IPv6 transition mechanisms (dual‑stack, tunneling, NAT64/DNS64). Cover internetworking concepts: autonomous systems (AS), peering vs transit.

## 2. TCP/IP Stack Refresher
- **Link:** Physical/Data Link technologies (Ethernet, Wi‑Fi).
- **Internet:** IP (IPv4/IPv6), ICMP.
- **Transport:** TCP (reliable), UDP (best‑effort), QUIC (modern transport over UDP).
- **Application:** HTTP/HTTPS, DNS, SMTP, SSH, SNMP.

## 3. IPv4 Fundamentals

### 3.1 IPv4 Header (common fields)
- **Version (4), IHL:** Header length.
- **DSCP/ECN:** QoS marking and explicit congestion notification.
- **Total Length:** Bytes including header + payload.
- **Identification, Flags, Fragment Offset:** Fragmentation support.
- **TTL:** Prevents loops; decremented each hop.
- **Protocol:** Upper‑layer (TCP=6, UDP=17, ICMP=1).
- **Header Checksum:** Validates header only.
- **Src/Dst Address:** 32‑bit addresses.

### 3.2 Fragmentation vs PMTUD
- **Fragmentation (IPv4):** Routers may fragment if packet > link MTU and DF=0.
- **Issues:** Reassembly overhead, loss sensitivity; often avoided.
- **PMTUD:** Sender discovers end‑to‑end MTU by probing with DF=1 and reacting to ICMP "Fragmentation Needed"; modern **PLPMTUD** works without ICMP.

### 3.3 Addressing
- **CIDR:** Prefix notation (e.g., 192.0.2.10/24).
- **Private space:** 10/8, 172.16/12, 192.168/16.
- **Allocation:** Static/manual or dynamic via **DHCPv4** (address, mask, gateway, DNS).

## 4. IPv6 Fundamentals

### 4.1 IPv6 Header (high‑level)
- **Version (6).**
- **Traffic Class, Flow Label:** QoS and flow identification.
- **Payload Length:** Bytes after header.
- **Next Header:** Indicates upper‑layer or extension header.
- **Hop Limit:** Analog of TTL.
- **Src/Dst Address:** 128‑bit addresses.
- **No header checksum** (relies on L2 and L4).

### 4.2 Extension Headers
- **Hop‑by‑Hop Options:** Processed by each hop (used sparingly).
- **Routing:** Source routing info.
- **Fragment:** End hosts fragment (routers do not fragment IPv6); reassembly at destination.
- **Destination Options, AH/ESP:** Options and IPsec security.

### 4.3 Addressing & Allocation
- **Notation:** Hex colon format (e.g., 2001:db8:1::1234/64); zero compression and :: rules.
- **Types:** Global unicast, link‑local (fe80::/10), unique local (fc00::/7), multicast.
- **Interface ID:** Often 64‑bit; formed via EUI‑64 or random.
- **DHCPv6:** Stateful allocation; **SLAAC:** Stateless autoconfiguration via Router Advertisements.
- **ICMPv6 & ND:** Neighbor Discovery replaces ARP; uses **Router Solicitation/Advertisement**, **Neighbor Solicitation/Advertisement**.

### 4.4 MTU & PMTUD
- **Min link MTU:** IPv6 requires ≥ 1280 bytes.
- **PMTUD/PLPMTUD:** Discover path MTU; packets larger than path MTU must be fragmented at source or adjusted.

## 5. ICMP & ICMPv6
- **ICMP (v4):** Error and control messaging (echo, time exceeded, destination unreachable).
- **ICMPv6:** Required for IPv6 operation (ND, RA/RS, MLD for multicast), plus echo and errors.
- **Security note:** Filtering all ICMP breaks PMTUD and ND; allow essential types.

## 6. Internetworking Concepts
- **Autonomous System (AS):** Administrative domain running an IGP internally and BGP externally.
- **Peering vs Transit:**
	- **Peering:** ASes exchange traffic between their customers without payment.
	- **Transit:** One AS pays another to reach parts of the Internet it cannot reach directly.
- **Anycast:** Multiple servers share the same IP announced in BGP; clients reach nearest instance.

## 7. IPv6 Transition Mechanisms
- **Dual‑Stack:** Run IPv4 and IPv6 simultaneously; preferred for gradual migration.
- **Tunneling:** Encapsulate IPv6 over IPv4 (or vice‑versa); examples include GRE/IP‑in‑IP.
- **Translation:** **NAT64/DNS64** allow IPv6‑only clients to reach IPv4 services; DNS64 synthesizes AAAA records; NAT64 translates at gateway.
- **Other historical:** 6to4/Teredo (largely deprecated/legacy).

## 8. DHCP & SLAAC Details
- **DHCPv4:** DORA (Discover‑Offer‑Request‑ACK) sequence; options for gateway/DNS.
- **DHCPv6:** Solicit‑Advertise‑Request‑Reply; can deliver prefixes and options.
- **SLAAC:** Hosts build addresses from RA prefixes; privacy extensions randomize interface IDs.

## 9. Example Walkthroughs
- **IPv4 client on LAN:** DHCPv4 assigns 10.10.1.23/24, default gateway 10.10.1.1; ARP resolves gateway MAC; IP forwards and NATs at edge.
- **IPv6 client (dual‑stack):** Receives RA with prefix 2001:db8:10:1::/64; forms address via SLAAC; ND resolves router’s link‑local; upstream routed natively, no NAT.
- **PMTUD blackhole:** Firewalls dropping ICMP cause DF=1 probes to fail silently; PLPMTUD compensates by probing with different sizes within transport.

## 10. Key Terms
- **IHL, DSCP/ECN, TTL/Hop Limit, PMTUD/PLPMTUD, ND, RA/RS, DHCPv4/DHCPv6, SLAAC, AS, peering, transit, anycast, NAT64/DNS64, extension headers**

## 11. Quick Revision
- IPv4 vs IPv6 header differences (checksum, fragmentation behavior, extension headers).
- Addressing and allocation: DHCPv4 vs DHCPv6 vs SLAAC.
- ICMP/ICMPv6 roles and why blocking harms network operation.
- Transition: dual‑stack vs tunneling vs translation; when to use each.

## 12. Exam Tips
- Draw IPv4 and IPv6 headers and annotate key fields.
- Explain PMTUD and why IPv6 routers don’t fragment; show sender‑side fragmentation.
- Outline ND message types and contrast with ARP.
- Compare dual‑stack and NAT64/DNS64 with a migration scenario.

## 13. Practice Questions
1. Given an IPv6 prefix 2001:db8:20::/56, design four /64 LANs and show example host addresses with SLAAC.
2. Why is IPv4 fragmentation discouraged? Describe PMTUD and PLPMTUD mitigations.
3. Enumerate ICMPv6 message types used in ND and explain a typical address resolution sequence.
4. Describe dual‑stack vs NAT64/DNS64 deployment trade‑offs in an IPv6‑only client environment.
5. What is anycast? Provide an example of DNS anycast and its operational benefits.
