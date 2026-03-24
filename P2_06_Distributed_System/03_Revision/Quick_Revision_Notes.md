# Quick Revision Notes: Distributed Systems

## 1. Characterization & Foundations

### What is a Distributed System?
**Definition:** Collection of independent computers that appears to users as a single coherent system.

### Key Characteristics
1. **Concurrency:** Components execute simultaneously
2. **Lack of Global Clock:** No single time reference
3. **Independent Failures:** Components fail independently
4. **Heterogeneity:** Different hardware, OS, languages, networks
5. **Scalability:** Can grow in size/complexity
6. **Transparency:** Hide distribution from users

### Transparency Types
| Type | What is Hidden | Example |
|------|----------------|---------|
| **Access** | Data representation, access methods | Remote file access looks local |
| **Location** | Physical location of resources | URL doesn't specify server location |
| **Migration** | Resource movement | Mobile user maintains connection |
| **Replication** | Multiple copies of resources | User unaware of replicated data |
| **Concurrency** | Shared resources, simultaneous access | Database concurrent transactions |
| **Failure** | Failures and recovery | System continues despite node failure |

### Goals of Distributed Systems
1. **Resource Sharing:** Hardware, software, data
2. **Distribution Transparency:** Hide complexity
3. **Openness:** Standards-based, interoperable
4. **Scalability:** Size, geographic, administrative
5. **Fault Tolerance:** Continue despite failures
6. **Performance:** Speedup through parallelism

### Challenges
- **Naming:** How to find resources?
- **Security:** Authentication, authorization, encryption
- **Synchronization:** Coordinate without global clock
- **Consistency:** Maintain data consistency across replicas
- **Failure Handling:** Detect, mask, recover from failures

---

## 2. Theoretical Foundations

### Event Ordering
- **Happened-Before Relation ($\to$):** Lamport's partial ordering
  1. If $a$ and $b$ in same process and $a$ before $b$, then $a \to b$
  2. If $a$ is send and $b$ is receive of same message, then $a \to b$
  3. Transitive: If $a \to b$ and $b \to c$, then $a \to c$
- **Concurrent Events:** If not $a \to b$ and not $b \to a$, then $a \parallel b$

### Logical Clocks

#### Lamport's Logical Clock
- **Rules:**
  1. Before event $e_i$: $C_i = C_i + 1$
  2. On send message $m$: timestamp $ts(m) = C_i$
  3. On receive message $m$: $C_j = \max(C_j, ts(m)) + 1$
