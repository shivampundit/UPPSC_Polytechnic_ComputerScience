# Chapter 4: Medium Access Sub-Layer and LAN Protocols

## Channel Allocation Problem

When multiple stations share a broadcast channel, collisions occur if two transmit simultaneously. The MAC sub-layer manages access to the shared medium.

### Static vs. Dynamic Allocation

| Approach | Method | Problem |
|---|---|---|
| **Static (FDM/TDM)** | Divide channel into fixed slots | Wasted capacity when a station has nothing to send |
| **Dynamic** | Stations contend for channel | Need protocol to manage collisions |

---

## Random Access Protocols

### Pure ALOHA

- Station transmits whenever it has data
- If collision (no ACK), wait random time and retransmit

**Throughput:** $S = G \cdot e^{-2G}$

Maximum throughput: **18.4%** at $G = 0.5$

**Vulnerable period:** $2T$ (frame time) — any transmission within this window causes collision.

### Slotted ALOHA

- Time divided into slots equal to one frame time
- Station can only transmit at the start of a slot

**Throughput:** $S = G \cdot e^{-G}$

Maximum throughput: **36.8%** at $G = 1$

**Vulnerable period:** $T$ (halved compared to pure ALOHA).

### ALOHA Comparison

| Feature | Pure ALOHA | Slotted ALOHA |
|---|---|---|
| Synchronization | None | Slot boundaries required |
| Vulnerable period | $2T$ | $T$ |
| Max throughput | 18.4% | 36.8% |
| Max at G = | 0.5 | 1.0 |

### CSMA (Carrier Sense Multiple Access)

Listen before transmitting.

| Variant | Rule | Efficiency |
|---|---|---|
| **1-persistent** | If idle, transmit immediately; if busy, wait and transmit when idle | High collision rate |
| **Non-persistent** | If idle, transmit; if busy, wait random time then sense again | Lower collision rate, higher delay |
| **p-persistent** | If idle, transmit with probability $p$; defer with probability $1-p$ | Compromise |

### CSMA/CD (Collision Detection)

Used in **Ethernet (IEEE 802.3)**. Listen while transmitting; detect collision and abort.

```
1. Sense channel
2. If idle → transmit
3. If collision detected → send JAM signal → abort
4. Wait random time (binary exponential backoff) → retry

Binary Exponential Backoff:
  After i-th collision, wait random k × slot_time
  where k ∈ {0, 1, ..., 2^min(i,10) - 1}
```

**Minimum frame size:** Must be large enough for sender to detect collision before finishing transmission.

$T_{frame} \geq 2 \times T_{propagation}$

For Ethernet: minimum frame = **64 bytes** (at 10 Mbps over max 2500 m).

### CSMA/CA (Collision Avoidance)

Used in **Wi-Fi (IEEE 802.11)**. Cannot detect collisions in wireless, so tries to avoid them.

```
1. Sense channel; if idle, wait DIFS period
2. If still idle → transmit
3. If busy → wait until idle + DIFS + random backoff
4. Receiver sends ACK after SIFS
5. Optional: RTS/CTS handshake to reserve channel
```

---

## IEEE 802 Standards

| Standard | Name | Medium | Speed | Description |
|---|---|---|---|---|
| **802.3** | Ethernet | Copper/Fiber | 10 Mbps – 400 Gbps | CSMA/CD (wired LAN) |
| **802.5** | Token Ring | Copper | 4/16 Mbps | Token passing on ring |
| **802.11** | Wi-Fi | Radio | Up to 9.6 Gbps (Wi-Fi 6) | Wireless LAN (CSMA/CA) |
| **802.15** | WPAN | Radio | 1–3 Mbps | Bluetooth, ZigBee |
| **802.16** | WiMAX | Radio | Up to 1 Gbps | Metropolitan wireless |

### Ethernet Frame Format (802.3)

```
┌──────────┬──────┬──────┬──────┬────────────┬─────┐
│ Preamble │ Dest │ Src  │Type/ │   Payload  │ FCS │
│ (8 bytes)│ MAC  │ MAC  │Length│(46-1500 B) │(4 B)│
│          │(6 B) │(6 B) │(2 B) │            │     │
└──────────┴──────┴──────┴──────┴────────────┴─────┘
  Total (excluding preamble): 64 – 1518 bytes
```

---

## Token-Based Protocols

### Token Ring (IEEE 802.5)

A special **token** frame circulates on the ring. Only the station holding the token may transmit.

```
  [A] → [B] → [C] → [D] → [A]
        ←  Token circulates  →

1. Station captures token
2. Transmits data frame(s)
3. Waits for frame to return (confirms delivery)
4. Releases token
```

| Pros | Cons |
|---|---|
| Deterministic access time | Token management overhead |
| Fair (guaranteed access) | Complex recovery if token lost |
| Efficient at high load | Latency at low load (waiting for token) |

---

## FDDI (Fiber Distributed Data Interface)

| Feature | Value |
|---|---|
| Medium | Dual counter-rotating fiber rings |
| Speed | 100 Mbps |
| Topology | Ring (dual ring for fault tolerance) |
| Access | Timed token rotation |
| Frame size | Up to 4500 bytes |
| Distance | Up to 200 km (ring circumference) |
| Standard | ANSI X3T9.5 |

```
Primary Ring:    [A] →→→ [B] →→→ [C] →→→ [D] →→→ [A]
Secondary Ring:  [A] ←←← [B] ←←← [C] ←←← [D] ←←← [A]

If primary breaks between B and C:
  Traffic wraps to secondary ring at B and C
  → maintains connectivity
```
