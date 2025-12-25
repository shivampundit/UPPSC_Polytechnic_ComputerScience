# Computer Networks – Chapter 07: TCP/IP, IPv4, IPv6 & Internetworking (MCQs)

1) Which IPv4 field is decremented at each hop?
A. Identification
B. TTL (Time To Live)
C. Flags
D. Protocol
Answer: B
Explanation: TTL prevents routing loops by limiting packet lifetime.

2) IPv6 differs from IPv4 by:
A. Using 64-bit addresses
B. Having no header checksum field
C. Requiring NAT
D. Removing multicast
Answer: B
Explanation: IPv6 removes header checksum; end-to-end checks are left to upper layers.

3) NAT primarily translates:
A. MAC to IP
B. Private IPs to public IPs at borders
C. IPv6 to IPv4 always
D. DNS names to IPs
Answer: B
Explanation: NAT maps private addresses to public for internet access.

4) DHCP provides:
A. Dynamic IP configuration (address, mask, gateway, DNS)
B. Routing updates
C. Encryption
D. VLAN assignment only
Answer: A
Explanation: DHCP automates host IP configuration.

5) DNS record mapping a hostname to IPv4 address is:
A. MX
B. A
C. AAAA
D. CNAME
Answer: B
Explanation: A records map names to IPv4; AAAA is for IPv6.

6) Path MTU discovery helps avoid:
A. ARP broadcasts
B. IP fragmentation
C. TCP retransmissions entirely
D. DHCP renewals
Answer: B
Explanation: PMTUD finds smallest MTU along path and sets suitable packet size.

7) Dual-stack networking means:
A. Running TCP and UDP together
B. Hosts support both IPv4 and IPv6 simultaneously
C. Two NICs per host
D. Two routers per path
Answer: B
Explanation: Dual-stack nodes speak both IPv4 and IPv6.

8) The protocol number in IPv4 header identifies:
A. Transport protocol (e.g., TCP=6, UDP=17)
B. Link-layer type
C. Application
D. Router vendor
Answer: A
Explanation: It indicates payload’s upper-layer protocol.

9) Private IPv4 address ranges include:
A. 1.0.0.0/8
B. 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16
C. 8.8.8.0/24
D. 203.0.113.0/24
Answer: B
Explanation: RFC 1918 defines private ranges used behind NAT.

10) IPv6 addresses are represented in:
A. Decimal dotted quad
B. Hexadecimal colon-separated groups
C. Binary strings only
D. Base64
Answer: B
Explanation: IPv6 uses eight 16-bit hex groups separated by colons.
