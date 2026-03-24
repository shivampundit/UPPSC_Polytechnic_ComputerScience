# Chapter 03: Agreement Protocols

## 1. The Consensus Problem

**Consensus** is the fundamental problem in distributed computing: getting a group of processes to agree on a single value, even when some processes may fail.

**Formal Properties:**
| Property | Definition |
|:---------|:----------|
| **Agreement** | All correct processes decide the same value |
| **Validity** | The decided value was proposed by some process |
| **Termination** | Every correct process eventually decides |
| **Integrity** | Each process decides at most once |

---

## 2. Two-Phase Commit (2PC)

The simplest atomic commit protocol — ensures all participants either **commit** or **abort** a distributed transaction.

### 2.1 Protocol Steps

```
         Coordinator                    Participants (P1, P2, P3)
              │                              │    │    │
   Phase 1:   │──── VOTE-REQUEST ──────────→ │    │    │
  (Voting)    │                              │    │    │
              │←─── VOTE-COMMIT ─────────────│    │    │
              │←─── VOTE-COMMIT ──────────────────│    │
              │←─── VOTE-ABORT ────────────────────────│
              │                              │    │    │
   Phase 2:   │──── GLOBAL-ABORT ──────────→ │    │    │
  (Decision)  │     (because P3 voted abort) │    │    │
              │←─── ACK ────────────────────│    │    │
              │←─── ACK ─────────────────────────│    │
              │←─── ACK ──────────────────────────────│
```

### 2.2 Decision Rules

| All votes | Decision |
|:---------|:---------|
| All COMMIT | GLOBAL-COMMIT |
| Any ABORT | GLOBAL-ABORT |

### 2.3 Failure Scenarios

| Failure | Phase | Consequence |
|:--------|:------|:-----------|
| Participant crash before vote | Phase 1 | Coordinator times out → ABORT |
| Coordinator crash after collecting votes | Phase 2 | **Blocking!** Participants uncertain, must wait |
| Network partition | Any | Participants may be stuck in uncertain state |

**Critical Limitation:** 2PC is a **blocking protocol** — if the coordinator crashes after sending VOTE-REQUEST but before sending the GLOBAL decision, participants who voted COMMIT are **blocked** indefinitely.

---

## 3. Three-Phase Commit (3PC)

Adds a **pre-commit phase** to avoid the blocking problem of 2PC.

```
Phase 1 (Voting):     Coordinator sends VOTE-REQUEST; participants reply
Phase 2 (Pre-Commit): Coordinator sends PRE-COMMIT to all who voted COMMIT
Phase 3 (Commit):     Coordinator sends GLOBAL-COMMIT after receiving all ACKs
```

| Property | 2PC | 3PC |
|:---------|:---:|:---:|
| Blocking | **Yes** (coordinator failure) | **No** (in synchronous model) |
| Messages | 3N | 4N |
| Rounds | 2 | 3 |
| Handles async failures | No | Only synchronous model |

> **Note:** 3PC avoids blocking only under the **synchronous model** (bounded message delays). In asynchronous systems, 3PC can still block.

---

## 4. Paxos Consensus Protocol

Designed by Leslie Lamport (1998). Achieves consensus in **asynchronous systems** with crash failures (but not Byzantine).

### 4.1 Roles

| Role | Function |
|:-----|:---------|
| **Proposer** | Proposes values; drives the protocol |
| **Acceptor** | Votes on proposals; stores accepted values |
| **Learner** | Learns the decided value |

A single node can play multiple roles.

### 4.2 Protocol Phases

**Phase 1: Prepare**

```
Proposer                          Acceptors
   │                              │    │    │
   │── PREPARE(n) ──────────────→ │    │    │  (n = unique proposal number)
   │                              │    │    │
   │←─ PROMISE(n, accepted?) ────│    │    │  Accept promises not to accept
   │←─ PROMISE(n, accepted?) ─────────│    │  proposals with number < n
   │←─ PROMISE(n, accepted?) ──────────────│
```

**Phase 2: Accept**

