# Computer Networks — At a Glance

- OSI↔TCP/IP: App/Pres/Session → Application; Transport ↔ Transport; Network ↔ Internet; Data Link/Physical ↔ Link.
- PDUs: Physical=bits; Data Link=frame; Network=packet; Transport=segment/datagram.
- Common Ports: HTTP 80, HTTPS 443, DNS 53, DHCP 67/68, SMTP 25, IMAP 143, POP3 110, SSH 22, FTP 20/21, SNMP 161/162, NTP 123, Telnet 23, LDAP 389, RDP 3389.
- IPv4 Header (key fields): Version, IHL, DSCP/ECN, Total Length, ID/Flags/Frag Offset, TTL, Protocol, Header Checksum, Src/Dst IP, Options.
- IPv6 vs IPv4: 128-bit addresses; no header checksum; extension headers; no router fragmentation; larger header (fixed 40B), simplified fields.
- Subnetting Quick: Hosts per subnet = 2^(32-mask) − 2; Networks per /26 in /24 = 4; First usable = network+1; Broadcast = last address.
- Throughput Quick: TCP goodput ≈ MSS/RTT (lossless small cwnd); Window-limited ≈ min(cwnd, rwnd)/RTT; BDP = bandwidth × RTT → needed window.
- Delay Types: Propagation = distance / medium speed (~2×10^8 m/s in fiber); Transmission = bits / link rate; Queuing = wait in buffers; Processing = header checks.
- Capacity Formulas: Nyquist C = 2B·log2(M); Shannon C = B·log2(1+SNR_linear); SNR_dB = 10·log10(S/N); +3 dB ≈ ×2 power.
- Ethernet Essentials: MAC 48-bit; MTU 1500B; VLAN tag 802.1Q (TPID 0x8100, PCP, DEI, VID); STP avoids loops; full-duplex switched LANs.
- Wi‑Fi Essentials: CSMA/CA; 2.4/5 GHz bands; WPA2/WPA3; 802.11n/ac/ax; hidden/exposed node issues; RTS/CTS optional.
- TCP Lifecycle: 3-way handshake (SYN, SYN‑ACK, ACK); MSS from MTU; Congestion control (slow start, avoidance, fast recovery); 4-way termination with FIN/ACK; RTO via RTT estimates.
- NAT Quick: SNAT (outbound), DNAT (inbound), PAT (many→one with ports); breaks end‑to‑end; use ALGs for some protocols.
- Routing Quick: RIP (DV, hop-count), OSPF (LS, SPF), BGP (path‑vector, policies); CIDR aggregates prefixes; ICMP for diagnostics; ARP resolves MACs.
- Security Quick: TLS provides auth + confidentiality + integrity; certificates (X.509), CA trust; PFS with (EC)DHE; IPSec AH (auth) vs ESP (encap + encrypt).
- Tools Cheat Sheet: ping, tracert/traceroute, ipconfig/ifconfig, nslookup/dig, netstat, arp -a, route print, telnet/ssh for port tests, curl for HTTP.
