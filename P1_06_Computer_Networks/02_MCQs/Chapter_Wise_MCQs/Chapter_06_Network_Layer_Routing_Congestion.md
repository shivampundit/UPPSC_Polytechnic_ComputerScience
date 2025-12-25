# Computer Networks – Chapter 06: Network Layer, Routing & Congestion (MCQs)

1) Which protocol maps IP addresses to MAC addresses in IPv4?
A. ICMP
B. ARP
C. RIP
D. OSPF
Answer: B
Explanation: ARP resolves Layer-3 to Layer-2 addresses on local networks.

2) CIDR allows:
A. Classful addressing only
B. Variable-length subnet masks and route aggregation
C. Only /24 subnets
D. Only IPv6 addressing
Answer: B
Explanation: CIDR uses prefixes with variable masks to efficiently allocate and summarize routes.

3) Link-state routing uses:
A. Distance vectors exchanged with neighbors only
B. Global network map built from LSAs
C. Random walks
D. NAT tables
Answer: B
Explanation: OSPF floods link-state advertisements to build a complete topology.

4) RIP is characterized by:
A. Link-state algorithm
B. Hop-count metric with distance vector
C. Path vector for interdomain
D. QoS routing
Answer: B
Explanation: RIP uses hop count and DV; suitable for small networks.

5) BGP is a:
A. Interior Gateway Protocol (IGP)
B. Path vector Exterior Gateway Protocol (EGP)
C. Link-state IGP
D. Source routing protocol
Answer: B
Explanation: BGP exchanges paths with AS-level policies across domains.

6) ICMP is used for:
A. Reliable transport
B. Control messages (errors, echo)
C. Encryption
D. ARP resolution
Answer: B
Explanation: ICMP reports errors and supports diagnostic tools (ping, traceroute).

7) Congestion occurs when:
A. Propagation delay is high
B. Offered load exceeds network capacity leading to queue buildup
C. Bandwidth is unlimited
D. MAC address conflicts only
Answer: B
Explanation: Excessive traffic causes queue overflow and packet loss.

8) A common congestion avoidance technique is:
A. Increasing frame size arbitrarily
B. RED (Random Early Detection) to signal congestion before buffers fill
C. Disabling queues
D. Removing routers
Answer: B
Explanation: RED drops/marks early to prevent queue overflow.

9) Which IPv4 field aids fragmentation?
A. TTL
B. Flags/Fragment Offset
C. Protocol
D. Header checksum
Answer: B
Explanation: Flags (DF/MF) and fragment offset manage fragmentation/reassembly.

10) OSPF computes shortest paths using:
A. Bellman-Ford
B. Dijkstra’s algorithm
C. Floyd-Warshall
D. Kruskal’s algorithm
Answer: B
Explanation: OSPF’s SPF uses Dijkstra over the link-state database.
