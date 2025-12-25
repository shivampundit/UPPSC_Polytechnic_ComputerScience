# Chapter 05: Data Link Protocols & Error Handling

## 1. Chapter Objective
Learn how the data link layer provides reliable transmission over unreliable media: framing, error detection/correction, and Automatic Repeat reQuest (ARQ) protocols (Stop‑and‑Wait, Go‑Back‑N, Selective Repeat). Understand sliding windows, throughput, and practical link protocols (HDLC/PPP).

## 2. Framing Methods
Frames delineate where a packet starts and ends on a link.

### 2.1 Character/Byte Count
- Frame begins with a length field indicating payload size.
- Simple but vulnerable if length field corrupted.

### 2.2 Byte Stuffing (Character‑oriented)
- Use special flag byte (e.g., `0x7E`). If flag appears in payload, insert escape byte (e.g., `0x7D`).
- Receiver removes escape before delivering data.
- Common in protocols like PPP (with HDLC‑like framing).

### 2.3 Bit Stuffing (Bit‑oriented)
- Flag pattern `01111110` marks frame boundaries.
- Sender inserts a `0` after any run of five consecutive `1`s in payload to avoid mimicking the flag.
- Receiver removes stuffed `0`s when decoding.

## 3. Error Control: Detection & Correction

### 3.1 Parity Checks
- **Even/odd parity** adds one bit to ensure total `1`s count parity.
- Detects single‑bit errors, not robust for multiple errors.

### 3.2 Checksums
- Sum words modulo $2^{16}$ or $2^{32}$; receiver recomputes and compares.
- Simple and fast; weaker than CRC for burst errors.

### 3.3 Cyclic Redundancy Check (CRC)
- Treat bitstream as coefficients of a polynomial over GF(2).
- Sender computes remainder of $M(x) \cdot x^r$ divided by generator $G(x)$; appends remainder (CRC) to frame.
- Receiver divides received polynomial by $G(x)$; remainder $= 0$ implies no detected error.
- Burst error detection excellent with well‑chosen $G(x)$ (e.g., CRC‑32).

### 3.4 Hamming Codes (Forward Error Correction)
- Add redundant parity bits enabling single‑bit error correction and double‑bit error detection.
- For data length $m$ and parity bits $r$, choose $r$ such that $2^r \ge m + r + 1$.

## 4. ARQ Protocols (Acknowledgments & Retransmissions)
Provide reliability using feedback (ACK/NACK) and timeouts.

### 4.1 Stop‑and‑Wait ARQ
- Sender transmits one frame and waits for ACK.
- If timeout before ACK, retransmit the frame.
- **Sequence numbers:** 1‑bit (0/1) to detect duplicates.
- **Efficiency:** Poor on long fat pipes; utilization $U \approx \frac{T_{tx}}{T_{tx} + 2\cdot T_{prop}}$ ignoring processing.

### 4.2 Go‑Back‑N (GBN)
- **Sliding window:** Sender maintains window of size $N$; can send up to $N$ unacknowledged frames.
- Receiver typically only accepts in‑order frames; out‑of‑order are discarded.
- On timeout for frame $k$, retransmit $k$ and all subsequent frames in window.
- **Pros:** Simpler receiver; **Cons:** Wastes bandwidth on errors (many retransmissions).

### 4.3 Selective Repeat (SR)
- Sender also uses window; receiver buffers out‑of‑order frames and sends selective ACKs (SACKs).
- On timeout, retransmit only missing frames.
- **Pros:** More efficient on lossy links; **Cons:** More complex state at receiver; window sizing must avoid ambiguity (typically window size $\le 2^{n-1}$ for $n$‑bit sequence numbers).

## 5. Sliding Window Fundamentals
- **Window size (W):** Max outstanding (unacked) frames the sender may transmit.
- **Throughput & Bandwidth‑Delay Product (BDP):** $\text{BDP} = R \cdot RTT$; to fully utilize link, choose $W \cdot \text{frame\_size} \approx \text{BDP}$.
- **ACK strategies:** Cumulative ACKs, selective ACKs; piggybacking ACKs on reverse traffic.

## 6. Practical Link Protocols

### 6.1 HDLC (High‑level Data Link Control)
- Bit‑oriented, uses **flag** `01111110`, **bit stuffing**, and **CRC**.
- Frame fields: Flag | Address | Control | Payload | FCS | Flag.
- Modes: Normal Response Mode (NRM), Asynchronous Balanced Mode (ABM).

### 6.2 PPP (Point‑to‑Point Protocol)
- Practical Internet link protocol (dial‑up, leased lines, tunnels).
- HDLC‑like framing with byte stuffing; uses **LCP** (Link Control Protocol) for setup and **NCP** (Network Control Protocol) for network layer configuration (e.g., IPCP for IP).
- Authentication: PAP/CHAP; supports multiple network protocols.

## 7. Error Handling Strategies
- **Timeouts:** Detect lost frames; choose based on RTT estimates.
- **ACK/NACK:** Positive acknowledgment (ACK) or explicit negative acknowledgment (NAK/NACK).
- **Retransmission policies:** Exponential backoff on contention networks; per‑frame timers.
- **Flow control:** Prevent receiver buffer overflow (window‑based, credit‑based).

## 8. Performance Examples
- Given link rate $R = 10\,\text{Mbps}$, frame size $S = 1500\,\text{bytes}$, and RTT $= 20\,\text{ms}$:
	- $\text{BDP} = R \cdot RTT = 10^7 \cdot 0.02 = 2 \times 10^5\,\text{bits} \approx 25\,\text{kB}$.
	- Frames in flight to fill pipe $\approx \frac{25\,\text{kB}}{1.5\,\text{kB}} \approx 17$; choose $W \approx 16\text{–}32$.

## 9. Quick Revision
- Framing: byte vs bit stuffing; why flags need stuffing.
- Error detection: parity vs checksum vs CRC; FEC with Hamming.
- ARQ: Stop‑and‑Wait vs GBN vs SR; trade‑offs and window sizing.
- HDLC/PPP basics and their use cases.

## 10. Exam Tips
- Draw bit‑stuffing example around `01111110` and show sender/receiver behavior.
- Compute BDP and pick appropriate window size for a given link.
- Explain difference between cumulative ACKs and selective ACKs.
- Compare Go‑Back‑N and Selective Repeat for lossy channels.

## 11. Practice Questions
1. Show how CRC detects burst errors and outline sender/receiver computations using $G(x)$. Why is CRC stronger than checksums?
2. For Stop‑and‑Wait, derive utilization given $T_{tx}$ and $T_{prop}$, and explain when it becomes unacceptable.
3. In GBN with window size $W=8$, what happens when frame 3 is lost? Detail retransmission and ACK behavior.
4. In SR with $n=3$ sequence bits, what is the maximum safe window size? Explain ambiguity issues.
5. Compare PPP and HDLC framing; when would you prefer PPP for IP links?
