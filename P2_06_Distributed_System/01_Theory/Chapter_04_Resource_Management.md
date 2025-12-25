# Chapter 04: Resource Management

## Objectives
- Allocate and schedule resources across nodes efficiently.
- Manage naming, directory services, and load balancing.

## Theory

### Naming & Directory Services
- Flat vs hierarchical naming; namespaces and resolution.
- Distributed directories: consistency, replication, caching; examples: DNS‑like systems, ZooKeeper/etcd for coordination.

### Resource Allocation & Scheduling
- Centralized vs decentralized schedulers; fairness, throughput, latency.
- Load balancing: static (hashing) vs dynamic (work stealing, feedback‑based).
- Data‑locality: schedule tasks near data (e.g., MapReduce/Hadoop).

### Admission Control & QoS
- Rate limiting, quotas, priorities; queueing models (M/M/1 basics).

### Coordination Services
- Leader election, configuration management, distributed locks via consensus stores.

## Key Terms
- Namespace, Directory, Load balancing, Data locality, QoS, ZooKeeper.

## Quick Revision
- Use coordination services for locks/election.
- Prefer data‑local scheduling for throughput.

## Exam Tips
- Sketch a load balancer strategy for heterogeneous nodes.
- Map resource allocation to objectives (latency vs throughput).

## Practice Questions
1. Design a naming scheme with replication and caching for a large cluster.
2. Propose a dynamic load balancing algorithm and analyze its stability qualitatively.
