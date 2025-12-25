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

## Exam Tips
- Draw 2PC sequence and identify blocking points.
- Explain Raft leader election and commit conditions.

## Practice Questions
1. Compare 2PC vs 3PC in terms of blocking and assumptions.
2. Outline Paxos roles and a typical proposal/accept/learn cycle.
