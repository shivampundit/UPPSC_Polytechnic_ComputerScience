# Chapter 06: Transactions and Concurrency Control

## 1. Distributed Transactions

A **distributed transaction** spans multiple nodes, each managing part of the data. The challenge is ensuring **ACID properties** across all nodes despite failures and concurrency.

### ACID Properties

| Property | Description | Challenge in Distributed Systems |
|:---------|:-----------|:-------------------------------|
| **Atomicity** | Transaction is all-or-nothing | Requires atomic commit protocol (2PC/3PC) |
| **Consistency** | Transaction moves DB from one valid state to another | Constraint checking across nodes |
| **Isolation** | Concurrent transactions don't interfere | Distributed concurrency control needed |
| **Durability** | Committed changes survive failures | Requires durable logging on all nodes |

---

## 2. Concurrency Control Mechanisms

### 2.1 Two-Phase Locking (2PL)

The most widely used concurrency control protocol. Transactions acquire locks before accessing data and release all locks only after completing.

**Two Phases:**

```
      Growing Phase           Shrinking Phase
      (acquire locks)         (release locks)
          ╱──────╲            ╱──────╲
Locks    ╱        ╲──────────╱        ╲
Held:   ╱          ╲ Lock   ╱          ╲
       ╱            ╲Point ╱            ╲
──────╱──────────────╲───╱──────────────╲─────
Time →
```

**Lock Types:**

| Lock Mode | Shared (S) | Exclusive (X) |
|:----------|:----------:|:-------------:|
| **Shared (S)** | Compatible ✓ | Conflict ✗ |
| **Exclusive (X)** | Conflict ✗ | Conflict ✗ |

### 2.2 Strict 2PL

All locks held until **commit or abort** (not just completion). Prevents cascading aborts.

### 2.3 Distributed 2PL

Each node has a local lock manager. **Global serializability** is ensured if:
- Each node uses 2PL locally, AND
- An atomic commit protocol (2PC) coordinates the commit

```
Transaction T1 (read X at Node A, write Y at Node B):
  Node A: Lock S(X) → read X
  Node B: Lock X(Y) → write Y
  Coordinator: 2PC → all prepared? → COMMIT
  Node A: release S(X)
  Node B: release X(Y)
```

---

## 3. Timestamp Ordering (TO)

Each transaction receives a **unique timestamp** (typically from Lamport timestamp or node-specific counters). Operations are ordered by their transaction timestamps.

**Basic TO Rules:**

For a Read by transaction Ti on data item X:
- If TS(Ti) < Write-TS(X): Ti is trying to read a value already overwritten → **ABORT Ti**
- Otherwise: allow read; update Read-TS(X) = max(Read-TS(X), TS(Ti))

