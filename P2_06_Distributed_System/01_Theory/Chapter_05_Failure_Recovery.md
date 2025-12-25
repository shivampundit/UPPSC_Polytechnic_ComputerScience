# Chapter 05: Failure Recovery

## Objectives
- Handle failures via detection, redundancy, checkpointing, and recovery protocols.
- Design systems for availability and resilience.

## Theory

### Failure Types & Detection
- Crash, omission, timing, Byzantine; detection via heartbeats, timeouts, suspicion (failure detectors: unreliable → eventually accurate).

### Redundancy & Replication
- Active replication (state machine replication) vs passive (primary‑backup); failover strategies.
- Data replication: synchronous vs asynchronous; consistency implications.

### Checkpointing & Recovery
- Uncoordinated vs coordinated checkpoints; domino effect risk in uncoordinated.
- Message logging: pessimistic/optimistic; rollback‑recovery.

### Availability Design
- N‑way redundancy, health checks, circuit breakers, bulkheads; graceful degradation.

## Key Terms
- Failure detector, Checkpoint, Message logging, Failover, Availability.

## Quick Revision
- Coordinated checkpoints avoid domino effects.
- Active replication supports fast failover; trade‑offs with consistency.

## Exam Tips
- Outline checkpoint/rollback sequence with logs.
- Enumerate failure detector properties and limits.

## Practice Questions
1. Design a rollback‑recovery scheme for a stream‑processing job.
2. Compare active vs passive replication for a read‑heavy service.
