# Computer Networks – Chapter 08: Transport Layer & Connection Management (MCQs)

1) TCP establishes a connection using:
A. Two-way handshake
B. Three-way handshake (SYN, SYN-ACK, ACK)
C. Four-way handshake always
D. No handshake
Answer: B
Explanation: SYN → SYN-ACK → ACK establishes bidirectional connection state.

2) UDP is:
A. Connection-oriented and reliable
B. Connectionless and unreliable (best-effort)
C. Always encrypted
D. Message switching only
Answer: B
Explanation: UDP provides minimal transport without reliability/ordering.

3) TCP uses sequence numbers to:
A. Identify application type
B. Order and acknowledge bytes in the stream
C. Set IP addresses
D. Control VLANs
Answer: B
Explanation: Sequence and ACK numbers track byte positions.

4) Flow control in TCP is achieved via:
A. Congestion window
B. Receive window (advertised)
C. TTL
D. DHCP
Answer: B
Explanation: Receiver advertises window; sender limits data accordingly.

5) Congestion control in TCP includes:
A. Slow start, congestion avoidance, fast retransmit/recovery
B. Only retransmissions
C. Only rate limiting at application
D. Only window scaling
Answer: A
Explanation: TCP adapts rate using algorithms to avoid congestion collapse.

6) RTT variation affects:
A. DNS caching only
B. RTO (retransmission timeout) estimation
C. VLAN tagging
D. IP header checksum
Answer: B
Explanation: Adaptive RTO uses smoothed RTT and variance.

7) Ephemeral ports are:
A. Reserved for servers only
B. Dynamically chosen client-side ports
C. Only for UDP
D. WAN-only
Answer: B
Explanation: Clients use ephemeral ports to initiate connections.

8) TCP termination typically uses:
A. Three-way FIN handshake
B. Four segments (FIN, ACK, FIN, ACK)
C. RST only
D. No termination
Answer: B
Explanation: Each direction closes with FIN/ACK; total of four messages.

9) MSS refers to:
A. Maximum Segment Size in TCP excluding IP/TCP headers
B. Maximum packet size including headers
C. Maximum socket size
D. Minimum socket size
Answer: A
Explanation: MSS is payload size per segment negotiated in TCP.

10) UDP checksum provides:
A. Error correction
B. Optional error detection over pseudo-header + data
C. Encryption
D. Flow control
Answer: B
Explanation: UDP checksum detects errors; in IPv4 it’s optional, in IPv6 mandatory.
