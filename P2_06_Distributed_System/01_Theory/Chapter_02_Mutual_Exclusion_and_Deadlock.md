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

## Exam Tips
- Derive messages for Ricart–Agrawala with N processes.
- Sketch edge‑chasing detection across two sites.

## Practice Questions
1. Compare Suzuki–Kasami vs Ricart–Agrawala in terms of message complexity.
2. Design a deadlock detector for a two‑site system with shared resources.
