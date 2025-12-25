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

## Exam Tips
- Draw 2PC message flow and discuss failure handling.
- Provide examples of isolation anomalies and fixes.

## Practice Questions
1. Compare 2PL vs MVCC for a mixed read/write workload.
2. Design a saga for an e‑commerce order with compensations.
