# Chapter 4: Process Synchronization

## The Critical Section Problem

When multiple processes access shared data concurrently, race conditions can occur. The **critical section** is the code segment accessing shared resources.

### Requirements for Solution

| Requirement | Description |
|---|---|
| **Mutual exclusion** | Only one process in its critical section at a time |
| **Progress** | If no process is in CS, one waiting process must be allowed to enter |
| **Bounded waiting** | A bound on how many times other processes enter CS before a waiting process |

---

## Synchronization Mechanisms

### Peterson's Solution (2 processes)

```
flag[0] = flag[1] = false
turn = 0

Process i (i = 0 or 1, j = 1-i):
  flag[i] = true
  turn = j         // give turn to other
  while (flag[j] && turn == j)
      ; // busy wait
  // CRITICAL SECTION
  flag[i] = false
```

Satisfies all three requirements but works only for 2 processes and requires busy waiting.

### Semaphores

| Type | Values | Use |
|---|---|---|
| **Binary (mutex)** | 0 or 1 | Mutual exclusion |
| **Counting** | 0 to N | Control access to N instances of a resource |

**Operations (atomic):**
- `wait(S)` / `P(S)`: if S > 0, decrement S; else block
- `signal(S)` / `V(S)`: increment S; wake one blocked process

### Mutex vs. Semaphore

| Feature | Mutex | Semaphore |
|---|---|---|
| Values | 0 or 1 | 0 to N |
| Ownership | Lock owner must unlock | Any process can signal |
| Purpose | Mutual exclusion only | Counting + signaling |

---

## Classical Synchronization Problems

### 1. Producer-Consumer (Bounded Buffer)

```
Shared: buffer[N], in=0, out=0
Semaphores: empty=N, full=0, mutex=1

Producer:                    Consumer:
  produce item               wait(full)
  wait(empty)                wait(mutex)
  wait(mutex)                item = buffer[out]
  buffer[in] = item          out = (out+1) % N
  in = (in+1) % N            signal(mutex)
  signal(mutex)              signal(empty)
  signal(full)               consume item
```

### 2. Readers-Writers Problem

Multiple readers can read simultaneously; writers need exclusive access.

```
Semaphores: rw_mutex=1, mutex=1
Variable: read_count=0

Writer:                      Reader:
  wait(rw_mutex)               wait(mutex)
  // write                     read_count++
  signal(rw_mutex)             if (read_count == 1)
                                   wait(rw_mutex)
                               signal(mutex)
                               // read
                               wait(mutex)
                               read_count--
                               if (read_count == 0)
                                   signal(rw_mutex)
                               signal(mutex)
```

First readers-writers: readers have priority (may starve writers).

### 3. Dining Philosophers

Five philosophers sit around a table with 5 forks. Each needs 2 forks to eat.

```
        [P0]
       /    \
    fork0  fork4
     /        \
  [P1]      [P4]
     \        /
    fork1  fork3
       \    /
        [P2]---fork2---[P3]
```

**Naive solution** (deadlock-prone):
```
wait(fork[i])
wait(fork[(i+1)%5])
eat()
signal(fork[(i+1)%5])
signal(fork[i])
```

**Deadlock prevention solutions:**
- Allow at most 4 philosophers to sit simultaneously
- Odd philosophers pick left fork first, even pick right first
- Use a mutex to make picking up both forks atomic

---

## Deadlock

### Necessary Conditions (Coffman)

All four must hold simultaneously:

| Condition | Description |
|---|---|
| **Mutual exclusion** | Resource held in non-sharable mode |
| **Hold and wait** | Process holds resources while waiting for more |
| **No preemption** | Resources cannot be forcibly taken |
| **Circular wait** | Circular chain of processes waiting for each other's resources |

### Resource Allocation Graph

```
Process P1 holds R1, requests R2
Process P2 holds R2, requests R1

  P1 ──request──→ R2 ──held──→ P2
   ↑                            │
   └──held── R1 ←─request──────┘

Cycle exists → possible deadlock
(Deadlock if each resource has single instance)
```

### Deadlock Handling

| Approach | Method |
|---|---|
| **Prevention** | Negate one of the four conditions |
| **Avoidance** | Dynamically check if allocation is safe (Banker's algorithm) |
| **Detection** | Allow deadlock, detect cycle, recover |
| **Ignorance** | Ostrich algorithm — pretend it won't happen (used in practice) |

### Banker's Algorithm (Avoidance)

Data structures for $n$ processes, $m$ resource types:
- `Available[m]`: available instances of each type
- `Max[n][m]`: maximum demand of each process
- `Allocation[n][m]`: currently allocated
- `Need[n][m]`: remaining need = Max - Allocation

**Safety Check:**
```
Work = Available
Finish[i] = false for all i

Find i where Finish[i]==false and Need[i] ≤ Work
  Work = Work + Allocation[i]
  Finish[i] = true
Repeat until all finished (safe) or none found (unsafe)
```

**Worked Example:**

| Process | Allocation (A B C) | Max (A B C) | Need (A B C) |
|---|---|---|---|
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

Available: (3, 3, 2)

Safe sequence: P1 → P3 → P4 → P2 → P0

Verification:
```
Work=(3,3,2) → P1: Need(1,2,2)≤(3,3,2)✓ → Work=(5,3,2)
             → P3: Need(0,1,1)≤(5,3,2)✓ → Work=(7,4,3)
             → P4: Need(4,3,1)≤(7,4,3)✓ → Work=(7,4,5)
             → P2: Need(6,0,0)≤(7,4,5)✓ → Work=(10,4,7)
             → P0: Need(7,4,3)≤(10,4,7)✓ → Work=(10,5,7)
All finished → System is in SAFE state.
```
