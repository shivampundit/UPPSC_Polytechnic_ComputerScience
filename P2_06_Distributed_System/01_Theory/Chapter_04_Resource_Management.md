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

## Advanced Topics

### Distributed Scheduling
- **Task Scheduling:** YARN, Kubernetes scheduler; resource requests/limits, affinity/anti-affinity, taints/tolerations.
- **Data-Aware Scheduling:** Move computation to data (Hadoop); reduce network I/O; locality optimization.
- **Gang Scheduling:** Schedule related tasks together (MPI, deep learning); all-or-nothing allocation.
- **Fair Scheduling:** Dominant Resource Fairness (DRF); weighted fair queueing; prevent starvation.

### Load Balancing Strategies
- **Client-Side:** Client picks server (consistent hashing, random, least connections).
- **Server-Side:** Layer 4 (TCP/UDP, HAProxy, NGINX), Layer 7 (HTTP, application-aware).
- **Consistent Hashing:** Minimize remapping on node add/remove; virtual nodes for balance.
- **Dynamic Load Balancing:** Monitor server load; adaptive algorithms; feedback-based decisions.

### Resource Allocation Algorithms
- **Best-Fit, First-Fit, Worst-Fit:** Bin packing heuristics for resource allocation.
- **Auction-Based:** Economic models; bid for resources; incentive-compatible mechanisms.
- **Machine Learning-Based:** Predict resource needs; autoscaling; workload classification.

### Naming and Directory Services
- **DNS (Domain Name System):** Hierarchical naming; caching, TTL, anycast for geo-distribution.
- **Service Discovery:** Consul, etcd, ZooKeeper; dynamic registration, health checks, DNS/HTTP APIs.
- **Content-Addressable Storage:** IPFS, Git; name by content hash; deduplication, versioning.