```
Proposer                          Acceptors
   │                              │    │    │
   │── ACCEPT(n, value) ────────→ │    │    │  (if no higher-numbered promise)
   │                              │    │    │
   │←─ ACCEPTED(n, value) ──────│    │    │  Majority accepted → decided!
   │←─ ACCEPTED(n, value) ───────────│    │
   │←─ NACK ─────────────────────────────│  (already promised higher n)
```

### 4.3 Key Insights

- Requires **majority quorum** (⌊N/2⌋ + 1) for both phases
- If a proposer's Prepare is rejected, it retries with a **higher proposal number**
- **Safety** is always guaranteed; **liveness** requires a single distinguished proposer (leader)
- Multiple proposers can cause **dueling** (livelock) — solved by leader election

---

## 5. Raft Consensus Protocol

Designed to be **understandable** (2014, Ongaro & Ousterhout). Equivalent to Multi-Paxos in power but simpler to implement.

### 5.1 Node States

```
                   timeout,
                  start election
  ┌─────────┐  ──────────────→  ┌───────────┐  wins election  ┌────────┐
  │ Follower │                   │ Candidate │ ──────────────→ │ Leader │
  └─────────┘  ←────────────── └───────────┘                  └────────┘
                discovers leader      │           ↑               │
                or higher term     loses       step down      discovers
                                  election     (higher term)  higher term
                                     │           │               │
                                     └───────────┘ ←─────────────┘
                                      back to Follower
```

### 5.2 Mechanisms

| Mechanism | Description |
|:----------|:-----------|
| **Leader Election** | Followers become candidates after timeout; request votes; majority wins |
| **Log Replication** | Leader receives client requests; appends to log; replicates to followers |
| **Safety** | Committed entries are durable; leader completeness ensures no committed entry is lost |
| **Terms** | Monotonically increasing term numbers; each term has at most one leader |

### 5.3 Log Replication

```
Leader log:     [T1:x←1] [T1:y←2] [T2:x←3] [T3:z←5]
                                    ↑ committed (majority replicated)
Follower 1:     [T1:x←1] [T1:y←2] [T2:x←3]  ✓
Follower 2:     [T1:x←1] [T1:y←2]            (catching up)
```

---

## 6. Byzantine Fault Tolerance (BFT)

Handles **arbitrary (malicious) failures** — a Byzantine process can send conflicting messages, lie, or collude.

### 6.1 Byzantine Generals Problem

N generals must agree on attack/retreat. f generals are traitors sending conflicting orders.

**Result:** Consensus is possible if and only if **N ≥ 3f + 1** (more than 2/3 of nodes are honest).

| Total Nodes (N) | Max Faulty (f) | Honest Required |
|:---------------:|:--------------:|:---------------:|
| 4 | 1 | 3 |
| 7 | 2 | 5 |
| 10 | 3 | 7 |
| 3f+1 | f | 2f+1 |

### 6.2 PBFT (Practical Byzantine Fault Tolerance)

| Phase | Description |
|:------|:-----------|
| **Pre-prepare** | Primary assigns sequence number to client request |
| **Prepare** | Replicas broadcast PREPARE messages; wait for 2f matching |
| **Commit** | Replicas broadcast COMMIT; wait for 2f+1 matching → execute |

**Message complexity:** O(N²) per request (expensive).

### 6.3 Consensus Protocols Comparison

| Protocol | Fault Model | Tolerance | Messages | Rounds | Use Case |
|:---------|:-----------|:---------:|:--------:|:------:|:---------|
| 2PC | Crash | Coordinator only | 3N | 2 | Database transactions |
| 3PC | Crash (sync) | Coordinator | 4N | 3 | Rarely used in practice |
| Paxos | Crash | f < N/2 | ~4N | 2-3 | Chubby, ZooKeeper |
| Raft | Crash | f < N/2 | ~4N | 2-3 | etcd, Consul, TiKV |
| PBFT | Byzantine | f < N/3 | O(N²) | 3 | Permissioned blockchains |
