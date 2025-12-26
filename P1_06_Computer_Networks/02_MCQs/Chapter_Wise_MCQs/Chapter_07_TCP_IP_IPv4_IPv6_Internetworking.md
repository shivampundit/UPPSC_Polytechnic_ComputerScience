# Computer Networks – Chapter 07: TCP/IP, IPv4, IPv6 & Internetworking (MCQs)

**Q1.** Which IPv4 field is decremented at each hop?
A. Identification  
B. TTL (Time To Live)  
C. Flags  
D. Protocol

Correct Answer: B  
Explanation: TTL prevents routing loops by limiting packet lifetime.

**Q2.** IPv6 differs from IPv4 by:
A. Using 64-bit addresses  
B. Having no header checksum field  
C. Requiring NAT  
D. Removing multicast

Correct Answer: B  
Explanation: IPv6 removes header checksum; end-to-end checks are left to upper layers.

**Q3.** NAT primarily translates:
A. MAC to IP  
B. Private IPs to public IPs at borders  
C. IPv6 to IPv4 always  
D. DNS names to IPs

Correct Answer: B  
Explanation: NAT maps private addresses to public for internet access.

**Q4.** DHCP provides:
A. Dynamic IP configuration (address, mask, gateway, DNS)  
B. Routing updates  
C. Encryption  
D. VLAN assignment only

Correct Answer: A  
Explanation: DHCP automates host IP configuration.

**Q5.** DNS record mapping a hostname to IPv4 address is:
A. MX  
B. A  
C. AAAA  
D. CNAME

Correct Answer: B  
Explanation: A records map names to IPv4; AAAA is for IPv6.

**Q6.** Path MTU discovery helps avoid:
A. ARP broadcasts  
B. IP fragmentation  
C. TCP retransmissions entirely  
D. DHCP renewals

Correct Answer: B  
Explanation: PMTUD finds smallest MTU along path and sets suitable packet size.

**Q7.** Dual-stack networking means:
A. Running TCP and UDP together  
B. Hosts support both IPv4 and IPv6 simultaneously  
C. Two NICs per host  
D. Two routers per path

Correct Answer: B  
Explanation: Dual-stack nodes speak both IPv4 and IPv6.

**Q8.** The protocol number in IPv4 header identifies:
A. Transport protocol (e.g., TCP=6, UDP=17)  
B. Link-layer type  
C. Application  
D. Router vendor

Correct Answer: A  
Explanation: It indicates payload’s upper-layer protocol.

**Q9.** Private IPv4 address ranges include:
A. 1.0.0.0/8  
B. 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16  
C. 8.8.8.0/24  
D. 203.0.113.0/24

Correct Answer: B  
Explanation: RFC 1918 defines private ranges used behind NAT.

**Q10.** IPv6 addresses are represented in:
A. Decimal dotted quad  
B. Hexadecimal colon-separated groups  
C. Binary strings only  
D. Base64

Correct Answer: B  
Explanation: IPv6 uses eight 16-bit hex groups separated by colons.

**Q11.** Stateless Address Autoconfiguration (SLAAC) uses:
A. DHCPv4  
B. ICMPv6 Router Advertisements  
C. ARP  
D. IGMPv6

Correct Answer: B  
Explanation: Routers advertise prefixes; hosts form addresses from them.

**Q12.** NPTv6/NAT66 is generally discouraged because it:
A. Breaks TCP  
B. Obscures end-to-end addressing and can hinder security  
C. Is incompatible with DNS  
D. Requires MPLS

Correct Answer: B  
Explanation: IPv6 favors end-to-end connectivity over address translation.

**Q13.** PMTUD failures due to blocked ICMP can be mitigated by:
A. Lowering TTL  
B. PLPMTUD (probe via transport)  
C. Disabling ECN  
D. Using UDP only

Correct Answer: B  
Explanation: PLPMTUD infers path MTU without ICMP reliance.

**Q14.** Anycast addresses primarily provide:
A. Per-flow load balancing to nearest instance  
B. Multicast delivery  
C. NAT traversal  
D. Link-layer redundancy

Correct Answer: A  
Explanation: Same address on multiple nodes; routing selects closest.

**Q15.** IPv6 extension headers should be:
A. Arbitrarily inserted mid-path  
B. Placed after the IPv6 header and ordered per RFC  
C. Encrypted by default  
D. Replaced by options field

Correct Answer: B  
Explanation: EHs follow IPv6 header; order matters for processing.

**Q16.** DNSSEC adds:
A. Confidentiality  
B. Integrity and origin authentication via signatures  
C. Compression  
D. Load balancing

Correct Answer: B  
Explanation: DNSSEC signs records using public-key cryptography.

**Q17.** NAT traversal techniques include:
A. GRE  
B. STUN/TURN/ICE  
C. RIP  
D. OSPF

Correct Answer: B  
Explanation: These protocols help establish UDP flows across NATs.

**Q18.** IPv6 link-local addresses start with:
A. fe80::/10  
B. fc00::/7  
C. 2001::/16  
D. ::1/128

Correct Answer: A  
Explanation: fe80::/10 used for on-link communications.

**Q19.** A DNS CNAME record maps:
A. Name → IP  
B. Name → canonical name alias  
C. IP → name  
D. Name → MX only

Correct Answer: B  
Explanation: CNAME aliases a name to another name.

**Q20.** IPv4 DF set and PMTUD engaged results in:
A. In-path fragmentation  
B. ICMP Frag Needed if too large  
C. Silent drop without error  
D. Automatic MSS increase

Correct Answer: B  
Explanation: DF prevents fragmentation; routers signal size limit.
