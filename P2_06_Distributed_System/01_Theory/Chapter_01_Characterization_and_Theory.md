# Chapter 01: Characterization of Distributed Systems and Theoretical Foundations

## 1. What is a Distributed System?

A **distributed system** is a collection of independent computers that appears to its users as a single coherent system. The machines communicate via message passing over a network — there is **no shared memory** and **no global clock**.

> "A distributed system is one in which the failure of a computer you didn't even know existed can render your own computer unusable." — Leslie Lamport

---

## 2. Key Characteristics

| Characteristic | Description |
|:---------------|:-----------|
| **No shared memory** | Processes communicate only by sending/receiving messages |
| **No global clock** | Each node has its own clock; clocks drift and cannot be perfectly synchronized |
| **Concurrency** | Multiple processes execute simultaneously on different nodes |
| **Independent failures** | Nodes can fail independently; partial failures are the norm |
| **Heterogeneity** | Different hardware, OS, programming languages, networks |
| **Scalability** | System can grow (or shrink) by adding/removing nodes |
| **Latency** | Communication takes non-negligible time; network is unreliable |

---

## 3. Transparency Goals

Distributed systems aim to hide complexity through various forms of **transparency**:

| Transparency | What it hides | Example |
|:-------------|:-------------|:--------|
| **Access** | Differences in data representation and access methods | Same API for local/remote files |
| **Location** | Physical location of resources | URL doesn't reveal server location |
| **Migration** | Movement of resources between nodes | VM live migration |
| **Replication** | Multiple copies of data/services | Read from any replica transparently |
| **Concurrency** | Shared access by multiple users | Database handles concurrent transactions |
| **Failure** | Failure and recovery of components | Auto-failover in cloud services |
| **Scalability** | System growth/shrinkage | Auto-scaling cloud instances |

---

## 4. System Architecture Models

### 4.1 Client-Server

```
┌────────┐     request     ┌────────┐
│ Client │ ──────────────→ │ Server │
│        │ ←────────────── │        │
└────────┘     response    └────────┘
```

Centralized coordination; server is a bottleneck and single point of failure.

### 4.2 Peer-to-Peer (P2P)

```
  ┌──────┐ ←──→ ┌──────┐
  │Peer A│      │Peer B│
  └──┬───┘      └───┬──┘
     │     ╲   ╱    │
     │      ╲ ╱     │
     │    ┌──────┐  │
     └───→│Peer C│←─┘
          └──────┘
```

No central server; all nodes are equal. Examples: BitTorrent, blockchain networks.

### 4.3 Multi-tier Architecture

```
┌─────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────┐
│ Client   │───→│ Presentation │───→│  Business    │───→│ Database │
│ (Browser)│    │  Tier (Web)  │    │  Logic Tier  │    │   Tier   │
└─────────┘    └──────────────┘    └──────────────┘    └──────────┘
```

### 4.4 Architecture Comparison

| Model | Scalability | Fault Tolerance | Complexity | Use Case |
|:------|:----------:|:---------------:|:----------:|:---------|
| Client-Server | Limited | Low (SPOF) | Low | Web apps, email |
| P2P | High | High | High | File sharing, blockchain |
| Multi-tier | Good | Medium | Medium | Enterprise applications |
| Microservices | High | High | High | Large-scale cloud services |

---

## 5. Communication Paradigms

| Paradigm | Description | Coupling | Examples |
|:---------|:-----------|:---------|:---------|
| **Message Passing** | Direct send/receive between processes | Tight (must know addresses) | Sockets, MPI |
| **RPC/RMI** | Call remote procedure as if local | Medium (interface known) | gRPC, Java RMI |
| **Publish-Subscribe** | Publishers emit events; subscribers listen by topic | Loose | Kafka, MQTT, RabbitMQ |
| **Shared Memory (DSM)** | Simulate shared memory across nodes | Tight | Distributed shared memory systems |

### RPC (Remote Procedure Call) Mechanism

```
Client Process                              Server Process
┌─────────────┐    1. Call      ┌────────────────┐    4. Call
│ Application │───→│ Client     │───→│ Server      │───→│ Server     │
│             │    │ Stub       │    │ Stub        │    │ Procedure  │
│             │←───│ (marshal)  │←───│ (unmarshal) │←───│            │
└─────────────┘    └────────────┘    └────────────────┘
              6. Return    ←── Network ──→     5. Return
```

