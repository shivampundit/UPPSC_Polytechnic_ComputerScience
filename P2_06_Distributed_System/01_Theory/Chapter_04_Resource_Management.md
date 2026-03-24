# Chapter 04: Distributed Resource Management

## 1. Introduction

Distributed resource management involves **naming, locating, allocating, and scheduling** resources across a distributed system. Resources include CPUs, memory, storage, network bandwidth, and application services.

---

## 2. Naming and Name Resolution

### 2.1 Why Naming Matters

Resources need **location-independent names** so clients can access them regardless of physical location (location transparency).

| Naming Level | Example | Purpose |
|:-------------|:--------|:--------|
| **Flat names** | UUIDs, MAC addresses | Unique identification |
| **Structured names** | DNS names (www.example.com) | Hierarchical organization |
| **Attribute-based** | LDAP queries, service discovery | Search by properties |

### 2.2 DNS: Hierarchical Name Resolution

```
Root (.)
├── com
│   ├── google
│   │   ├── www      → 142.250.190.4
│   │   └── mail     → 142.250.190.5
│   └── github
│       └── www      → 140.82.121.4
├── org
│   └── wikipedia
│       └── en       → 208.80.154.224
└── edu
    └── mit
        └── web      → 18.7.22.83

Resolution: Recursive or Iterative queries through DNS hierarchy
```

### 2.3 Service Discovery Patterns

| Pattern | Mechanism | Examples |
|:--------|:---------|:---------|
| **Client-side discovery** | Client queries registry, then connects directly | Netflix Eureka |
| **Server-side discovery** | Load balancer queries registry on behalf of client | AWS ELB, Kubernetes |
| **DNS-based** | Service registered as DNS entries | Consul DNS, CoreDNS |
| **Gossip-based** | Nodes share service info via epidemic protocol | Serf, Cassandra |

---

## 3. Distributed Resource Allocation

### 3.1 Load Balancing

Distributing workload across multiple nodes to optimize resource utilization, minimize response time, and avoid overload.

| Strategy | Description | When to Use |
|:---------|:-----------|:-----------|
| **Round-Robin** | Cycle through servers sequentially | Equal capacity servers |
| **Weighted Round-Robin** | Assign proportion based on capacity | Heterogeneous servers |
| **Least Connections** | Route to server with fewest active connections | Variable request duration |
| **Random** | Randomly select a server | Simple, surprisingly effective |
| **Consistent Hashing** | Hash-based assignment; minimal redistribution on changes | Distributed caches, DHTs |
| **Locality-aware** | Route based on data locality | Reduce network transfer |

### 3.2 Consistent Hashing

Maps both servers and keys to a **hash ring**. Each key is served by the first server found clockwise on the ring.

```
Hash Ring (0 to 2^m - 1):

              0
          ╱       ╲
       S1 ●         ● S2
      ╱                 ╲
    ╱    K1●   K2●        ╲
   │                       │
    ╲        K3●          ╱
      ╲                 ╱
       S3 ●         ● S4
          ╲       ╱
              
K1 → S2 (first server clockwise)
K2 → S2
K3 → S4

Adding/removing a server only affects ~1/N of keys.
```

**Virtual nodes:** Each physical server has multiple positions on the ring for better load distribution.

### 3.3 Data Partitioning

| Strategy | Description | Pros | Cons |
|:---------|:-----------|:-----|:-----|
| **Hash partitioning** | Partition by hash(key) | Even distribution | Range queries difficult |
| **Range partitioning** | Partition by key ranges | Range queries efficient | Hot spots possible |
| **Directory-based** | Lookup table maps keys to nodes | Flexible | Directory is bottleneck |

---

## 4. Distributed Scheduling

### 4.1 Process Migration

Moving a running process from one node to another to balance load or improve locality.

**Steps:** Suspend process → Transfer state (memory, registers, open files) → Resume on target node.

**Challenges:**
- Residual dependencies (open network connections, local file handles)
- Communication cost of state transfer
- Non-preemptive vs. preemptive migration

### 4.2 Task Scheduling Strategies

| Strategy | Description |
|:---------|:-----------|
| **Non-migratory** | Task assigned to a node at submission time; no movement |
| **Migratory** | Tasks can move between nodes during execution |
| **Sender-initiated** | Overloaded node seeks underloaded nodes to offload work |
| **Receiver-initiated** | Underloaded node requests work from others |
| **Symmetric** | Both sender and receiver can initiate transfers |

### 4.3 Scheduling in Modern Systems

| System | Scheduler | Approach |
|:-------|:---------|:---------|
| **Kubernetes** | kube-scheduler | Predicate-based filtering + scoring; considers node resources, affinity, taints |
| **YARN** | ResourceManager | Capacity/Fair scheduling across containers |
| **Mesos** | Two-level scheduling | Resource offers to frameworks; frameworks choose |
| **Spark** | DAG scheduler | Breaks job into stages; schedules tasks to data-local nodes |

---

## 5. Replication Management

### 5.1 Why Replicate?

| Goal | Description |
|:-----|:-----------|
| **Availability** | If one replica fails, others serve requests |
| **Performance** | Serve reads from nearby replicas (reduce latency) |
| **Fault tolerance** | Survive N−1 failures with N replicas |
| **Scalability** | Distribute read load across replicas |

### 5.2 Replication Strategies

| Strategy | Description | Consistency | Performance |
|:---------|:-----------|:------------|:-----------|
| **Primary-Backup** | All writes go to primary; primary replicates to backups | Strong | Write bottleneck at primary |
| **Multi-Primary** | Any replica can accept writes; must resolve conflicts | Eventual/Causal | High throughput |
| **Quorum-Based** | R+W > N ensures overlap; R reads, W writes, N replicas | Tunable | Flexible |
| **Chain Replication** | Writes enter head, propagate to tail; reads from tail | Strong | High throughput |

### 5.3 Quorum Systems

With N replicas, read quorum R, and write quorum W:

$$R + W > N \quad \text{(guarantees read sees latest write)}$$
$$W + W > N \quad \text{(prevents conflicting concurrent writes)}$$

| Configuration | R | W | N | Properties |
|:-------------|:---:|:---:|:---:|:----------|
| Read-heavy | 1 | N | N | Fast reads, slow writes |
| Write-heavy | N | 1 | N | Fast writes, slow reads |
| Balanced | N/2+1 | N/2+1 | N | Balanced read/write |
| Cassandra default | 2 | 2 | 3 | Quorum consistency |

---

## 6. Caching in Distributed Systems

| Cache Strategy | Description | Consistency Model |
|:---------------|:-----------|:-----------------|
| **Cache-aside** | App checks cache first; on miss, reads DB and populates cache | Stale possible |
| **Write-through** | Writes to cache and DB simultaneously | Strong |
| **Write-behind** | Writes to cache; async flush to DB | Eventual |
| **Read-through** | Cache automatically loads from DB on miss | Depends on TTL |

**Cache invalidation** is one of the hardest problems in distributed systems — approaches include TTL expiry, event-driven invalidation, and versioning.
