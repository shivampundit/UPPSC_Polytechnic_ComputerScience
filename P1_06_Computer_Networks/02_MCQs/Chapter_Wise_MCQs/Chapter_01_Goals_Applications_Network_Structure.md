# Computer Networks – Chapter 01: Goals, Applications & Network Structure (MCQs)

1) A primary goal of computer networks is:
A. Maximizing CPU clock speed
B. Resource sharing and communication
C. Reducing RAM usage
D. Eliminating storage devices
Answer: B
Explanation: Networks enable resource sharing (files, printers) and communication.

2) Which is NOT a common network topology?
A. Star
B. Ring
C. Mesh
D. Cube
Answer: D
Explanation: Standard topologies include bus, star, ring, and mesh.

3) Which network type typically spans a city?
A. LAN
B. MAN
C. WAN
D. PAN
Answer: B
Explanation: MAN covers metropolitan areas; LAN is local; WAN spans countries.

4) The network “edge” primarily consists of:
A. Routers forwarding packets
B. End systems (hosts) and access networks
C. Optical cores only
D. Firewalls only
Answer: B
Explanation: Edge includes end hosts and access technologies connecting them.

5) Packet switching differs from circuit switching because packet switching:
A. Reserves bandwidth end-to-end
B. Sends data in discrete packets with statistical multiplexing
C. Requires dedicated physical lines
D. Prohibits routing
Answer: B
Explanation: Packet switching uses shared links and no dedicated circuits.

6) Which device operates at Layer 2 of OSI and forwards frames based on MAC?
A. Router
B. Switch
C. Hub
D. Repeater
Answer: B
Explanation: Switches are Layer-2 devices; routers operate at Layer 3.

7) Throughput is best defined as:
A. Time to first byte
B. Number of bits delivered per unit time
C. Total propagation delay
D. Number of hops
Answer: B
Explanation: Throughput measures delivery rate (e.g., Mbps).

8) Latency is influenced by:
A. Transmission delay and propagation delay
B. Only storage capacity
C. Only CPU speed
D. Number of users online only
Answer: A
Explanation: Latency includes processing, queuing, transmission, and propagation.

9) Which standard defines Ethernet for LANs?
A. IEEE 802.3
B. IEEE 802.11
C. ITU-T H.323
D. ISO 9001
Answer: A
Explanation: 802.3 is Ethernet; 802.11 is Wi‑Fi.

10) Which statement is TRUE about hubs vs switches?
A. Hubs segment collision domains
B. Switches flood all frames forever
C. Hubs are multiport repeaters; switches forward by MAC tables
D. Switches cannot learn MAC addresses
Answer: C
Explanation: Switches learn MACs and create separate collision domains.

**Q11. Which latency component dominates tail (p99) under moderate load?**

A. Processing delay  
B. Queuing delay  
C. Transmission delay  
D. Propagation delay

**Correct Answer:** B  
**Explanation:** Queueing variance increases sharply with utilization, inflating tails.

**Q12. Goodput differs from throughput primarily by excluding:**

A. Payload data  
B. Header overhead and retransmissions  
C. Application bytes  
D. Any TLS records

**Correct Answer:** B  
**Explanation:** Goodput counts useful payload only, excluding protocol overhead/loss.

**Q13. Transmission delay for 1500 bytes on 100 Mbps is approximately:**

A. 12 µs  
B. 120 µs  
C. 1.2 ms  
D. 12 ms

**Correct Answer:** B  
**Explanation:** (1500×8)/1e8 ≈ 120 microseconds.

**Q14. ECMP in leaf–spine fabrics typically balances:**

A. Bytes per‑packet round‑robin  
B. Flows via hash of header 5‑tuple  
C. VLANs evenly per trunk  
D. TCP streams by ACK count

**Correct Answer:** B  
**Explanation:** Flow hashing preserves per‑flow ordering while distributing load.

**Q15. Anycast addressing mainly improves:**

A. In‑order delivery guarantees  
B. Latency to nearest replica  
C. Broadcast storm control  
D. ARP cache stability

**Correct Answer:** B  
**Explanation:** Anycast directs clients to topologically closest service instance.

**Q16. The most direct way to reduce propagation delay is to:**

A. Increase link bandwidth  
B. Shorten path length  
C. Use jumbo frames  
D. Disable CRC

**Correct Answer:** B  
**Explanation:** Propagation is distance‑bounded at near‑constant signal speed.

**Q17. AQM algorithms (e.g., CoDel) primarily aim to reduce:**

A. Bit errors  
B. Persistent queueing latency  
C. MAC spoofing  
D. Path MTU

**Correct Answer:** B  
**Explanation:** AQMs manage standing queues to curb latency/bufferbloat.

**Q18. Separating naming (DNS) from addressing (IP) allows:**

A. Larger headers  
B. Mobility/renumbering without breaking references  
C. ARP elimination  
D. Stateless routing

**Correct Answer:** B  
**Explanation:** Names remain stable as addresses change, enabling agility.

**Q19. For many tiny flows (web assets), best optimization is to:**

A. Increase buffers everywhere  
B. Reduce round trips and reuse connections  
C. Use smaller MSS  
D. Disable ACKs

**Correct Answer:** B  
**Explanation:** Reducing RTTs and connection setups dominates completion time.

**Q20. The RED/USE observability approach emphasizes tracking:**

A. Number of VLANs configured  
B. Rate/Errors/Duration and Utilization/Saturation/Errors  
C. MAC OUIs only  
D. Router CLI command count

**Correct Answer:** B  
**Explanation:** RED/USE highlights capacity, saturation, and error hot spots.
