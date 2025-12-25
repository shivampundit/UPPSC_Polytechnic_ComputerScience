# Computer Networks – Quick Revision Notes (Ch01–Ch10)

- Models: OSI (7 layers) vs TCP/IP (Link, Internet, Transport, Application). Know PDUs (bits/frames/packets/segments) and encapsulation.
- Physical: Data rate, bandwidth, Nyquist (C = 2B log2 M), Shannon (C = B log2(1+SNR)), encoding (NRZ, Manchester), media (twisted pair, coax, fiber), propagation vs transmission delay.
- Link/MAC: Framing, error detection (Parity, CRC), ARQ (Stop-and-Wait, Go-Back-N, Selective Repeat), flow control, CSMA/CD (Ethernet), CSMA/CA (Wi‑Fi), switches, VLANs, STP.
- Network: IPv4/IPv6, CIDR, subnetting, NAT, ARP/ICMP, routing (distance vector, link state; RIP/OSPF/BGP), congestion control & QoS.
- Transport: TCP vs UDP, ports, 3‑way handshake, termination, reliability (ACK, seq, window), flow vs congestion control, timers (RTT/RTO), BDP.
- Upper layers: Session (dialog), Presentation (syntax, compression, encryption), Application (DNS, HTTP, SMTP/POP/IMAP, FTP, DHCP, SNMP).
- Security: TLS/SSL, IPSec, firewalls, VPN, hashing (SHA), symmetric vs asymmetric crypto.
- Performance: Throughput, latency, jitter, packet loss; effective rate with protocol overhead; efficiency in ARQ.

Exam Tips:
- Be able to compute subnet masks, usable hosts, and CIDR blocks quickly.
- Practice propagation/transmission delay and BDP/window size numericals.
- Recall differences: CSMA/CD vs CSMA/CA; TCP vs UDP; RIP vs OSPF vs BGP.
- Map OSI ↔ TCP/IP layers and typical protocols per layer.
