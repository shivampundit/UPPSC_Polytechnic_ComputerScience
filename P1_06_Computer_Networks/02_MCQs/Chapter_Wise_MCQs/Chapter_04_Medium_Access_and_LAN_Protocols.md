# Computer Networks – Chapter 04: Medium Access & LAN Protocols (MCQs)

**Q1.** CSMA/CD is primarily used in:
A. Wi‑Fi  
B. Half-duplex Ethernet (legacy)  
C. Cellular networks  
D. Fiber links

Correct Answer: B  
Explanation: Ethernet used CSMA/CD when collisions were possible (half-duplex).

**Q2.** CSMA/CA differs from CSMA/CD because it:
A. Detects collisions  
B. Avoids collisions using techniques like RTS/CTS  
C. Uses wired medium only  
D. Requires hubs

Correct Answer: B  
Explanation: Wi‑Fi uses CSMA/CA to reduce collisions on shared wireless medium.

**Q3.** Which is a LAN segmentation protocol adding tags to frames?
A. ARP  
B. VLAN (IEEE 802.1Q)  
C. RIP  
D. DHCP

Correct Answer: B  
Explanation: VLAN tagging inserts 802.1Q headers to separate broadcast domains.

**Q4.** The Spanning Tree Protocol (STP) prevents:
A. IP loops  
B. Layer-2 loops in switched networks  
C. DNS recursion  
D. TCP retransmissions

Correct Answer: B  
Explanation: STP disables redundant links to avoid MAC table instability.

**Q5.** Slotted ALOHA vs Pure ALOHA: Slotted ALOHA has:
A. Lower throughput  
B. Higher throughput due to slot alignment  
C. No slots  
D. Guaranteed delivery

Correct Answer: B  
Explanation: Slots reduce collision window, improving maximum throughput.

**Q6.** Ethernet frame minimum size exists to:
A. Ensure collision detection works (propagation time)  
B. Save bandwidth  
C. Allow jumbo frames  
D. Allocate IP addresses

Correct Answer: A  
Explanation: Minimum frame length supports CSMA/CD collision detection.

**Q7.** MAC address length is:
A. 32 bits  
B. 48 bits  
C. 64 bits  
D. 128 bits

Correct Answer: B  
Explanation: Standard Ethernet MAC addresses are 48-bit identifiers.

**Q8.** Hidden terminal problem is associated with:
A. Wired Ethernet  
B. 802.11 Wi‑Fi  
C. Optical fiber  
D. Satellite links only

Correct Answer: B  
Explanation: Wireless nodes may not sense each other, causing collisions.

**Q9.** Switch learns MAC addresses by:
A. ARP broadcasts only  
B. Source MAC of incoming frames mapped to ingress ports  
C. SNMP polling  
D. Static tables only

Correct Answer: B  
Explanation: Learning bridges populate tables from source MACs on frames.

**Q10.** Which access method is used by classic Ethernet?
A. Token passing  
B. CSMA/CD  
C. Polling  
D. TDMA

Correct Answer: B  
Explanation: Carrier Sense Multiple Access with Collision Detection.

**Q11.** 802.1Q VLAN tag includes which fields?
A. PCP, DEI, VLAN ID  
B. TTL, Protocol, Checksum  
C. SIP, DIP, DSCP  
D. Type, Code, Checksum

Correct Answer: A  
Explanation: VLAN tag contains Priority (PCP), Drop Eligible (DEI), and VLAN ID.

**Q12.** RSTP (802.1w) improves over STP primarily by:
A. Using L3 routing  
B. Faster convergence with new port roles/states  
C. Eliminating BPDUs  
D. Removing blocking state entirely

Correct Answer: B  
Explanation: RSTP speeds topology change handling and port state transitions.

**Q13.** 802.1p provides:
A. VLAN membership  
B. Layer-2 QoS via prioritization bits  
C. Loop prevention  
D. IP addressing

Correct Answer: B  
Explanation: 3-bit PCP indicates eight traffic classes for L2 QoS.

**Q14.** LACP (802.1AX) aggregates links to:
A. Increase MTU  
B. Provide redundancy and higher throughput via hashing  
C. Replace spanning tree  
D. Encrypt frames

Correct Answer: B  
Explanation: Link Aggregation balances flows across member links using hash policies.

**Q15.** RTS/CTS in Wi‑Fi primarily mitigates:
A. Exposed node problem  
B. Hidden node problem  
C. Multipath fading  
D. VLAN hopping

Correct Answer: B  
Explanation: Handshake reserves medium, reducing hidden node collisions.

**Q16.** Jumbo frames mainly improve:
A. Propagation delay  
B. Efficiency by reducing per-packet overhead on high-BDP links  
C. MAC learning speed  
D. IP fragmentation rate

Correct Answer: B  
Explanation: Larger payloads reduce header fraction and interrupts per byte.

**Q17.** A switch’s CAM table maps:
A. VLAN ID → IP  
B. MAC → Port (and VLAN)  
C. IP → Next hop  
D. Port → Spanning tree root

Correct Answer: B  
Explanation: MAC learning populates CAM for forwarding.

**Q18.** CSMA/CA uses inter-frame spaces like DIFS/SIFS to:
A. Detect jamming  
B. Prioritize certain control frames  
C. Negotiate duplex  
D. Signal VLANs

Correct Answer: B  
Explanation: Shorter SIFS prioritizes ACK/CTS over data transmissions.

**Q19.** PortFast in STP is used for:
A. Uplink links only  
B. Edge ports to skip listening/learning  
C. Disabling BPDU guard  
D. Enabling DHCP snooping

Correct Answer: B  
Explanation: End-host ports converge immediately; should be protected by BPDU Guard.

**Q20.** EtherType 0x8100 indicates:
A. IPv4  
B. VLAN-tagged frame (802.1Q)  
C. ARP  
D. IPv6

Correct Answer: B  
Explanation: 0x8100 marks presence of 802.1Q VLAN header.
