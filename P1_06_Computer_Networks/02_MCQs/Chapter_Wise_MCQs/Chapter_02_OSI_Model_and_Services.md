# Computer Networks – Chapter 02: OSI Model & Services (MCQs)

Each question has one correct option. Answers include brief explanations.

1) How many layers are in the OSI model?
A. 4
B. 5
C. 7
D. 8
Answer: C
Explanation: The OSI model has 7 layers from Physical to Application.

2) Which layer is responsible for reliable end-to-end delivery (in OSI)?
A. Network
B. Transport
C. Session
D. Data Link
Answer: B
Explanation: Transport layer provides reliability, sequencing, and flow control.

3) A PDU at the Data Link layer is called:
A. Segment
B. Packet
C. Frame
D. Bitstream
Answer: C
Explanation: Data Link PDUs are frames; Network = packets, Transport = segments.

4) Which layer handles routing and logical addressing?
A. Physical
B. Data Link
C. Network
D. Session
Answer: C
Explanation: Network layer determines routes and manages IP addressing.

5) The service primitives Request, Indication, Response, Confirm relate to:
A. Connection setup only
B. OSI service interface between adjacent layers
C. Error detection
D. Encryption
Answer: B
Explanation: OSI models services via standardized primitives at layer interfaces.

6) Which is NOT a function of the Presentation layer?
A. Data encryption/decryption
B. Data compression
C. Syntax translation (e.g., XML, ASN.1)
D. Shortest-path routing
Answer: D
Explanation: Routing is a Network layer function, not Presentation.

7) SAP (Service Access Point) refers to:
A. A routing table entry
B. An endpoint where a higher layer accesses services of a lower layer
C. A cable connector
D. A security protocol
Answer: B
Explanation: SAP is the interface identifier where services are offered to upper layers.

8) Which layer establishes, manages, and terminates dialogues?
A. Session
B. Presentation
C. Application
D. Transport
Answer: A
Explanation: Session layer provides dialog control, synchronization, and checkpoints.

9) CRC is used primarily at:
A. Physical layer
B. Data Link layer
C. Network layer
D. Application layer
Answer: B
Explanation: Data Link performs frame-level error detection using CRC.

10) Mapping OSI to TCP/IP, the OSI Application/Presentation/Session roughly correspond to:
A. TCP/IP Network Interface
B. TCP/IP Internet
C. TCP/IP Transport
D. TCP/IP Application
Answer: D
Explanation: TCP/IP groups upper OSI layers into its Application layer.

11) Connection-oriented vs connectionless applies at which OSI layers?
A. Only Transport layer
B. Network and Transport layers
C. Only Application layer
D. Only Data Link layer
Answer: B
Explanation: Transport (TCP) and Network (IP is connectionless; X.25 is oriented) can provide either.

12) Encapsulation order when sending data from Application down is:
A. Frame → Packet → Segment → Data
B. Data → Segment → Packet → Frame → Bits
C. Data → Packet → Segment → Frame → Bits
D. Bits → Frame → Packet → Segment → Data
Answer: B
Explanation: Data is encapsulated as Segment (Transport), Packet (Network), Frame (Data Link), then Bits (Physical).

**Q13. Which statement best distinguishes service vs protocol?**

A. Service is on-the-wire bits; protocol is the API  
B. Service is what is offered upward; protocol is how peers cooperate  
C. Service is addressing; protocol is routing  
D. Service is encryption; protocol is compression

**Correct Answer:** B  
**Explanation:** Service defines functionality; protocol defines peer rules/format.

**Q14. The PDU names by layer (L2/L3/L4) are respectively:**

A. Segment/Packet/Frame  
B. Frame/Packet/Segment  
C. Packet/Frame/Segment  
D. Datagram/Frame/Packet

**Correct Answer:** B  
**Explanation:** L2=Frame, L3=Packet, L4=Segment (TCP) or Datagram (UDP).

**Q15. A zero TTL at a router causes:**

A. Silent drop  
B. ICMP Time Exceeded and drop  
C. Frame retransmission at L2  
D. TCP RST injection

**Correct Answer:** B  
**Explanation:** Routers decrement TTL; 0 triggers ICMP Time Exceeded.

**Q16. Which best describes a SAP (Service Access Point)?**

A. A physical connector pin  
B. A named interface boundary where SDUs are handed over  
C. A routing metric  
D. A checksum field

**Correct Answer:** B  
**Explanation:** SAPs identify the interface through which services are accessed.

**Q17. Selecting MSS appropriately primarily avoids:**

A. TCP handshake  
B. IP fragmentation  
C. MAC address learning  
D. TLS handshakes

**Correct Answer:** B  
**Explanation:** MSS sized to path MTU prevents packet fragmentation.

**Q18. End-to-end argument suggests integrity checks should:**

A. Only be at L2  
B. Only be at L3  
C. Exist at endpoints even if hop-by-hop checks exist  
D. Not be used due to overhead

**Correct Answer:** C  
**Explanation:** Lower layers can’t ensure application correctness; endpoints must validate.

**Q19. Which is most likely an L4 symptom in troubleshooting?**

A. FCS errors  
B. No link light  
C. Retransmission spikes and dupACKs  
D. TTL exceeded

**Correct Answer:** C  
**Explanation:** Retransmissions/dupACKs are transport behavior.

**Q20. Presentation-layer responsibilities include:**

A. IP addressing  
B. Data representation, compression, and encryption  
C. Port demux  
D. MAC learning

**Correct Answer:** B  
**Explanation:** Encoding and security transformations occur here or in app libraries.

**Q21. Which pair is correctly mapped?**

A. HTTP→L4, TCP→L3  
B. TLS→L6/L7, IP→L3  
C. ARP→L3, Ethernet→L1  
D. OSPF→L2

**Correct Answer:** B  
**Explanation:** TLS sits above transport; IP is network layer.

**Q22. Which factor most increases encapsulation overhead fraction?**

A. Larger payload objects  
B. Fewer RTTs  
C. Many small objects  
D. Higher bandwidth

**Correct Answer:** C  
**Explanation:** Small objects have proportionally more header/handshake overhead.