For a Write by transaction Ti on data item X:
- If TS(Ti) < Read-TS(X): a later transaction already read old value → **ABORT Ti**
- If TS(Ti) < Write-TS(X): a later transaction already wrote → **ignore** (Thomas's Write Rule)
- Otherwise: allow write; update Write-TS(X) = TS(Ti)

| Feature | 2PL | Timestamp Ordering |
|:--------|:---:|:-----------------:|
| Conflict resolution | Wait (blocking) | Abort & restart |
| Deadlock possible | Yes | No (timestamp ordered) |
| Cascading aborts | Possible (strict 2PL prevents) | Possible |
| Starvation | No (with fairness) | Yes (repeated aborts) |

---

## 4. Multiversion Concurrency Control (MVCC)

Instead of overwriting data, each write creates a **new version**. Readers see the version consistent with their start time, never blocking writers.

```
Time →  T1(start=10)     T2(start=20)     T3(start=30)

X versions:  X@5=100      X@15=200          X@25=300

T1 reads X → sees X@5=100 (version ≤ 10)
T2 reads X → sees X@15=200 (version ≤ 20)
T3 reads X → sees X@25=300 (version ≤ 30)

Writers never block readers; readers never block writers!
```

### MVCC Properties

| Feature | Advantage | Disadvantage |
|:--------|:---------|:------------|
| Read-write conflicts | None (reads see snapshot) | Storage overhead (multiple versions) |
| Write-write conflicts | Still need locking/validation | Garbage collection needed |
| Isolation level | Snapshot Isolation (SI) | Write skew anomaly possible |
| Used in | PostgreSQL, MySQL InnoDB, Oracle | — |

---

## 5. Optimistic Concurrency Control (OCC)

Assumes conflicts are **rare**. Transactions execute without locking, then **validate** before committing.

### Three Phases

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│1. READ   │───→│2. VALIDATE│───→│3. WRITE  │
│ (execute │    │ (check   │    │ (commit  │
│  locally)│    │  conflicts)│   │  changes)│
└──────────┘    └──────────┘    └──────────┘
  No locks!      Abort if        Apply writes
                 conflict        atomically
```

| When to Use | When NOT to Use |
|:-----------|:---------------|
| Low contention workloads | High contention (many aborts) |
| Read-heavy workloads | Write-heavy workloads |
| Short transactions | Long transactions (high abort cost) |

---

## 6. Isolation Levels

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Performance |
|:------|:----------:|:-------------------:|:------------:|:------------|
| **Read Uncommitted** | ✓ possible | ✓ | ✓ | Fastest |
| **Read Committed** | ✗ prevented | ✓ | ✓ | Fast |
| **Repeatable Read** | ✗ | ✗ prevented | ✓ | Moderate |
| **Serializable** | ✗ | ✗ | ✗ prevented | Slowest |
| **Snapshot Isolation** | ✗ | ✗ | ✗ | Good (MVCC-based) |

### Anomaly Illustrations

**Dirty Read:** T2 reads uncommitted data from T1; T1 later aborts.
```
T1: Write(X=100) ─────────── Abort
T2:        Read(X=100) ← dirty! (X never committed as 100)
```

**Non-Repeatable Read:** T2 reads X twice; T1 changes X between reads.
```
T1:                  Write(X=200)  Commit
T2: Read(X=100) ──────────────── Read(X=200) ← different value!
```

**Phantom Read:** T2 runs same query twice; T1 inserts new rows between.
```
T1:              INSERT INTO orders...  Commit
T2: SELECT * ─────────────────────────── SELECT * ← extra rows!
```

---

## 7. Distributed Concurrency Control

### 7.1 Serialization Graph

Transactions are serializable if and only if the **serialization graph** (conflict graph) has **no cycles**.

```
T1 → T2 (T1 wrote X, T2 read X after)
T2 → T3 (T2 wrote Y, T3 read Y after)
T3 → T1 (T3 wrote Z, T1 read Z after) → CYCLE → NOT SERIALIZABLE
```

### 7.2 Distributed Serialization

| Approach | Mechanism |
|:---------|:---------|
| **Distributed 2PL** | Each node runs local 2PL; 2PC for commit |
| **Distributed TO** | Global timestamps; local TO at each node |
| **Distributed OCC** | Local read phase; global validation at commit |
| **Spanner (TrueTime)** | GPS/atomic clock-based timestamps; external consistency |

---

## 8. Saga Pattern (Long-Running Transactions)

For transactions spanning multiple services (microservices), traditional 2PC is too expensive. **Sagas** break a transaction into a sequence of local transactions, each with a **compensating action**.

```
Saga: Book Trip
  T1: Reserve Flight  ←→  C1: Cancel Flight Reservation
  T2: Reserve Hotel    ←→  C2: Cancel Hotel Reservation
  T3: Charge Payment   ←→  C3: Refund Payment

If T3 fails:
  Execute C2 (cancel hotel) → C1 (cancel flight)
  = Backward recovery via compensation
```

### Saga Coordination

| Pattern | Description |
|:--------|:-----------|
| **Choreography** | Each service listens for events and triggers next step; no central coordinator |
| **Orchestration** | Central orchestrator directs each service; explicit workflow |

| Feature | Choreography | Orchestration |
|:--------|:----------:|:------------:|
| Coupling | Loose | Tighter |
| Complexity | Distributed logic | Centralized logic |
| Debugging | Harder (event chains) | Easier (single flow) |
| Scalability | Better | Coordinator bottleneck |

---

## 9. Concurrency Control Comparison

| Method | Blocking | Deadlock | Performance | Best For |
|:-------|:--------:|:--------:|:----------:|:---------|
| 2PL | Yes | Possible | Moderate | General OLTP |
| Strict 2PL | Yes | Possible | Moderate | Strong consistency |
| Timestamp Ordering | No (abort) | No | Variable | Low contention |
| MVCC | Minimal | No | Good | Read-heavy workloads |
| OCC | No | No | Good if low contention | Read-mostly |
| Saga | No | No | Good | Microservices |
