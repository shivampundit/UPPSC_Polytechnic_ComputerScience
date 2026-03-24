# Chapter 8: Transport Layer and Connection Management

## Transport Layer Functions

| Function | Description |
|---|---|
| **Process-to-process delivery** | Using port numbers to identify applications |
| **Segmentation and reassembly** | Break messages into segments; reassemble at destination |
| **Connection management** | Establish and terminate connections (TCP) |
| **Flow control** | Prevent sender from overwhelming receiver |
| **Error control** | Detect and recover from errors |
| **Congestion control** | Prevent network overload (TCP) |

### Port Numbers

| Range | Name | Examples |
|---|---|---|
| 0–1023 | Well-known | HTTP (80), HTTPS (443), FTP (21), SSH (22), SMTP (25), DNS (53) |
| 1024–49151 | Registered | MySQL (3306), PostgreSQL (5432) |
| 49152–65535 | Dynamic/Private | Assigned by OS to client applications |

**Socket** = IP address + Port number (identifies a process uniquely on the Internet).

---

## UDP (User Datagram Protocol)

| Feature | Value |
|---|---|
| Connection | Connectionless |
| Reliability | Unreliable (best effort) |
| Ordering | No guarantee |
| Header size | 8 bytes |
| Overhead | Low |
| Use cases | DNS, DHCP, streaming, VoIP, gaming |

### UDP Header

```
┌─────────────────┬─────────────────┐
│ Source Port (16) │ Dest Port (16)  │
├─────────────────┼─────────────────┤
│ Length (16)      │ Checksum (16)   │
└─────────────────┴─────────────────┘
     8 bytes total
```

---

## TCP (Transmission Control Protocol)

| Feature | Value |
|---|---|
| Connection | Connection-oriented |
| Reliability | Reliable (ACKs, retransmissions) |
| Ordering | In-order delivery via sequence numbers |
| Flow control | Sliding window (receiver's advertised window) |
| Congestion control | Slow start, congestion avoidance, fast retransmit/recovery |
| Header size | 20–60 bytes |
| Full duplex | Yes |

### TCP Header

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
├─────────────────┼─────────────────┤
│  Source Port     │  Dest Port      │
├──────────────────────────────────────┤
│            Sequence Number           │
├──────────────────────────────────────┤
│        Acknowledgment Number         │
├────────┼───────┼──────┼──────────────┤
│Data Off│ Rsrvd │Flags │   Window     │
├────────┴───────┴──────┼──────────────┤
│     Checksum          │Urgent Pointer│
├───────────────────────┴──────────────┤
│           Options (variable)         │
└──────────────────────────────────────┘
```

**Flags:** SYN, ACK, FIN, RST, PSH, URG

---

## TCP Connection Management

### Three-Way Handshake (Connection Establishment)

```
  Client                          Server
    |                               |
    |──── SYN (seq=x) ────────────→|
    |                               |
    |←── SYN+ACK (seq=y, ack=x+1)─│
    |                               |
    |──── ACK (seq=x+1, ack=y+1)─→|
    |                               |
    |    CONNECTION ESTABLISHED      |
```

### Connection Termination (Four-Way)

```
  Client                          Server
    |                               |
    |──── FIN (seq=u) ────────────→|
    |                               |
    |←── ACK (ack=u+1) ───────────│  (Server can still send data)
    |                               |
    |←── FIN (seq=v) ─────────────│
    |                               |
    |──── ACK (ack=v+1) ─────────→|
    |                               |
    |       CONNECTION CLOSED        |
```

### TCP State Diagram

| State | Description |
|---|---|
| CLOSED | No connection |
| LISTEN | Server waiting for SYN |
| SYN-SENT | Client sent SYN, waiting |
| SYN-RECEIVED | Server received SYN, sent SYN+ACK |
| ESTABLISHED | Connection active, data transfer |
| FIN-WAIT-1 | Sent FIN, waiting for ACK |
| FIN-WAIT-2 | FIN ACK'd, waiting for peer's FIN |
| CLOSE-WAIT | Received FIN, waiting for app to close |
| LAST-ACK | Sent FIN after receiving FIN |
| TIME-WAIT | Wait 2×MSL before fully closing |

---

## TCP Flow Control — Window Management

### Sliding Window

```
Receiver advertises window size (rwnd) in ACK:
  "I can accept rwnd more bytes"

Sender's effective window = min(cwnd, rwnd)
  cwnd = congestion window (sender-side)
  rwnd = receive window (receiver-side)
```

**Example:**
```
Receiver rwnd = 4000 bytes, MSS = 1000 bytes

Sender sends: Seg1(1-1000), Seg2(1001-2000), Seg3(2001-3000), Seg4(3001-4000)
                          (4 segments fill window)
ACK received: ack=2001, rwnd=3000
  → Sender window slides: can now send Seg5(4001-5000), Seg6(5001-6000), Seg7(6001-7000)
```

### Silly Window Syndrome

Problem: Receiver advertises very small window → sender sends tiny segments → high overhead.

**Solutions:**
- **Nagle's algorithm** (sender): accumulate small data; send when MSS worth or ACK received
- **Clark's solution** (receiver): don't advertise small windows; wait until MSS or half-buffer available
- **Delayed ACK** (receiver): wait briefly before ACKing to allow piggybacking

---

## TCP vs. UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable | Unreliable |
| Ordering | In-order | No ordering |
| Flow control | Yes (window) | No |
| Congestion control | Yes | No |
| Header | 20–60 bytes | 8 bytes |
| Speed | Slower (overhead) | Faster |
| Applications | Web, email, file transfer | DNS, streaming, VoIP, gaming |
