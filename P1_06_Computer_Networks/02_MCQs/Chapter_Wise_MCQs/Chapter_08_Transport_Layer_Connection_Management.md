# Computer Networks – Chapter 08: Transport Layer & Connection Management (MCQs)

**Q1.** TCP establishes a connection using:
A. Two-way handshake  
B. Three-way handshake (SYN, SYN-ACK, ACK)  
C. Four-way handshake always  
D. No handshake

Correct Answer: B  
Explanation: SYN → SYN-ACK → ACK establishes bidirectional connection state.

**Q2.** UDP is:
A. Connection-oriented and reliable  
B. Connectionless and unreliable (best-effort)  
C. Always encrypted  
D. Message switching only

Correct Answer: B  
Explanation: UDP provides minimal transport without reliability/ordering.

**Q3.** TCP uses sequence numbers to:
A. Identify application type  
B. Order and acknowledge bytes in the stream  
C. Set IP addresses  
D. Control VLANs

Correct Answer: B  
Explanation: Sequence and ACK numbers track byte positions.

**Q4.** Flow control in TCP is achieved via:
A. Congestion window  
B. Receive window (advertised)  
C. TTL  
D. DHCP

Correct Answer: B  
Explanation: Receiver advertises window; sender limits data accordingly.

**Q5.** Congestion control in TCP includes:
A. Slow start, congestion avoidance, fast retransmit/recovery  
B. Only retransmissions  
C. Only rate limiting at application  
D. Only window scaling

Correct Answer: A  
Explanation: TCP adapts rate using algorithms to avoid congestion collapse.

**Q6.** RTT variation affects:
A. DNS caching only  
B. RTO (retransmission timeout) estimation  
C. VLAN tagging  
D. IP header checksum

Correct Answer: B  
Explanation: Adaptive RTO uses smoothed RTT and variance.

**Q7.** Ephemeral ports are:
A. Reserved for servers only  
B. Dynamically chosen client-side ports  
C. Only for UDP  
D. WAN-only

Correct Answer: B  
Explanation: Clients use ephemeral ports to initiate connections.

**Q8.** TCP termination typically uses:
A. Three-way FIN handshake  
B. Four segments (FIN, ACK, FIN, ACK)  
C. RST only  
D. No termination

Correct Answer: B  
Explanation: Each direction closes with FIN/ACK; total of four messages.

**Q9.** MSS refers to:
A. Maximum Segment Size in TCP excluding IP/TCP headers  
B. Maximum packet size including headers  
C. Maximum socket size  
D. Minimum socket size

Correct Answer: A  
Explanation: MSS is payload size per segment negotiated in TCP.

**Q10.** UDP checksum provides:
A. Error correction  
B. Optional error detection over pseudo-header + data  
C. Encryption  
D. Flow control

Correct Answer: B  
Explanation: UDP checksum detects errors; in IPv4 it’s optional, in IPv6 mandatory.

**Q11.** TCP fast retransmit triggers on:
A. Timer expiration only  
B. Three duplicate ACKs  
C. ECN marks only  
D. SYN timeout

Correct Answer: B  
Explanation: DupACKs indicate likely loss; sender retransmits promptly.

**Q12.** Window scaling is necessary when:
A. MSS < 536 B  
B. BDP exceeds 65,535 bytes  
C. RTT < 1 ms  
D. Using UDP

Correct Answer: B  
Explanation: Classic TCP window field is 16-bit; scaling extends range.

**Q13.** Head-of-line blocking is reduced by:
A. Single stream per connection  
B. Multiplexed independent streams (e.g., QUIC/HTTP/3)  
C. Disabling ACKs  
D. Using larger MTU

Correct Answer: B  
Explanation: Independent streams avoid blocking unrelated data on loss.

**Q14.** ECN-capable TCP indicates support via:
A. SYN options  
B. DSCP bits  
C. MSS option  
D. Urgent pointer

Correct Answer: A  
Explanation: ECN negotiated during handshake with ECE/CWR bits.

**Q15.** RTO should back off:
A. Linearly  
B. Exponentially  
C. Not at all  
D. Randomly

Correct Answer: B  
Explanation: Exponential backoff reduces congestion after repeated timeouts.

**Q16.** UDP-based transports add reliability via:
A. IP options  
B. Application-level ACKs and FEC  
C. MACsec  
D. VLANs

Correct Answer: B  
Explanation: Protocols like QUIC implement reliability atop UDP.

**Q17.** Zero window probe is used when:
A. Sender window is zero  
B. Receiver window is zero  
C. Congestion window is zero only  
D. SYN is dropped

Correct Answer: B  
Explanation: Sender checks if receiver can accept data again.

**Q18.** TCP keepalive helps detect:
A. MTU issues  
B. Half-open connections  
C. DNS failures  
D. VLAN misconfig

Correct Answer: B  
Explanation: Periodic probes verify peer liveness on idle connections.

**Q19.** RTT spikes with stable loss rate indicate:
A. Bufferbloat  
B. Link failure  
C. PMTUD blackhole  
D. DNS cache miss

Correct Answer: A  
Explanation: Deep buffers increase queuing delay under load.

**Q20.** Initial congestion window (initcwnd) today is typically:
A. 1 MSS  
B. 10 MSS  
C. 100 MSS  
D. Unlimited

Correct Answer: B  
Explanation: Common defaults use ~10 MSS for faster startup.
