# Computer Networks – Chapter 05: Data Link Protocols & Error Handling (MCQs)

**Q1.** Hamming distance between codewords determines:
A. Bandwidth  
B. Error detection/correction capability  
C. Propagation delay  
D. Routing cost

Correct Answer: B  
Explanation: Minimum Hamming distance dictates detectable/correctable errors.

**Q2.** CRC is preferred because it:
A. Is trivial to compute only  
B. Detects burst errors efficiently  
C. Requires no polynomial  
D. Works only on wireless

Correct Answer: B  
Explanation: CRC detects common error patterns including bursts.

**Q3.** In Stop-and-Wait ARQ, a NAK indicates:
A. Successful receipt  
B. A lost ACK only  
C. An error detected; retransmission required  
D. Window expansion

Correct Answer: C  
Explanation: NAK triggers retransmission of the previous frame.

**Q4.** Go-Back-N ARQ retransmits:
A. Only the erroneous frame  
B. The entire window including the error and subsequent frames  
C. Nothing; it waits  
D. Only ACKs

Correct Answer: B  
Explanation: GBN restarts from the lost/errored frame onward.

**Q5.** Selective Repeat ARQ improves efficiency by:
A. Dropping all frames  
B. Retransmitting only erroneous/lost frames  
C. Reducing window to 1  
D. Using only parity

Correct Answer: B  
Explanation: SR buffers out-of-order frames and requests only missing ones.

**Q6.** Bit stuffing is used in:
A. Character-oriented protocols only  
B. Bit-oriented framing (e.g., HDLC) to avoid flag patterns in data  
C. Transport layer  
D. Application layer

Correct Answer: B  
Explanation: Stuffing prevents accidental flag sequences within data.

**Q7.** Which is NOT an error detection method?
A. Parity  
B. Checksum  
C. CRC  
D. Token passing

Correct Answer: D  
Explanation: Token passing is an access method, not error detection.

**Q8.** Flow control prevents:
A. Routing loops  
B. Sender overrunning receiver buffers  
C. Wireless interference  
D. IP fragmentation

Correct Answer: B  
Explanation: Flow control (e.g., sliding window) matches sender rate to receiver.

**Q9.** Acknowledgment number in data link protocols typically refers to:
A. Next expected frame  
B. Last correctly received frame  
C. Total bytes sent  
D. Hop count

Correct Answer: A  
Explanation: Cumulative ACKs often indicate next sequence expected.

**Q10.** Checksum is weaker than CRC because:
A. It’s more complex  
B. It misses certain bit permutations easier than CRC  
C. It detects all errors  
D. It cannot be computed quickly

Correct Answer: B  
Explanation: CRC polynomial division offers stronger burst error detection.

**Q11.** For Stop-and-Wait ARQ, utilization U ≈:
A. 1  
B. Tt/(Tt+2×RTT)  
C. RTT/Tt  
D. (Tt+RTT)/Tt

Correct Answer: B  
Explanation: Sender idle waiting for ACK; Tt is transmission time.

**Q12.** In Selective Repeat, window size must be ≤:
A. Sequence space  
B. Half the sequence space  
C. Twice the sequence space  
D. Unbounded

Correct Answer: B  
Explanation: To avoid ambiguity, SR uses window ≤ N/2 where N is sequence modulus.

**Q13.** PPP vs HDLC: PPP primarily adds:
A. Encryption  
B. LCP/NCP for link and network layer configuration  
C. Token passing  
D. VLAN tagging

Correct Answer: B  
Explanation: PPP negotiates options (LCP) and carries protocols (NCP).

**Q14.** CRC-32 with generator polynomial of degree 32 detects all:
A. Single-bit errors only  
B. Double-bit errors and bursts shorter than 32 bits  
C. Only odd-bit errors  
D. Parity errors

Correct Answer: B  
Explanation: Proper polynomials guarantee detection properties including burst bounds.

**Q15.** Piggybacking ACKs in sliding window mainly reduces:
A. Sequence space  
B. Control overhead  
C. Error rate  
D. Propagation delay

Correct Answer: B  
Explanation: ACK information can be carried with data to save frames.

**Q16.** Bit error rate (BER) increase most directly causes:
A. Higher throughput  
B. More retransmissions and lower goodput  
C. Larger windows  
D. Shorter RTT

Correct Answer: B  
Explanation: Errors trigger ARQ, reducing effective throughput.

**Q17.** HDLC uses flag 0x7E to:
A. Indicate VLAN  
B. Delimit frames  
C. Signal pause  
D. Start CRC seed

Correct Answer: B  
Explanation: 0x7E marks frame boundaries; bit stuffing avoids false flags.

**Q18.** Link-layer security standard for Ethernet is:
A. IPSec  
B. MACsec (802.1AE)  
C. TLS  
D. DTLS

Correct Answer: B  
Explanation: MACsec provides hop-by-hop confidentiality/integrity on L2.

**Q19.** In GBN, a single loss within a large window typically:
A. Retransmits only that frame  
B. Retransmits all outstanding frames after the loss  
C. Triggers selective repeat  
D. Increases MSS

Correct Answer: B  
Explanation: GBN restarts from the missing sequence onward.

**Q20.** A good checksum property is:
A. Dependence on bit order only  
B. Low collision probability for common error patterns  
C. Replacing CRC entirely  
D. Being non-linear and cryptographic

Correct Answer: B  
Explanation: Checksums should catch frequent error modes though weaker than CRC.
