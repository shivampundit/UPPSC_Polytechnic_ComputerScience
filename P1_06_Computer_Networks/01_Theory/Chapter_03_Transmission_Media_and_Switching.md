# Chapter 3: Transmission Media and Switching

## Transmission Media

### Guided (Wired) Media

| Medium | Bandwidth | Distance | Cost | Use |
|---|---|---|---|---|
| **Twisted Pair (UTP)** | Up to 10 Gbps (Cat 6a) | ~100 m | Low | LANs, telephone lines |
| **Twisted Pair (STP)** | Up to 10 Gbps | ~100 m | Medium | Noisy environments |
| **Coaxial Cable** | Up to 10 Gbps | ~500 m (thick), ~185 m (thin) | Medium | Cable TV, older LANs |
| **Fiber Optic** | >100 Tbps (theoretical) | Up to 100+ km | High | Backbone, WAN, data centers |

### Twisted Pair Categories

| Category | Max Speed | Bandwidth | Application |
|---|---|---|---|
| Cat 3 | 10 Mbps | 16 MHz | 10BASE-T Ethernet |
| Cat 5 | 100 Mbps | 100 MHz | Fast Ethernet |
| Cat 5e | 1 Gbps | 100 MHz | Gigabit Ethernet |
| Cat 6 | 10 Gbps (55 m) | 250 MHz | 10 Gigabit Ethernet |
| Cat 6a | 10 Gbps (100 m) | 500 MHz | Data centers |

### Fiber Optic Types

| Type | Core Diameter | Light Source | Distance | Use |
|---|---|---|---|---|
| **Single-mode** | 8–10 μm | Laser | Up to 100 km | Long-haul, WAN |
| **Multi-mode** | 50–62.5 μm | LED | Up to 2 km | LAN, short distances |

```
Fiber Optic Cable Cross-Section:
  ┌─────────────────────────────────┐
  │  Jacket (protective sheath)     │
  │  ┌─────────────────────────┐    │
  │  │  Cladding (lower n)     │    │
  │  │  ┌─────────────────┐    │    │
  │  │  │   Core (higher n)│    │    │
  │  │  │   Light travels  │    │    │
  │  │  │   via TIR         │    │    │
  │  │  └─────────────────┘    │    │
  │  └─────────────────────────┘    │
  └─────────────────────────────────┘
  n = refractive index, TIR = Total Internal Reflection
```

### Unguided (Wireless) Media

| Type | Frequency | Range | Use |
|---|---|---|---|
| **Radio waves** | 3 kHz – 1 GHz | Long range | AM/FM radio, cellular |
| **Microwaves** | 1 GHz – 300 GHz | Line of sight | Satellite, point-to-point links |
| **Infrared** | 300 GHz – 400 THz | Short, same room | Remote controls, IrDA |

---

## Switching Methods

### Circuit Switching

Dedicated physical path established for entire duration of communication.

```
Phase 1: Connection setup → dedicated path established
Phase 2: Data transfer → full bandwidth reserved
Phase 3: Connection teardown → resources released

Example: Traditional telephone network (PSTN)
```

| Pros | Cons |
|---|---|
| Guaranteed bandwidth | Wasteful if traffic is bursty |
| No congestion during transfer | Setup delay |
| Constant delay | Entire path blocked for duration |

### Packet Switching

Data divided into packets; each packet routed independently.

**Datagram (Connectionless):**
- Each packet carries full destination address
- Packets may follow different routes, arrive out of order
- Example: IP

**Virtual Circuit (Connection-Oriented):**
- Path established first; packets follow same route
- Each packet carries a short virtual circuit identifier (VCI)
- Example: ATM, MPLS, X.25

### Message Switching

Entire message stored at each intermediate node (store-and-forward), then forwarded. No dedicated path. Higher latency than packet switching.

### Switching Comparison

| Feature | Circuit | Packet (Datagram) | Packet (VC) | Message |
|---|---|---|---|---|
| Setup | Required | None | Required | None |
| Dedicated path | Yes | No | Logical path | No |
| Bandwidth | Reserved | Shared | Shared | Shared |
| Congestion | At setup | In network | In network | At nodes |
| Overhead | Per-call setup | Per-packet header | Per-packet VC header | Per-message header |
| Delay | Fixed (propagation) | Variable (queuing) | Low variable | High (store-and-forward) |
| Example | PSTN | IP Internet | ATM, MPLS | Early telegraph |

---

## ISDN (Integrated Services Digital Network)

End-to-end digital connectivity for voice, data, and video over the telephone network.

### ISDN Interfaces

| Interface | Channels | Total Rate | Use |
|---|---|---|---|
| **BRI** (Basic Rate) | 2B + 1D (2×64 + 16 kbps) | 144 kbps | Home/small office |
| **PRI** (Primary Rate) | 30B + 1D (E1) or 23B + 1D (T1) | 2.048 Mbps or 1.544 Mbps | Enterprise |

- **B channel**: 64 kbps — carries user data (voice or data)
- **D channel**: 16 or 64 kbps — carries signaling and control

### Broadband ISDN (B-ISDN)

Extended ISDN concept using ATM as transport; supports high-speed services up to 155/622 Mbps. Superseded by modern broadband technologies (DSL, fiber).

---

## Terminal Handling

| Concept | Description |
|---|---|
| **Terminal** | End-user device for network access (originally dumb terminals) |
| **Terminal emulation** | Software that emulates terminal behavior (Telnet, SSH) |
| **PAD (Packet Assembler/Disassembler)** | Converts between character-mode terminal data and packet format (X.25 PADs) |
| **Multiplexing at terminal handler** | Combines multiple terminal sessions over a single link |
