# Computer Networks – Chapter 06: Network Layer, Routing & Congestion (MCQs)

**Q1.** Which protocol maps IP addresses to MAC addresses in IPv4?
A. ICMP  
B. ARP  
C. RIP  
D. OSPF

Correct Answer: B  
Explanation: ARP resolves Layer-3 to Layer-2 addresses on local networks.

**Q2.** CIDR allows:
A. Classful addressing only  
B. Variable-length subnet masks and route aggregation  
C. Only /24 subnets  
D. Only IPv6 addressing

Correct Answer: B  
Explanation: CIDR uses prefixes with variable masks to efficiently allocate and summarize routes.

**Q3.** Link-state routing uses:
A. Distance vectors exchanged with neighbors only  
B. Global network map built from LSAs  
C. Random walks  
D. NAT tables

Correct Answer: B  
Explanation: OSPF floods link-state advertisements to build a complete topology.

**Q4.** RIP is characterized by:
A. Link-state algorithm  
B. Hop-count metric with distance vector  
C. Path vector for interdomain  
D. QoS routing

Correct Answer: B  
Explanation: RIP uses hop count and DV; suitable for small networks.

**Q5.** BGP is a:
A. Interior Gateway Protocol (IGP)  
B. Path vector Exterior Gateway Protocol (EGP)  
C. Link-state IGP  
D. Source routing protocol

Correct Answer: B  
Explanation: BGP exchanges paths with AS-level policies across domains.

**Q6.** ICMP is used for:
A. Reliable transport  
B. Control messages (errors, echo)  
C. Encryption  
D. ARP resolution

Correct Answer: B  
Explanation: ICMP reports errors and supports diagnostic tools (ping, traceroute).

**Q7.** Congestion occurs when:
A. Propagation delay is high  
B. Offered load exceeds network capacity leading to queue buildup  
C. Bandwidth is unlimited  
D. MAC address conflicts only

Correct Answer: B  
Explanation: Excessive traffic causes queue overflow and packet loss.

**Q8.** A common congestion avoidance technique is:
A. Increasing frame size arbitrarily  
B. RED (Random Early Detection) to signal congestion before buffers fill  
C. Disabling queues  
D. Removing routers

Correct Answer: B  
Explanation: RED drops/marks early to prevent queue overflow.

**Q9.** Which IPv4 field aids fragmentation?
A. TTL  
B. Flags/Fragment Offset  
C. Protocol  
D. Header checksum

Correct Answer: B  
Explanation: Flags (DF/MF) and fragment offset manage fragmentation/reassembly.

**Q10.** OSPF computes shortest paths using:
A. Bellman-Ford  
B. Dijkstra’s algorithm  
C. Floyd-Warshall  
D. Kruskal’s algorithm

Correct Answer: B  
Explanation: OSPF’s SPF uses Dijkstra over the link-state database.

**Q11.** ECN marks instead of drops primarily to:
A. Increase MTU  
B. Signal incipient congestion to endpoints  
C. Disable queueing  
D. Enforce TTL

Correct Answer: B  
Explanation: ECN with AQM informs TCP to slow before loss occurs.

**Q12.** PMTUD avoids fragmentation by:
A. Increasing TTL  
B. Probing path MTU and adjusting MSS  
C. Using VLANs  
D. Disabling ICMP entirely

Correct Answer: B  
Explanation: Path MTU discovery or PLPMTUD selects safe payload sizes.

**Q13.** BGP best path selection considers (among others):
A. Only shortest AS-PATH  
B. Local Preference, AS-PATH, Origin, MED  
C. VLAN ID, PCP  
D. TCP port

Correct Answer: B  
Explanation: BGP applies ordered attributes to choose routes.

**Q14.** OSPF area 0 is special because it:
A. Carries external routes only  
B. Is the backbone area connecting other areas  
C. Uses distance vector  
D. Requires RIP redistribution

Correct Answer: B  
Explanation: All inter-area traffic must transit the backbone.

**Q15.** A queue build-up with high latency but low loss indicates:
A. Bufferbloat  
B. Link failure  
C. MTU mismatch  
D. Routing loop

Correct Answer: A  
Explanation: Excessive buffering increases RTT; AQM/ECN mitigates.

**Q16.** ICMPv6 replaces ARP with:
A. DHCPv6  
B. Neighbor Discovery (ND)  
C. IGMP  
D. NTP

Correct Answer: B  
Explanation: ND resolves L3→L2 in IPv6 and handles router discovery.

**Q17.** Route aggregation reduces:
A. AS count  
B. Routing table size by summarizing prefixes  
C. MTU  
D. TTL

Correct Answer: B  
Explanation: CIDR summarization shrinks FIB/DFZ tables.

**Q18.** Traceroute infers paths by:
A. Reading routing tables  
B. Sending probes with incrementing TTL  
C. ARP scans  
D. BGP dumps

Correct Answer: B  
Explanation: Each hop returns ICMP Time Exceeded.

**Q19.** Which queueing discipline guarantees bandwidth shares?
A. DropTail  
B. WFQ  
C. FIFO  
D. Random

Correct Answer: B  
Explanation: Weighted Fair Queueing approximates max-min fairness.

**Q20.** An IPv4 packet with DF set and MTU < packet size will:
A. Fragment in-network  
B. Be dropped with ICMP Frag Needed  
C. Be tunneled  
D. Be padded

Correct Answer: B  
Explanation: DF prevents fragmentation; routers return ICMP type 3 code 4.
