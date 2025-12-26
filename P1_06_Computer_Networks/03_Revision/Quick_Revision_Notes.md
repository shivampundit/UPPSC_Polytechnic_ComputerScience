# Computer Networks – Quick Revision Notes (Ch01–Ch10)

- Models: OSI (7 layers) vs TCP/IP (Link, Internet, Transport, Application). Know PDUs (bits/frames/packets/segments) and encapsulation.
- Physical: Data rate, bandwidth, Nyquist (C = 2B log2 M), Shannon (C = B log2(1+SNR)), encoding (NRZ, Manchester), media (twisted pair, coax, fiber), propagation vs transmission delay.
- Link/MAC: Framing, error detection (Parity, CRC), ARQ (Stop-and-Wait, Go-Back-N, Selective Repeat), flow control, CSMA/CD (Ethernet), CSMA/CA (Wi‑Fi), switches, VLANs, STP.
- Network: IPv4/IPv6, CIDR, subnetting, NAT, ARP/ICMP, routing (distance vector, link state; RIP/OSPF/BGP), congestion control & QoS.
- Transport: TCP vs UDP, ports, 3‑way handshake, termination, reliability (ACK, seq, window), flow vs congestion control, timers (RTT/RTO), BDP.
- Upper layers: Session (dialog), Presentation (syntax, compression, encryption), Application (DNS, HTTP, SMTP/POP/IMAP, FTP, DHCP, SNMP).
- Security: TLS/SSL, IPSec, firewalls, VPN, hashing (SHA), symmetric vs asymmetric crypto.
- Performance: Throughput, latency, jitter, packet loss; effective rate with protocol overhead; efficiency in ARQ.

## Advanced Quick Reference
- BDP: $\text{BDP} = R \times \text{RTT}$; set window $\ge$ BDP for full utilization.
- Stop-and-Wait utilization: $U = \dfrac{t_{tx}}{t_{tx} + 2\,\text{RTT}}$; pipeline to improve.
- TCP timers: $\text{RTO} \approx \text{SRTT} + \max(4\,\text{RTTVAR}, G)$; backoff on loss.
- ECN/AQM: Mark before drop to control queues; CoDel/PIE target standing queue.
- PMTUD: Avoid fragmentation; typical Internet path MTU 1500 B; IPv6 doesn’t fragment in-network.
- Goodput vs throughput: Remove headers, retransmissions, TLS/TCP handshakes from rate.
- Wi‑Fi efficiency: Use aggregate frames (A-MPDU/A-MSDU), OFDMA/MU‑MIMO, minimize airtime.

## Troubleshooting Cheatsheet
- L1: No link light, high FEC errors → check cable, optics, power.
- L2: FCS errors, MAC flaps → duplex mismatch, bad cables, loops (check STP).
- L3: TTL exceeded/ICMP unreachable → routing loop, missing route/ACL.
- L4: DupACK bursts, RTO spikes → congestion/loss, bufferbloat (check ECN/AQM).
- L7: High TTFB, many 301/302 → backend latency, chatty protocols, DNS.

## Common Pitfalls
- Ignoring propagation delay on long-haul links (underestimating window size).
- Small MSS causing header-dominated traffic; excessive tiny objects.
- MTU mismatches → blackholing due to ICMP blocked (PLPMTUD helps).
- Overtrusting lower-layer checksums; add end-to-end validation.