- **Property:** If $a \to b$, then $C(a) < C(b)$
- **Limitation:** $C(a) < C(b)$ does NOT imply $a \to b$ (can't determine causality from timestamps alone)

#### Vector Clocks
- **Each process maintains vector:** $V_i[1..n]$ where $n$ = number of processes
- **Rules:**
  1. Before local event: $V_i[i] = V_i[i] + 1$
  2. On send: attach $V_i$
  3. On receive from $j$: $V_i[k] = \max(V_i[k], V_j[k])$ for all $k$; then $V_i[i] = V_i[i] + 1$
- **Causality:** $a \to b$ iff $V(a) < V(b)$ (component-wise comparison)
- **Detect:** Concurrent events ($V(a) \parallel V(b)$)

### Global State
- **Consistent Cut:** If event $e$ in cut, then all events $f$ (where $f \to e$) also in cut
- **Snapshot Algorithm (Chandy-Lamport):**
  1. Initiator records its state, sends marker on all outgoing channels
  2. On receiving first marker on channel $c$:
     - Record own state
     - Record state of $c$ as empty
     - Send marker on all outgoing channels
  3. On receiving marker on channel $c$ (not first):
     - Record messages received on $c$ since recording state

---

## 3. Distributed Mutual Exclusion

### Problem Statement
Ensure only one process in critical section at a time, in distributed setting (no shared memory).

### Requirements
1. **Mutual Exclusion:** At most one process in CS
2. **Progress (No Deadlock):** If no process in CS, one will enter
3. **Fairness (No Starvation):** All requests eventually granted
4. **Fault Tolerance:** Handle failures gracefully

### Algorithms

#### 1. Centralized Algorithm
- **Coordinator** grants permission to enter CS
- **Process:**
  1. Request to coordinator
  2. Coordinator grants if no one in CS, else queues request
  3. Release notifies coordinator
- **Pros:** Simple, fair (FIFO queue), 3 messages per entry
- **Cons:** Single point of failure, performance bottleneck

#### 2. Distributed Algorithm (Ricart-Agrawala)
- **Idea:** Process requests permission from ALL other processes
- **Process:**
  1. Multicast request with timestamp to all
  2. Process $j$ replies OK if:
     - Not interested in CS, OR
     - Has lower priority (higher timestamp)
  3. Enter CS when received OK from all
  4. On exit, send deferred replies
- **Messages:** $2(n-1)$ per entry (request + reply from each)
- **Pros:** No coordinator, fair (timestamp ordering)
- **Cons:** High message complexity, single point of failure (any process failure blocks system)

#### 3. Token Ring Algorithm
- **Logical ring** of processes
- **Token circulates:** Only token holder can enter CS
- **Process:**
  1. Wait for token
  2. If want CS: enter, then pass token
  3. If don't want CS: immediately pass token
- **Messages:** Variable (depends on token circulation)
- **Pros:** Fair (each process gets turn), no starvation
- **Cons:** Token loss is catastrophic, bandwidth wasted if low demand

#### Maekawa's Algorithm (Voting-Based)
- **Voting sets:** Each process $P_i$ has voting set $V_i$
- **Intersection property:** $V_i \cap V_j \neq \emptyset$ for all $i, j$
- **Request from voting set only** (not all processes)
- **Messages:** $O(\sqrt{n})$ instead of $O(n)$

### Comparison
| Algorithm | Messages/Entry | Fault Tolerance | Complexity |
|-----------|----------------|-----------------|------------|
| **Centralized** | 3 | Coordinator failure fatal | Simple |
| **Distributed** | $2(n-1)$ | Any failure fatal | Complex |
| **Token Ring** | 1 to ∞ | Token loss fatal | Moderate |
| **Maekawa** | $O(\sqrt{n})$ | Better | Complex |

---

## 4. Distributed Deadlock Detection

### Deadlock vs Mutual Exclusion
- **Deadlock:** Circular wait for resources
- **Necessary Conditions (Coffman):**
  1. Mutual exclusion
  2. Hold and wait
  3. No preemption
  4. Circular wait

### Resource vs Communication Deadlock
- **Resource Deadlock:** Processes wait for resources held by others
- **Communication Deadlock:** Processes wait for messages from each other

### Wait-For Graph (WFG)
- **Nodes:** Processes
- **Edges:** $P_i \to P_j$ if $P_i$ waits for resource held by $P_j$
- **Deadlock:** Cycle in WFG

### Detection Algorithms

#### 1. Centralized Deadlock Detection
- **Coordinator maintains global WFG**
- **Each site sends local WFG to coordinator periodically**
- **Coordinator merges graphs, detects cycles**
- **Pros:** Simple, accurate
- **Cons:** Coordinator bottleneck, single point of failure

#### 2. Distributed Deadlock Detection

##### Path-Pushing Algorithm
- Each site maintains local WFG
- **Propagate paths:** If $P_i \to P_j$ locally and $P_j$ waits externally, forward path info
- **Detect:** If path returns to originator, cycle detected
- **Pros:** Distributed detection
- **Cons:** High message overhead

##### Edge-Chasing Algorithm
- **Probe messages** follow edges in WFG
- **Initiator sends probe** when blocked
- **Deadlock:** Probe returns to initiator
- **Variants:** Chandy-Misra-Haas, Obermarck

#### 3. Deadlock Prevention
- **Resource Ordering:** Request resources in fixed order
- **Wait-Die / Wound-Wait (Timestamp-based):**
  - **Wait-Die:** Older waits, younger dies (aborts)
  - **Wound-Wait:** Older wounds (preempts) younger, younger waits
- **Two-Phase Locking:** Acquire all resources before proceeding

### False Deadlocks
- **Problem:** Inconsistent global state due to message delays
- **Example:** Detection algorithm sees $P_1 \to P_2$ and $P_2 \to P_1$ but requests already satisfied
- **Solution:** Use consistent snapshots (Chandy-Lamport)

---

## 5. Agreement Protocols

### Problem: Reach consensus in presence of failures

### Byzantine Generals Problem
- **Scenario:** Generals must agree on attack/retreat
- **Faulty generals (Byzantine faults):** Send incorrect/inconsistent messages
- **Goal:** Non-faulty generals reach agreement
- **Result:** Need $3m + 1$ generals to tolerate $m$ faulty generals

### Two-Phase Commit (2PC)
**Use:** Atomic commitment in distributed transactions

#### Protocol
1. **Phase 1 (Voting):**
   - Coordinator sends VOTE-REQUEST to all participants
   - Participants respond VOTE-COMMIT or VOTE-ABORT
2. **Phase 2 (Decision):**
   - If all VOTE-COMMIT: Coordinator sends GLOBAL-COMMIT
   - If any VOTE-ABORT: Coordinator sends GLOBAL-ABORT
   - Participants commit/abort accordingly

#### Properties
- **All-or-nothing:** Either all commit or all abort
- **Blocking:** If coordinator fails after voting, participants blocked waiting for decision
- **Timeout handling:** Participants can abort after timeout

### Three-Phase Commit (3PC)
**Improvement over 2PC:** Non-blocking

#### Phases
1. **Can-Commit:** Coordinator asks if participants can commit
2. **Pre-Commit:** Coordinator sends PRE-COMMIT if all yes
3. **Do-Commit:** Coordinator sends DO-COMMIT to finalize

**Advantage:** Participants can make progress even if coordinator fails (using state machine)

### Paxos Consensus Algorithm
- **Roles:** Proposer, Acceptor, Learner
- **Guarantees:** Safety (agreement), Liveness (eventual progress)
- **Use:** Replicated state machines (e.g., Google Chubby)

### Raft Consensus Algorithm
- **Simpler than Paxos**
- **Leader election → Log replication → Safety**
- **Use:** etcd, Consul

---

## 6. Distributed Resource Management

### Resource Allocation
- **Static:** Fixed allocation at process creation
- **Dynamic:** Allocate on demand
- **Goal:** Maximize utilization, minimize waiting time

### Load Balancing
**Goal:** Distribute workload evenly across nodes

#### Policies
1. **Static:** Pre-assign tasks (simple, no overhead, inflexible)
2. **Dynamic:** Migrate tasks based on load (adaptive, overhead)

#### Algorithms
- **Sender-initiated:** Overloaded node sends tasks to underloaded
- **Receiver-initiated:** Underloaded node requests tasks from overloaded
- **Symmetric:** Both sender and receiver initiate

#### Metrics
- **CPU utilization, memory usage, queue length**

### Process Migration
**Move running process from one node to another**

#### Steps
1. **Freeze process** on source
2. **Transfer state** (memory, registers, open files) to destination
3. **Resume process** on destination

#### Challenges
- **Residual dependencies:** Open files, network connections
- **Location transparency:** Update references to migrated process
- **Overhead:** Migration cost vs benefit

### Scheduling
- **Task scheduling:** Assign tasks to processors
- **Thread scheduling:** Within multiprocessor node
- **Gang scheduling:** Co-schedule communicating processes for reduced latency

---

## 7. Failure Recovery

### Failure Types
1. **Fail-Stop:** Process halts, detectable
2. **Byzantine:** Arbitrary behavior, malicious
3. **Crash:** Process stops without notification
4. **Omission:** Message loss (send/receive omission)
5. **Timing:** Response outside time bounds (real-time systems)

### Fault Tolerance Techniques

#### 1. Checkpointing
- **Save process state periodically**
- **On failure: rollback to last checkpoint**
- **Types:**
  - **Independent:** Each process checkpoints independently (can have orphan/lost messages)
  - **Coordinated:** All processes checkpoint together (consistent global state)
  - **Communication-Induced:** Combine independent + forced checkpoints to avoid inconsistency

#### 2. Message Logging
- **Log messages** to recreate state after failure
- **Pessimistic logging:** Log before processing (slow but safe)
- **Optimistic logging:** Log asynchronously (fast but complex recovery)

#### 3. Replication
- **Active replication:** All replicas process all requests
- **Passive replication:** Primary processes, backups standby
- **State-machine replication:** Deterministic replicas process requests in same order

### Recovery Strategies
- **Backward recovery:** Rollback to previous correct state (checkpointing)
- **Forward recovery:** Move to new correct state (error correction)

### Failure Detection
- **Heartbeat:** Periodic "I'm alive" messages
- **Timeout:** Declare failure if no response within time limit
- **Gossip protocols:** Nodes share status information
- **Challenge:** Distinguish slow process from failed process

---

## Quick Reference Tables

### Clock Comparison
| Clock | Timestamp Size | Causality Detection | Use |
|-------|----------------|---------------------|-----|
| **Lamport** | 1 integer | Partial (one direction) | Event ordering |
| **Vector** | $n$ integers | Full (both directions) | Debugging, consistency |

### Mutual Exclusion Algorithms
| Algorithm | Messages | Delay | Bottleneck |
|-----------|----------|-------|------------|
| **Centralized** | 3 | 2 messages | Coordinator |
| **Distributed (RA)** | $2(n-1)$ | $(n-1)$ messages | All processes |
| **Token Ring** | 0 to ∞ | 0 to $n-1$ messages | Token loss |

### Commit Protocols
| Protocol | Phases | Blocking | Complexity |
|----------|--------|----------|------------|
| **2PC** | 2 | Yes (coordinator failure) | Simple |
| **3PC** | 3 | No | Complex |

---

## Important Formulas

### Lamport Clock
- $C(e) < C(f)$ does NOT imply $e \to f$
- Must use vector clocks for full causality

### Vector Clock Comparison
- $V_1 < V_2$ iff $V_1[i] ≤ V_2[i]$ for all $i$ AND $V_1[j] < V_2[j]$ for some $j$
- $V_1 \parallel V_2$ (concurrent) if neither $V_1 < V_2$ nor $V_2 < V_1$

### Byzantine Fault Tolerance
- **Total processes needed:** $n ≥ 3m + 1$ to tolerate $m$ Byzantine faults

---

## Exam Tips
- ✅ **Lamport vs Vector Clocks:** Vector can detect concurrency, Lamport cannot
- ✅ **Mutual Exclusion:** Know message counts for each algorithm
- ✅ **2PC Blocking:** If coordinator fails in phase 2, participants blocked
- ✅ **Consistent Cut:** Draw happened-before diagrams, identify consistent states
- ✅ **Byzantine Generals:** $3m+1$ formula is key
- ✅ **Checkpointing:** Coordinated avoids domino effect, independent is flexible
- ✅ **WFG Cycles:** Practice drawing wait-for graphs, detecting deadlocks

---

**Key Takeaway:** Distributed Systems = **Coordination without Central Control**
- **Time:** Logical clocks for ordering
- **Synchronization:** Mutual exclusion, deadlock detection
- **Agreement:** Consensus protocols (2PC, 3PC, Paxos)
- **Reliability:** Replication, checkpointing, failure recovery