---

## 6. Logical Clocks and Ordering

### 6.1 The Problem

Physical clocks drift. In a distributed system, you **cannot rely on timestamps** to determine event ordering across nodes. We need **logical clocks**.

### 6.2 Happens-Before Relation (→)

Defined by Lamport (1978):
1. If events a and b are in the same process and a occurs before b, then a → b
2. If a is the send of a message and b is the receipt of that message, then a → b
3. If a → b and b → c, then a → c (transitivity)
4. If neither a → b nor b → a, then a and b are **concurrent** (a ∥ b)

### 6.3 Lamport Timestamps

Each process maintains a counter LC:

| Rule | Action |
|:-----|:-------|
| Internal event | LC = LC + 1 |
| Send message m | LC = LC + 1; attach LC to m |
| Receive message m with timestamp t | LC = max(LC, t) + 1 |

```
Process P1:    (1)──────(2)──────────(5)───
                         │send          ↑recv
Process P2:    (1)──────(3)────(4)──(6)───
                    recv↑       │send
Process P3:    (1)──────────────(5)────────
                                recv↑

Events with same LC may be concurrent (LC doesn't capture full causality).
```

**Limitation:** If LC(a) < LC(b), we cannot conclude a → b (only the converse holds).

### 6.4 Vector Clocks

Each process maintains a **vector** of N counters (one per process). Vector clocks capture **exact causality**.

| Rule | Action |
|:-----|:-------|
| Internal event at Pi | VC[i] = VC[i] + 1 |
| Pi sends message m | VC[i]++; attach VC to m |
| Pi receives message m with timestamp t | VC[j] = max(VC[j], t[j]) for all j; then VC[i]++ |

**Comparison:** VC(a) < VC(b) ⟺ a → b. If neither ≤ in either direction, events are concurrent.

```
P1: [1,0,0] ─── [2,0,0] ────────── [3,2,0]
              send│                    ↑recv
P2: [0,1,0] ─── [2,2,0] ── [2,3,0]─┘
                               │send
P3: [0,0,1] ──────────── [2,3,2]
                          recv↑
```

---

## 7. Impossibility Results and Trade-offs

### 7.1 FLP Impossibility Theorem (1985)

**Statement:** In a purely asynchronous distributed system, it is impossible to achieve consensus if even one process may crash.

**Implication:** Real systems use **timeouts** (breaking pure asynchrony) or **randomization** to circumvent FLP.

### 7.2 CAP Theorem (Brewer, 2000)

A distributed system can provide at most **two of three** guarantees simultaneously:

```
          Consistency (C)
              ╱╲
             ╱  ╲
            ╱    ╲
           ╱ CP   ╲
          ╱  systems╲
         ╱          ╲
Partition             Availability (A)
Tolerance ───────────
   (P)      AP systems

CP: HBase, MongoDB (strong consistency mode), Spanner
AP: Cassandra, DynamoDB (eventual consistency), CouchDB
CA: Single-node databases (irrelevant in distributed context)
```

### 7.3 PACELC Theorem (Extension of CAP)

If there is a **Partition (P)**, choose **Availability (A)** or **Consistency (C)**;
**Else (E)**, choose **Latency (L)** or **Consistency (C)**.

| System | P: A or C | E: L or C |
|:-------|:---------:|:---------:|
| DynamoDB | A | L |
| Cassandra | A | L |
| MongoDB | C | C |
| Spanner | C | C |
| PNUTS | A | L |

### 7.4 Consistency Models Spectrum

```
Strongest ←─────────────────────────────────────→ Weakest

Linearizability → Sequential → Causal → Eventual
   (real-time      (process     (respects    (converges
    ordering)       ordering)    causality)   eventually)
```

| Model | Guarantee | Performance |
|:------|:---------|:------------|
| **Linearizability** | Operations appear instantaneous; real-time order | Slowest (coordination required) |
| **Sequential Consistency** | All processes see same order; respects per-process order | Moderate |
| **Causal Consistency** | Causally related operations seen in order; concurrent operations may differ | Good |
| **Eventual Consistency** | All replicas converge given no new updates | Fastest |
