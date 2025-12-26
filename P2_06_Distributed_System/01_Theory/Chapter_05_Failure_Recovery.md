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

## Advanced Topics

### Failure Detection
- **Heartbeat-Based:** Periodic pings; timeout indicates failure; false positives under network delays.
- **Gossip Protocols:** SWIM (Scalable Weakly-consistent Infection-style Process Group Membership); efficient failure detection in large clusters.
- **Failure Detector Properties:** Completeness (all crashes detected eventually), accuracy (no false positives); impossible to achieve both in asynchronous systems (FLP).
- **Eventually Perfect Detectors:** Used in consensus protocols; may have temporary mistakes.

### Checkpointing and Recovery
- **Coordinated Checkpointing:** All processes checkpoint together; consistent global state; domino effect avoided.
- **Uncoordinated Checkpointing:** Independent checkpoints; may rollback multiple times (domino effect).
- **Communication-Induced Checkpointing:** Piggyback checkpoint info on messages; force checkpoints to avoid domino.
- **Message Logging:** Pessimistic, optimistic, causal logging; replay messages on recovery; deterministic replay.

### Replication Strategies
- **Active Replication:** All replicas execute requests; requires deterministic execution, total order broadcast.
- **Passive Replication (Primary-Backup):** Primary executes, backup receives state updates; faster but slower failover.
- **Chain Replication:** Linear topology; head handles writes, tail handles reads; fault tolerance with chain repair.

### High Availability Techniques
- **Redundancy:** N+1, N+M spares; hot, warm, cold standby.
- **Failover Mechanisms:** Automatic failover, health checks, circuit breakers.
- **Disaster Recovery:** RTO (Recovery Time Objective), RPO (Recovery Point Objective); geo-replication, backup strategies.
