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
