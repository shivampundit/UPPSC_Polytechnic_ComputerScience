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

### 3.5 CRC Generator Polynomials (Practical Choices)
- Common generators: CRC‑16 (X25), CRC‑32 (Ethernet), CRC‑32C (Castagnoli), CRC‑64 for large blocks.
- Detection capabilities (with proper framing):
	- Detects all single‑bit errors and all double‑bit errors provided $G(x)$ has at least three terms.
	- Detects all odd‑numbered bit errors if $(x+1)$ is a factor of $G(x)$.
	- Detects all burst errors shorter than the degree of $G(x)$; for longer bursts, undetected probability ≈ $2^{-r}$ where $r$ is CRC length.
- Polynomial selection balances hardware efficiency and burst protection typical to the medium.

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

### 6.3 Ethernet, Link Aggregation, and MACsec (Highlights)
- Ethernet FCS uses CRC‑32 on each frame; corrupted frames are dropped at L2.
- Link Aggregation (IEEE 802.1AX/LACP) bonds multiple physical links into one logical link for redundancy and throughput; per‑flow hashing preserves order.
- MACsec (IEEE 802.1AE) provides L2 confidentiality/integrity on wired Ethernet using AES‑GCM; complements but does not replace higher‑layer security.

## 7. Error Handling Strategies
- **Timeouts:** Detect lost frames; choose based on RTT estimates.
- **ACK/NACK:** Positive acknowledgment (ACK) or explicit negative acknowledgment (NAK/NACK).
- **Retransmission policies:** Exponential backoff on contention networks; per‑frame timers.
- **Flow control:** Prevent receiver buffer overflow (window‑based, credit‑based).

## 8. Performance Examples
- Given link rate $R = 10\,\text{Mbps}$, frame size $S = 1500\,\text{bytes}$, and RTT $= 20\,\text{ms}$:
	- $\text{BDP} = R \cdot RTT = 10^7 \cdot 0.02 = 2 \times 10^5\,\text{bits} \approx 25\,\text{kB}$.
	- Frames in flight to fill pipe $\approx \frac{25\,\text{kB}}{1.5\,\text{kB}} \approx 17$; choose $W \approx 16\text{–}32$.

### 8.1 Stop‑and‑Wait Utilization
- Utilization (ignoring processing): $U \approx \frac{T_{tx}}{T_{tx} + 2 T_{prop}}$.
- With $T_{tx} = 1.2\,\text{ms}$ and $T_{prop} = 10\,\text{ms}$, $U \approx \frac{1.2}{1.2+20} \approx 5.6\%$ (very poor on long‑delay links).

### 8.2 Go‑Back‑N Throughput Approximation
- Let window size $W$, loss probability $p$, and transmission time per frame $T_{tx}$.
- Effective throughput roughly decreases with burst losses, since timeouts trigger retransmission of $\mathcal{O}(W)$ frames; selective repeat mitigates this.

### 8.3 Timer Sizing and RTT Estimation
- Choose retransmission timeout $RTO$ slightly above RTT estimate to avoid premature retransmissions; if RTT varies, use smoothed estimates (e.g., EWMA) and variance.
- Per‑link L2 protocols may adopt conservative $RTO$ to account for contention backoff (e.g., on wireless).

### 8.4 Wireless Link Peculiarities
- 802.11 uses per‑frame ACKs, exponential backoff, and optional RTS/CTS to avoid hidden terminals; burst ACKs and aggregation (A‑MPDU) improve efficiency.
- Residual loss after link‑layer retries still surfaces to transport; SR performs better than GBN in such environments.

## 9. Quick Revision
- Framing: byte vs bit stuffing; why flags need stuffing.
- Error detection: parity vs checksum vs CRC; FEC with Hamming.
- ARQ: Stop‑and‑Wait vs GBN vs SR; trade‑offs and window sizing.
- HDLC/PPP basics and their use cases.

