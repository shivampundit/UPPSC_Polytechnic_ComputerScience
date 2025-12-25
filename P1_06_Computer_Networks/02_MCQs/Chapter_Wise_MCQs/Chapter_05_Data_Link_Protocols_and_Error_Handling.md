# Computer Networks – Chapter 05: Data Link Protocols & Error Handling (MCQs)

1) Hamming distance between codewords determines:
A. Bandwidth
B. Error detection/correction capability
C. Propagation delay
D. Routing cost
Answer: B
Explanation: Minimum Hamming distance dictates detectable/correctable errors.

2) CRC is preferred because it:
A. Is trivial to compute only
B. Detects burst errors efficiently
C. Requires no polynomial
D. Works only on wireless
Answer: B
Explanation: CRC detects common error patterns including bursts.

3) In Stop-and-Wait ARQ, a NAK indicates:
A. Successful receipt
B. A lost ACK only
C. An error detected; retransmission required
D. Window expansion
Answer: C
Explanation: NAK triggers retransmission of the previous frame.

4) Go-Back-N ARQ retransmits:
A. Only the erroneous frame
B. The entire window including the error and subsequent frames
C. Nothing; it waits
D. Only ACKs
Answer: B
Explanation: GBN restarts from the lost/errored frame onward.

5) Selective Repeat ARQ improves efficiency by:
A. Dropping all frames
B. Retransmitting only erroneous/lost frames
C. Reducing window to 1
D. Using only parity
Answer: B
Explanation: SR buffers out-of-order frames and requests only missing ones.

6) Bit stuffing is used in:
A. Character-oriented protocols only
B. Bit-oriented framing (e.g., HDLC) to avoid flag patterns in data
C. Transport layer
D. Application layer
Answer: B
Explanation: Stuffing prevents accidental flag sequences within data.

7) Which is NOT an error detection method?
A. Parity
B. Checksum
C. CRC
D. Token passing
Answer: D
Explanation: Token passing is an access method, not error detection.

8) Flow control prevents:
A. Routing loops
B. Sender overrunning receiver buffers
C. Wireless interference
D. IP fragmentation
Answer: B
Explanation: Flow control (e.g., sliding window) matches sender rate to receiver.

9) Acknowledgment number in data link protocols typically refers to:
A. Next expected frame
B. Last correctly received frame
C. Total bytes sent
D. Hop count
Answer: A
Explanation: Cumulative ACKs often indicate next sequence expected.

10) Checksum is weaker than CRC because:
A. It’s more complex
B. It misses certain bit permutations easier than CRC
C. It detects all errors
D. It cannot be computed quickly
Answer: B
Explanation: CRC polynomial division offers stronger burst error detection.
