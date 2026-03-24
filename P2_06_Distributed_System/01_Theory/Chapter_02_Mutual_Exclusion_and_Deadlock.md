# Chapter 02: Distributed Mutual Exclusion and Deadlock Detection

## 1. The Mutual Exclusion Problem

In distributed systems, multiple processes may compete for **shared resources** (e.g., a shared file, a database record). **Distributed mutual exclusion** ensures that at most one process executes in the critical section at any time — without shared memory or a global clock.

**Requirements:**
1. **Safety:** At most one process in the critical section at any time
2. **Liveness:** Every request to enter the critical section is eventually granted
3. **Fairness:** Requests are served in the order they were made (no starvation)

---

## 2. Centralized (Token-Based) Approaches

### 2.1 Coordinator-Based Algorithm

A single node acts as the **coordinator**. Processes send requests to it; the coordinator grants/queues them.

```
Process P1: ──REQUEST──→ ┌──────────┐ ──GRANT──→ P1 enters CS
Process P2: ──REQUEST──→ │Coordinator│ (queued)
Process P3: ──REQUEST──→ └──────────┘ (queued)
                         Queue: [P2, P3]
```

| Metric | Value |
|:-------|:------|
| Messages per CS entry | 3 (request + grant + release) |
| Synchronization delay | 2 message delays |
| Single point of failure? | **Yes** — coordinator crash halts system |

### 2.2 Token Ring Algorithm

Processes are arranged in a **logical ring**. A single token circulates; only the token holder may enter the critical section.

```
      P1 ──→ P2
      ↑       │
 [TOKEN]      ↓
      P4 ←── P3

Token circulates: P1 → P2 → P3 → P4 → P1 → ...
Only token holder can enter CS.
```

| Metric | Value |
|:-------|:------|
| Messages per CS entry | 1 to N−1 (token may traverse entire ring) |
| Avg wait | N/2 messages |
| Token loss? | Requires token regeneration protocol |

---

## 3. Permission-Based Algorithms

### 3.1 Lamport's Algorithm (1978)

Every process that wants to enter the CS broadcasts a **timestamped request** to all others and waits for replies from all.

**Steps:**
1. Process Pi sends REQUEST(timestamp_i, i) to all other processes
2. On receiving a REQUEST, a process sends REPLY if its own request has a higher timestamp (or no pending request), otherwise queues it
3. Pi enters CS when it has received REPLY from **all** other processes
4. On exiting CS, Pi sends RELEASE to all queued processes

| Metric | Value |
|:-------|:------|
| Messages per CS entry | 3(N−1): (N−1) requests + (N−1) replies + (N−1) releases |
| Ordering | Based on Lamport timestamps (total ordering) |

### 3.2 Ricart-Agrawala Algorithm (1981)

An optimization of Lamport's algorithm — **merges RELEASE into REPLY** (deferred replies).

