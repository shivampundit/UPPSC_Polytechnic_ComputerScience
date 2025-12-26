# Chapter 04: Process Synchronization

## 1. Introduction to Process Synchronization
Process synchronization is a fundamental concept in operating systems, ensuring that multiple processes or threads can operate concurrently without interfering with each other or corrupting shared data. It is especially important in systems with shared resources, such as memory, files, or devices.

### Why Synchronization is Needed
- **Race Condition:** Occurs when multiple processes access and manipulate shared data concurrently, and the outcome depends on the order of execution.
- **Data Consistency:** Synchronization ensures that only one process at a time can access critical data, maintaining consistency.
- **Cooperation and Competition:** Processes may need to cooperate (share data) or compete (exclusive access) for resources.

## 2. The Critical Section Problem
A **critical section** is a segment of code where a process accesses shared resources. The main challenge is to design a protocol that ensures:
- No two processes are in their critical sections at the same time (mutual exclusion).
- If no process is in the critical section, any process that requests entry is allowed to enter (progress).
- After a process requests entry, there is a bound on the number of times other processes can enter before it does (bounded waiting).

### Example: Critical Section Problem
Suppose two processes, P1 and P2, want to update a shared variable `counter`:
```c
// P1
counter = counter + 1;

// P2
counter = counter + 1;
```
If both execute simultaneously, the final value may be incorrect due to a race condition.

### Software Solutions
- **Peterson’s Algorithm:**
  - For two processes. Uses two shared variables: `flag[2]` and `turn`.
  - Ensures mutual exclusion, progress, and bounded waiting.
  - Example code:
    ```c
    // For process Pi (i = 0 or 1)
    flag[i] = true;
    turn = j;
    while (flag[j] && turn == j);
    // critical section
    flag[i] = false;
    ```
- **Bakery Algorithm:**
  - For n processes. Each process takes a number (like a bakery ticket) and waits for its turn.

## 3. Synchronization Hardware
Modern CPUs provide atomic instructions to help implement synchronization efficiently:
- **Test-and-Set:**
  - Atomically sets a variable and returns its old value.
  - Used to implement simple locks (spinlocks).
  - Example:
    ```c
    boolean TestAndSet(boolean *target) {
      boolean rv = *target;
      *target = true;
      return rv;
    }
    ```
- **Compare-and-Swap (CAS):**
  - Compares the contents of a memory location to a given value and, if they are the same, modifies the memory location to a new value.
  - Example:
    ```c
    int CompareAndSwap(int *value, int expected, int new_value) {
      int temp = *value;
      if (*value == expected) *value = new_value;
      return temp;
    }
    ```
- **Exchange Instruction:**
  - Swaps the contents of a register and a memory location atomically.

### Hardware Solution Example: Spinlocks
A spinlock is a lock where a process repeatedly checks if the lock is available, spinning in a loop. Efficient for short critical sections but wastes CPU cycles if held for long.

## 4. Semaphores, Mutexes, and Monitors

### Semaphores
A **semaphore** is a synchronization tool represented by an integer variable. It is accessed only through two atomic operations:
- `wait(S)` or `P(S)`: Decrements S. If S < 0, the process is blocked.
- `signal(S)` or `V(S)`: Increments S. If S ≤ 0, a blocked process is unblocked.

#### Types of Semaphores
- **Counting Semaphore:** Can take any integer value. Used for managing a resource with a limited number of instances.
- **Binary Semaphore (Mutex):** Takes only 0 or 1. Used for mutual exclusion.

#### Example: Semaphore for Mutual Exclusion
```c
semaphore mutex = 1;

// Process
wait(mutex);
// critical section
signal(mutex);
```

### Mutexes
A **mutex** (mutual exclusion object) is a lock that provides exclusive access to a resource. Only the process that locked the mutex can unlock it. Used for protecting critical sections in multithreaded programs.

### Monitors
A **monitor** is a high-level synchronization construct that encapsulates shared variables, operations, and synchronization. Only one process can be active in a monitor at a time. Monitors use condition variables and operations like `wait()` and `signal()`.

