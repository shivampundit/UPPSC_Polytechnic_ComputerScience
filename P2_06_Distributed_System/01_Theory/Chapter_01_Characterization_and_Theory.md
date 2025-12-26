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

## Advanced Topics

### Modern Distributed Systems Architectures
- **Microservices:** Service mesh (Istio, Linkerd), API gateways, sidecar pattern, service discovery (Consul, etcd).
- **Serverless/FaaS:** AWS Lambda, Azure Functions, Google Cloud Functions; event-driven, auto-scaling, pay-per-use.
- **Edge Computing:** Process data near source; reduce latency; fog computing, CDNs (CloudFlare, Akamai).
- **Hybrid/Multi-Cloud:** Distribute across providers; avoid vendor lock-in; data sovereignty concerns.

### Consistency Models Beyond CAP
- **Eventual Consistency:** CRDTs (Conflict-Free Replicated Data Types), causal consistency, session guarantees.
- **Strong Consistency:** Linearizability, sequential consistency, serializability.
- **Tunable Consistency:** Cassandra/DynamoDB quorum reads/writes (R+W > N); trade-off latency vs consistency.
- **PACELC Theorem:** Extension of CAP; if Partition, choose A or C; Else choose Latency or Consistency.

### Clock Synchronization and Ordering
- **Physical Clocks:** NTP, PTP (Precision Time Protocol); Google TrueTime (GPS + atomic clocks).
- **Logical Clocks:** Lamport timestamps, Vector clocks, Version vectors; track causality without physical time.
- **Hybrid Logical Clocks (HLC):** Combine physical and logical; CockroachDB, Spanner use variants.

### Consensus Protocols in Production
- **Raft:** Leader-based, understandable; etcd, Consul use Raft; log replication, leader election, safety.
- **Multi-Paxos:** Google Chubby, Apache ZooKeeper (Zab variant); roles (proposer, acceptor, learner).
- **Byzantine Fault Tolerance:** PBFT, Tendermint; blockchain consensus; tolerates malicious nodes.
