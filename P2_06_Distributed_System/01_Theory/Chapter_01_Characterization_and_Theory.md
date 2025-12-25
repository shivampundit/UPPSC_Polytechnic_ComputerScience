# Chapter 01: Characterization and Theory

## Objectives
- Characterize distributed systems and common architecture models.
- Explain theoretical foundations: clocks, causality, and impossibility results.

## Theory

### Characteristics
- Multiple autonomous nodes communicating over a network; no shared memory.
- Concurrency, partial failures, variable latency, no global clock, heterogeneity.
- Transparency goals: access, location, concurrency, replication, failure, mobility.

### Architecture Models
- Client–server, peer‑to‑peer, layered services, microservices; data‑center vs edge.
- Communication paradigms: message passing (asynchronous/synchronous), RPC/RMI, publish–subscribe.

### Clocks & Causality
- Physical clocks drift; synchronization via NTP/PTP; bounds on skew.
- Logical clocks (Lamport): define happens‑before (→) relation; if a → b then LC(a) < LC(b).
- Vector clocks: capture causality precisely; detect concurrency (incomparable vectors).

### Impossibility & Trade‑offs
- FLP impossibility: consensus impossible in fully asynchronous systems with one faulty process.
- CAP theorem: cannot simultaneously guarantee Consistency, Availability, and Partition tolerance; choose trade‑off.
- Consistency models: strong, sequential, causal, eventual.

## Key Terms
- Transparency, RPC, Publish–subscribe, Lamport clock, Vector clock, FLP, CAP.

## Quick Revision
- No global clock; use logical/vector clocks for causality.
- FLP/CAP shape protocol and architecture choices.

## Exam Tips
- Draw happens‑before and show vector clock updates.
- Explain CAP with a simple partition example.

## Practice Questions
1. Illustrate causality with Lamport and vector clocks for three processes.
2. Discuss system design under CAP for a social feed service.