#### Example: Monitor in Pseudocode
```text
monitor Example {
  int shared;
  condition cond;

  procedure update() {
    // ...
    wait(cond);
    // ...
    signal(cond);
  }
}
```

## 5. Classical Synchronization Problems

### Producer-Consumer (Bounded Buffer) Problem
- **Goal:** Synchronize producer (adds items) and consumer (removes items) processes sharing a fixed-size buffer.
- **Semaphore Solution:**
  - Use three semaphores: `empty` (counts empty slots), `full` (counts filled slots), and `mutex` (ensures mutual exclusion).
  - Example code:
    ```c
    semaphore empty = N, full = 0, mutex = 1;
    // Producer
    wait(empty); wait(mutex);
    // add item
    signal(mutex); signal(full);
    // Consumer
    wait(full); wait(mutex);
    // remove item
    signal(mutex); signal(empty);
    ```

### Readers-Writers Problem
- **Goal:** Allow multiple readers or one writer to access shared data.
- **First Readers-Writers Problem:** No reader is kept waiting unless a writer has acquired the resource.
- **Second Readers-Writers Problem:** Once a writer is ready, it performs the write as soon as possible.
- **Semaphore Solution:** Use semaphores to track readers and writers, ensuring correct access.
- **Starvation:** Can occur if readers or writers are continuously favored.

### Dining Philosophers Problem
- **Goal:** Model resource sharing and avoid deadlock/starvation.
- **Solution:** Use semaphores or monitors to ensure that no two adjacent philosophers eat at the same time.
- **Deadlock Avoidance:** Pick up both forks or none; use an arbitrator; limit the number of philosophers at the table.

## 6. Deadlock

### Deadlock Definition
A deadlock is a situation where a set of processes are blocked, each waiting for a resource held by another process in the set.

### Necessary Conditions (Coffman Conditions)
1. **Mutual Exclusion:** At least one resource must be held in a non-sharable mode.
2. **Hold and Wait:** A process is holding at least one resource and waiting to acquire additional resources held by others.
3. **No Preemption:** Resources cannot be forcibly removed from a process.
4. **Circular Wait:** A closed chain of processes exists, each waiting for a resource held by the next process in the chain.

### Deadlock Handling Strategies
- **Prevention:** Ensure at least one Coffman condition cannot hold (e.g., request all resources at once, no hold and wait).
- **Avoidance:** Dynamically examine resource allocation to ensure a safe state (e.g., Banker’s Algorithm).
- **Detection:** Allow deadlocks to occur, then detect and recover (e.g., resource allocation graphs, detection algorithms).
- **Recovery:** Terminate processes or preempt resources to break the deadlock.

#### Example: Banker’s Algorithm
- Used for deadlock avoidance.
- Each process must declare the maximum number of resources it may need.
- The system grants resources only if it leaves the system in a safe state.

#### Resource Allocation Graph
- Nodes represent processes and resources.
- Edges represent allocation and request.
- A cycle in the graph may indicate a deadlock.

## 7. Starvation and Fairness
- **Starvation:** A process waits indefinitely due to scheduling or resource allocation policies.
- **Fairness:** Algorithms should ensure that every process eventually gets a chance to proceed.
- **Aging:** Gradually increase the priority of waiting processes to prevent starvation.

## 8. Synchronization in Modern Systems

## Advanced Topics
- **Memory Models:** Sequential consistency vs relaxed models; acquire/release semantics.
- **Atomic Ops & Barriers:** `atomic_*` primitives, `mfence/sfence/lfence`; avoiding reordering bugs.
- **Lock Contention:** Backoff strategies, queue locks (MCS), split locking, NUMA-aware locking.
- **Transactional Memory:** Hardware/Software TM (HTM/STM) for speculative concurrency.
- **Priority Inversion:** Inheritance and ceiling protocols; real-time constraints.
- **Deadlock Handling:** Detection vs avoidance (Banker’s algorithm) vs prevention strategies.
- **Wait-Free Progress:** Guarantees across threads; starvation-free algorithms.
- **Producer-Consumer:** Bounded buffers with semaphores/condvars; throughput vs latency tradeoffs.
