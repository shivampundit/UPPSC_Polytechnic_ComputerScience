# Chapter 02: Mutual Exclusion and Deadlock

## Objectives
- Provide mutual exclusion without shared memory; analyze performance.
- Detect and resolve distributed deadlocks.

## Theory

### Distributed Mutual Exclusion
- Token‑based: circulate a unique token; holder enters CS (e.g., Token ring, Suzuki–Kasami broadcast).
- Permission‑based: request permissions from peers; enter CS after quorum/permission (Ricart–Agrawala using timestamps; Maekawa’s with groups).
- Performance metrics: message complexity, synchronization delay, fairness, starvation.

### Deadlock in Distributed Systems
- Resource allocation graphs distributed across nodes; wait‑for relationships span processes.
- Detection: edge chasing probes (detect cycles), global snapshots (Chandy–Lamport), centralized vs decentralized detectors.
- Resolution: abort or rollback one/more processes; select victims by minimal cost.

### Chandy–Lamport Snapshot (Brief)
- Record global state in asynchronous systems using markers on channels; creates consistent cut.

## Key Terms
- Token, Quorum, Ricart–Agrawala, Maekawa, Edge chasing, Snapshot.

## Quick Revision
- Token‑based vs permission‑based: trade message count vs coordination.
- Deadlock detection needs consistent global view.

## Advanced Topics

### Distributed Locking and Coordination
- **Distributed Locks:** ZooKeeper locks, etcd leases, Redis Redlock algorithm.
- **Lease-Based Mechanisms:** Time-bound locks; prevent indefinite holding; handle crash failures.
- **Quorum-Based Mutual Exclusion:** Maekawa's algorithm; reduce message complexity via subsets.
- **Optimizations:** Request batching, token piggyback, priority-based access.

### Deadlock Handling Strategies
- **Prevention:** Resource ordering, no hold-and-wait, preemption.
- **Avoidance:** Banker's algorithm (centralized); timestamp-based (wait-die, wound-wait).
- **Detection and Recovery:** Wait-for graph (WFG), edge chasing, chandy-misra-haas; victim selection for rollback.
- **Distributed Snapshot Algorithms:** Chandy-Lamport snapshot; captures consistent global state; deadlock detection, checkpointing.

### Modern Coordination Primitives
- **Distributed Transactions:** 2PC (Two-Phase Commit), 3PC (Three-Phase Commit); blocking vs non-blocking.
- **Optimistic Concurrency Control:** Validate before commit; abort on conflicts; MVCC (Multi-Version Concurrency Control).
- **Distributed Semaphores and Barriers:** Synchronize distributed processes; shared counters, consensus-based barriers.

### Practical Coordination Services
- **Apache ZooKeeper:** Leader election, configuration, distributed locks, group membership.
- **etcd:** Kubernetes backing store; consistent key-value store with watch API.
- **Consul:** Service discovery, health checking, KV store with strong consistency.
