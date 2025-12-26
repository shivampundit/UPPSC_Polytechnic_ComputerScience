# Chapter 03: Agreement Protocols

## Objectives
- Achieve agreement/consensus among distributed processes tolerating failures.
- Differentiate crash vs Byzantine fault models and protocols.

## Theory

### Consensus & Agreement
- Agreement: all non‑faulty processes decide the same value; validity and termination properties.
- Fault models: crash (stop), omission (lost messages), Byzantine (arbitrary/malicious behavior).

### Two‑Phase Commit (2PC)
- Coordinator asks participants to prepare; if all vote yes → commit; otherwise abort.
- Blocks on coordinator or participant failures; requires logs and recovery.

### Three‑Phase Commit (3PC)
- Adds an extra phase to avoid blocking; assumptions (bounded delays, fail‑stop).

### Leader‑based Consensus (Paxos/Raft overview)
- Paxos: proposer/acceptor/learner roles; majority quorums; safety under asynchrony with partial failures.
- Raft: leader election, log replication, commit rules; focuses on understandability and implementation.

### Byzantine Agreement (Brief)
- Requires ≥ 3f + 1 nodes to tolerate f Byzantine faults; protocols like PBFT achieve practical consensus with authenticated messages.

## Key Terms
- 2PC, 3PC, Paxos, Raft, PBFT, Quorum, Crash vs Byzantine.

## Quick Revision
- 2PC blocks; Raft/Paxos use quorums for safety.
- Byzantine tolerance needs larger node counts.

## Advanced Topics

### Consensus Protocol Comparison
- **Raft:** Leader-based, log replication, term-based elections; easier to understand than Paxos; used in etcd, Consul.
- **Paxos (Multi-Paxos):** Classic consensus; proposers, acceptors, learners; Google Chubby, Apache ZooKeeper (Zab).
- **Viewstamped Replication:** Primary-backup with view changes; precursor to PBFT.
- **EPaxos (Egalitarian Paxos):** No leader bottleneck; better load distribution; complex implementation.

### Byzantine Fault Tolerance
- **PBFT (Practical Byzantine Fault Tolerance):** Tolerates f byzantine nodes in 3f+1 system; message complexity O(n²).
- **HotStuff:** Optimized PBFT variant; linear view change; used in Libra/Diem blockchain.
- **Tendermint:** BFT consensus for blockchains; 2/3+ quorum; instant finality.
- **Byzantine Agreement:** FLP impossibility (asynchronous consensus impossible with one crash failure); workarounds with randomness or partial synchrony.

### Atomic Commitment Protocols
- **2PC (Two-Phase Commit):** Coordinator-based; prepare/commit phases; blocking on coordinator failure.
- **3PC (Three-Phase Commit):** Add pre-commit phase; non-blocking but requires bounded message delays.
- **Paxos Commit:** Use Paxos for coordinator role; non-blocking, fault-tolerant.

### Modern Distributed Consensus Applications
- **Blockchain Consensus:** Proof-of-Work (Bitcoin), Proof-of-Stake (Ethereum 2.0), BFT variants.
- **Distributed Databases:** Google Spanner (TrueTime + Paxos), CockroachDB (Raft), YugabyteDB.
- **Service Coordination:** Leader election for distributed services; configuration management; membership protocols.
