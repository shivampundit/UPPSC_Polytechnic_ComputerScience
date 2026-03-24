# Chapter 5: Data Link Layer Protocols and Error Handling

## Data Link Layer Functions

| Function | Description |
|---|---|
| **Framing** | Divide bit stream into frames |
| **Error control** | Detect and correct transmission errors |
| **Flow control** | Prevent fast sender from overwhelming slow receiver |
| **Access control** | Determine which device controls the link (for shared media) |
| **Addressing** | Physical (MAC) addressing |

---

## Framing Methods

| Method | Description | Issue |
|---|---|---|
| **Character count** | Header field specifies frame length | If count is corrupted, all subsequent frames misread |
| **Flag bytes with byte stuffing** | Start/end flags (e.g., 0x7E); escape flag bytes in data | Overhead from stuffing |
| **Flag bits with bit stuffing** | Flag = `01111110`; stuff a 0 after five consecutive 1s in data | Standard in HDLC |
| **Physical layer coding violations** | Use invalid signal patterns as delimiters | Only for specific encodings |

### Bit Stuffing Example

```
Data:      011111101111110
After:     0111110101111010   (0 inserted after every five 1s)
Receiver removes the 0 after five 1s to recover original data.
```

---

## Error Detection and Correction

### Error Types

| Type | Description |
|---|---|
| **Single-bit error** | One bit flipped |
| **Burst error** | Multiple consecutive bits corrupted |

### Error Detection Codes

| Code | Method | Detection Capability |
|---|---|---|
| **Parity (VRC)** | Add 1 bit: even or odd parity | Detects odd number of bit errors |
| **2D Parity (LRC)** | Row + column parity | Detects and corrects single-bit errors |
| **Checksum** | Sum of data words (1's complement) | Detects many errors; used in TCP/IP |
| **CRC** | Polynomial division; remainder = check bits | Detects all single, double, odd errors; all bursts ≤ degree |

### CRC (Cyclic Redundancy Check)

**Generator polynomial examples:**

| Standard | Polynomial | Degree |
|---|---|---|
| CRC-8 | $x^8 + x^2 + x + 1$ | 8 |
| CRC-16 | $x^{16} + x^{15} + x^2 + 1$ | 16 |
| CRC-32 (Ethernet) | $x^{32} + x^{26} + ... + 1$ | 32 |

**CRC Calculation Example:**

```
Data:       1101011011
Generator:  10011 (degree 4 → append 4 zeros)
Dividend:   11010110110000

Perform XOR division:
  11010110110000 ÷ 10011
  
  Result remainder = 1110

Transmitted: 11010110111110

Receiver divides by 10011 → remainder = 0 means no error.
```

### Error Correction — Hamming Code

For single-bit error correction: need $2^r \geq m + r + 1$ where $m$ = data bits, $r$ = check bits.

| Data bits (m) | Check bits (r) | Total (m + r) | Code |
|---|---|---|---|
| 4 | 3 | 7 | Hamming(7,4) |
| 8 | 4 | 12 | Hamming(12,8) |
| 11 | 4 | 15 | Hamming(15,11) |

Check bits are placed at positions $1, 2, 4, 8, ...$ (powers of 2).

**Hamming distance:** Minimum number of bit positions in which two codewords differ.

- To detect $d$ errors: need distance ≥ $d + 1$
- To correct $d$ errors: need distance ≥ $2d + 1$

---

## Elementary Data Link Protocols

### Unrestricted Simplex Protocol

- Assumption: error-free channel, receiver always ready
- Sender transmits frames continuously without waiting
- No flow control, no error control — **theoretical only**

### Stop-and-Wait Protocol

```
Sender               Receiver
  |── Frame 0 ──────→|
  |                   |── ACK ──→
  |← ACK ────────────|
  |── Frame 1 ──────→|
  |← ACK ────────────|
```

**Efficiency:** $\eta = \frac{T_{frame}}{T_{frame} + 2T_{prop} + T_{ack}}$

For long-distance or high-bandwidth links, efficiency is very low.

### Stop-and-Wait ARQ (Automatic Repeat reQuest)

Adds error control to stop-and-wait:
- Frames and ACKs numbered (0 and 1 alternating)
- Timer for retransmission
- Duplicate detection via sequence numbers

---

## Sliding Window Protocols

Allow multiple frames in transit → higher utilization.

### Window Concept

```
Sender window (size W):
  ┌───┬───┬───┬───┬───┬───┬───┬───┐
  │ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │
  └───┴───┴───┴───┴───┴───┴───┴───┘
       ↑               ↑
      base           base+W-1
  Can send frames in this window without waiting for ACK.
```

### Go-Back-N (GBN)

- Sender window: up to $N$ frames
- Receiver window: 1 (only accepts in-order frames)
- On error: receiver discards all subsequent frames; sender retransmits from error point

| Parameter | Value |
|---|---|
| Sender window | $\leq 2^n - 1$ (n = bits for sequence number) |
| Receiver window | 1 |
| Retransmission | All frames from lost one onward |
| ACK type | Cumulative |

### Selective Repeat (SR)

- Sender window: up to $N$ frames
- Receiver window: up to $N$ frames (buffers out-of-order frames)
- On error: only the erroneous frame is retransmitted

| Parameter | Value |
|---|---|
| Sender window | $\leq 2^{n-1}$ |
| Receiver window | $\leq 2^{n-1}$ |
| Retransmission | Only erroneous frame |
| ACK type | Individual |

### Protocol Comparison

| Feature | Stop-and-Wait | Go-Back-N | Selective Repeat |
|---|---|---|---|
| Sender window | 1 | $2^n - 1$ | $2^{n-1}$ |
| Receiver window | 1 | 1 | $2^{n-1}$ |
| Retransmission | Single frame | All from error | Only errored frame |
| Efficiency | Low | Medium | High |
| Receiver complexity | Simple | Simple | Complex (buffering) |
| Bandwidth waste | High (idle time) | Medium (unnecessary retx) | Low |

### Efficiency Formula (Sliding Window)

$$\eta = \frac{W}{1 + 2a} \quad \text{if } W \leq 1 + 2a$$

$$\eta = 1 \quad \text{if } W > 1 + 2a$$

where $a = \frac{T_{prop}}{T_{frame}}$ (propagation-to-transmission ratio).

---

## Data Link Protocols

### HDLC (High-Level Data Link Control)

| Frame Type | Purpose |
|---|---|
| **I-frame** (Information) | Carries data + sequence numbers |
| **S-frame** (Supervisory) | Flow/error control (RR, RNR, REJ, SREJ) |
| **U-frame** (Unnumbered) | Connection management (SABM, DISC, UA) |

### PPP (Point-to-Point Protocol)

Used for direct links (dial-up, DSL). PPP frame:

```
┌──────┬─────────┬──────────┬──────────┬─────────┬───────┬──────┐
│ Flag │ Address │ Control  │ Protocol │ Payload │  FCS  │ Flag │
│ 7E   │   FF    │   03     │ (2 bytes)│(≤1500 B)│(2/4 B)│  7E  │
└──────┴─────────┴──────────┴──────────┴─────────┴───────┴──────┘
```

PPP includes LCP (Link Control Protocol) for link setup and NCP (Network Control Protocol) for configuring network layer (e.g., IPCP for IP).
