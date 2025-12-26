# Chapter 06: Transactions and Concurrency

## Objectives
- Manage distributed transactions with ACID properties and concurrency control.
- Apply 2PC/3PC, locking, timestamps, and optimistic methods.

## Theory

### Transactions & ACID
- Atomicity, Consistency, Isolation, Durability; isolation levels (read uncommitted → serializable).

### Concurrency Control
- Two‑phase locking (2PL): growing/shrinking phases; deadlocks possible; use detection/avoidance.
- Timestamp ordering: order by timestamps; resolves conflicts via aborts; guarantees serializability.
- Optimistic concurrency: read/compute → validate → write; low conflict workloads.
- Multiversion concurrency control (MVCC): readers see snapshots; writers create new versions.

### Distributed Transactions
- 2PC: prepare/commit with logs; coordinator orchestrates.
- 3PC: non‑blocking under bounded delays.
- Sagas: long‑running transactions via sequence of local transactions and compensations.

### Isolation & Consistency in Distributed DBs
- Snapshot isolation; anomalies (write skew); read/write quorums for replicated data.

## Key Terms
- ACID, Isolation levels, 2PL, MVCC, 2PC, Saga, Quorum.

## Quick Revision
- 2PL ensures serializability; MVCC improves read concurrency.
- Sagas handle long workflows with compensations.

## Advanced Topics

### Concurrency Control Mechanisms
- **Two-Phase Locking (2PL):** Growing/shrinking phases; strict 2PL holds locks until commit; prevents all anomalies but may deadlock.
- **Multi-Version Concurrency Control (MVCC):** Multiple versions; readers don't block writers; snapshot isolation; PostgreSQL, MySQL InnoDB.
- **Optimistic Concurrency Control (OCC):** Validate at commit; abort on conflicts; good for low-contention workloads.
- **Timestamp Ordering:** Assign timestamps to transactions; enforce serial order; may cause starvation.

### Distributed Transactions
- **Two-Phase Commit (2PC):** Coordinator + participants; prepare/commit; blocking on coordinator failure.
- **Three-Phase Commit (3PC):** Non-blocking variant; requires bounded message delays and failure detection.
- **Sagas:** Long-lived transactions split into steps; each step with compensation; eventual consistency; Choreography vs Orchestration.
- **Consensus-Based Commit:** Use Paxos/Raft for coordinator; fault-tolerant, non-blocking.

### Isolation Levels
- **Read Uncommitted:** Dirty reads possible; lowest isolation.
- **Read Committed:** No dirty reads; default in many DBs.
- **Repeatable Read:** No non-repeatable reads; PostgreSQL default.
- **Serializable:** Strongest; prevents all anomalies; SSI (Serializable Snapshot Isolation) in PostgreSQL.
- **Snapshot Isolation:** Read from consistent snapshot; write skew possible; weaker than serializable.

### Modern Distributed Databases
- **Google Spanner:** Global strong consistency; TrueTime API; external consistency.
- **CockroachDB:** Distributed SQL; Raft replication; serializable isolation.
- **Cassandra/DynamoDB:** Eventual consistency; tunable consistency levels; leaderless replication.
- **NewSQL:** Combine ACID guarantees with horizontal scalability; VoltDB, NuoDB.
