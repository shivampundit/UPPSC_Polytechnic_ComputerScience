# Chapter 2: OSI Model and Services

## OSI Reference Model

The Open Systems Interconnection model (ISO, 1984) defines seven layers for network communication.

### Seven Layers

```
Layer 7  ┌────────────────┐  Application    (HTTP, FTP, SMTP, DNS)
Layer 6  ├────────────────┤  Presentation   (Encryption, compression, format)
Layer 5  ├────────────────┤  Session        (Dialog control, synchronization)
Layer 4  ├────────────────┤  Transport      (TCP, UDP — end-to-end)
Layer 3  ├────────────────┤  Network        (IP — routing, addressing)
Layer 2  ├────────────────┤  Data Link      (Ethernet, PPP — framing)
Layer 1  └────────────────┘  Physical       (Cables, signals, bit transmission)
```

### Layer Summary

| Layer | PDU | Function | Protocols/Examples |
|---|---|---|---|
| **7. Application** | Data | User interface to network services | HTTP, FTP, SMTP, DNS, SNMP, Telnet |
| **6. Presentation** | Data | Data translation, encryption, compression | SSL/TLS, JPEG, MPEG, ASCII/EBCDIC |
| **5. Session** | Data | Establishes, manages, terminates sessions | NetBIOS, RPC, PPTP |
| **4. Transport** | Segment | End-to-end delivery, flow/error control | TCP, UDP, SCTP |
| **3. Network** | Packet | Logical addressing, routing | IP, ICMP, OSPF, BGP, ARP |
| **2. Data Link** | Frame | Physical addressing, framing, error detection | Ethernet, Wi-Fi (802.11), PPP, HDLC |
| **1. Physical** | Bits | Bit transmission over physical medium | RS-232, RJ-45, fiber optics, DSL |

---

## Service Types

### Connection-Oriented vs. Connectionless

| Aspect | Connection-Oriented | Connectionless |
|---|---|---|
| **Setup** | Establish connection before data transfer | No setup; each unit independent |
| **Analogy** | Telephone call | Postal mail |
| **Reliability** | Guaranteed delivery, ordering | Best-effort, may lose/reorder |
| **Protocol** | TCP | UDP |
| **Overhead** | Higher (state maintenance) | Lower |

### Service Primitives

| Primitive | Meaning |
|---|---|
| **CONNECT.request** | Request a connection |
| **CONNECT.indication** | Signal an incoming connection |
| **CONNECT.response** | Accept/reject a connection |
| **CONNECT.confirm** | Confirm connection established |
| **DATA.request** | Send data |
| **DATA.indication** | Data arrived |
| **DISCONNECT.request** | Request disconnection |
| **DISCONNECT.indication** | Peer has disconnected |

---

## OSI vs. TCP/IP Model

| Aspect | OSI Model | TCP/IP Model |
|---|---|---|
| Layers | 7 | 4 (or 5) |
| Developed by | ISO | DARPA / IETF |
| Approach | Model first, then protocols | Protocols first, then model |
| Session/Presentation | Separate layers | Merged into Application |
| Network layer | Connection-oriented + connectionless | Connectionless (IP) only |
| Transport | Connection-oriented + connectionless | Both (TCP + UDP) |
| Usage | Reference/teaching model | Practical Internet standard |

### Layer Mapping

```
OSI Model              TCP/IP Model
┌────────────────┐     ┌────────────────┐
│ Application    │     │                │
├────────────────┤     │  Application   │
│ Presentation   │     │                │
├────────────────┤     └────────────────┘
│ Session        │     
├────────────────┤     ┌────────────────┐
│ Transport      │     │   Transport    │  (TCP, UDP)
├────────────────┤     └────────────────┘
│ Network        │     ┌────────────────┐
├────────────────┤     │   Internet     │  (IP)
│ Data Link      │     └────────────────┘
├────────────────┤     ┌────────────────┐
│ Physical       │     │ Network Access │  (Ethernet, Wi-Fi)
└────────────────┘     └────────────────┘
```

---

## Communication Between Layers

### Peer-to-Peer Communication

Entities at the same layer on different machines communicate using their layer's protocol. Actual data flows down the stack, across the physical medium, and up the other stack.

```
Host A                          Host B
┌──────────┐                    ┌──────────┐
│Application│◄── Protocol 7 ──→│Application│
├──────────┤                    ├──────────┤
│Transport  │◄── Protocol 4 ──→│Transport  │
├──────────┤                    ├──────────┤
│Network    │◄── Protocol 3 ──→│Network    │
├──────────┤                    ├──────────┤
│Data Link  │◄── Protocol 2 ──→│Data Link  │
├──────────┤                    ├──────────┤
│Physical   │◄── Physical ────→│Physical   │
└──────────┘    medium          └──────────┘
```

### Protocol and Interface Distinction

| Concept | Between |
|---|---|
| **Protocol** | Same layer on different machines (horizontal) |
| **Interface** | Adjacent layers on the same machine (vertical) |
| **Service** | What a layer provides to the layer above |