**Rules:**
1. Pi sends REQUEST(timestamp_i, i) to all processes
2. On receiving REQUEST from Pj:
   - If Pi is **not requesting** or Pi's request has **higher timestamp** → send REPLY immediately
   - Otherwise → **defer** the reply (queue Pj's request)
3. Pi enters CS after receiving REPLY from **all N−1** processes
4. On exiting CS, Pi sends deferred REPLY messages to all queued processes

| Metric | Value |
|:-------|:------|
| Messages per CS entry | **2(N−1)**: (N−1) requests + (N−1) replies |
| Improvement over Lamport | Eliminates separate RELEASE messages |

### 3.3 Maekawa's Algorithm (1985)

Each process needs permission from only a **quorum** (voting set), not all processes. Quorums intersect pairwise.

| Metric | Value |
|:-------|:------|
| Messages per CS entry | **3√N** (approximately) |
| Quorum size | √N |
| Deadlock possible? | Yes — requires deadlock resolution |

### 3.4 Comparison Table

| Algorithm | Messages | Delay | SPOF | Deadlock |
|:----------|:--------:|:-----:|:----:|:--------:|
| Centralized | 3 | 2 | Yes | No |
| Token Ring | 1 to N−1 | 0 to N−1 | Token loss | No |
| Lamport | 3(N−1) | 2 | No | No |
| Ricart-Agrawala | 2(N−1) | 2 | No | No |
| Maekawa | 3√N | 2 | No | Yes |

---

## 4. Distributed Deadlock Detection

### 4.1 Deadlock in Distributed Systems

Deadlock occurs when processes hold resources and wait for resources held by others, forming a **circular wait** across multiple nodes.

**Necessary Conditions (Coffman's):**

| Condition | Description |
|:----------|:-----------|
| **Mutual Exclusion** | Resource can be held by only one process |
| **Hold and Wait** | Process holds resources while waiting for others |
| **No Preemption** | Resources cannot be forcibly taken |
| **Circular Wait** | Circular chain of processes, each waiting for the next |

### 4.2 Wait-For Graph (WFG)

A directed graph where an edge Pi → Pj means "Pi is waiting for a resource held by Pj." **Deadlock exists iff the WFG contains a cycle.**

```
Local WFG at Node 1:     Local WFG at Node 2:     Global WFG:
  P1 → P2                  P3 → P4                  P1 → P2 → P3 → P4
                            P4 → P1 (cross-node)          ↑            │
                                                           └────────────┘
                                                          CYCLE = DEADLOCK
```

### 4.3 Centralized Deadlock Detection

A **coordinator** collects local WFGs from all nodes, constructs the **global WFG**, and checks for cycles.

| Advantage | Disadvantage |
|:----------|:------------|
| Simple to implement | SPOF, message overhead, phantom deadlocks |

**Phantom Deadlock:** False deadlock detection due to stale information (delays in WFG updates from different nodes arriving at different times).

### 4.4 Distributed Deadlock Detection

#### Edge-Chasing (Path-Pushing) Algorithm

Each node sends **probe messages** along wait-for edges. If a probe returns to the initiator → cycle → deadlock.

**Chandy-Misra-Haas Algorithm:**
1. When Pi suspects deadlock, it sends probe (i, j, k) along each outgoing wait-for edge
2. Each node receiving a probe forwards it along its own wait-for edges
3. If probe returns to the **initiator** (i = k), deadlock is detected

```
P1 waits for P2:  probe(1,1,2) →
P2 waits for P3:  probe(1,2,3) →
P3 waits for P1:  probe(1,3,1) → P1 receives probe with initiator=1
                                   → DEADLOCK DETECTED!
```

### 4.5 Deadlock Resolution

Once a deadlock is detected, one or more processes must be **aborted** (victim selection):

| Strategy | Description |
|:---------|:-----------|
| **Abort youngest** | Kill the process with the latest timestamp |
| **Abort least work** | Kill the process that has done the least computation |
| **Abort fewest resources** | Kill the process holding the fewest resources |
| **Priority-based** | Kill the lowest-priority process |

### 4.6 Deadlock Prevention

| Strategy | Mechanism |
|:---------|:---------|
| **Wait-Die** | Older process waits; younger process is aborted (dies) and restarts |
| **Wound-Wait** | Older process preempts (wounds) younger; younger waits |
| **Timeout** | Abort process if it waits too long (simple but inaccurate) |

---

## 5. Modern Coordination Services

| Service | Mechanism | Use Case |
|:--------|:---------|:---------|
| **ZooKeeper** | Zab consensus; sequential znodes for distributed locks | Distributed coordination, leader election |
| **etcd** | Raft consensus; key-value with watch | Kubernetes service discovery, config |
| **Consul** | Raft + gossip; service mesh | Service discovery, health checking |
| **Redis (Redlock)** | Distributed locks across Redis instances | Lightweight distributed locking |
