# Quick Revision Notes: Operating Systems

## 1. OS Fundamentals & Structure

### What is an Operating System?
**Definition:** Software that manages hardware and provides services to applications.

### Key Functions
1. **Resource Management:** CPU, memory, I/O devices, files
2. **Process Management:** Creation, scheduling, termination, synchronization
3. **Memory Management:** Allocation, paging, segmentation, virtual memory
4. **File System Management:** Organization, access control, operations
5. **I/O Management:** Device drivers, buffering, scheduling
6. **Security & Protection:** User authentication, access control

### OS Types
| Type | Description | Examples |
|------|-------------|----------|
| **Batch** | Jobs executed in batches, no interaction | Early mainframes |
| **Time-Sharing** | Multiple users, CPU time sliced | Unix, Linux |
| **Real-Time** | Strict timing constraints (hard/soft) | Embedded systems, RTOS |
| **Distributed** | Multiple machines, appear as one | Google File System, Hadoop |
| **Network** | Machines connected, independent | Client-server systems |
| **Mobile** | Battery-conscious, touch interface | Android, iOS |
| **Embedded** | Specialized, resource-constrained | IoT devices, automotive |

### OS Structures

#### 1. Monolithic
- **All OS services in single kernel space**
- **Pros:** Fast (no mode switches), simple
- **Cons:** Large, hard to maintain, one bug crashes system
- **Example:** Early Unix, MS-DOS

#### 2. Layered
- **Hierarchy of layers** (Layer N uses services of Layer N-1)
- **Pros:** Modularity, easy debugging
- **Cons:** Performance overhead, rigid structure
- **Example:** THE OS

#### 3. Microkernel
- **Minimal kernel** (IPC, scheduling, basic memory)
- **Services in user space** (file system, device drivers)
- **Pros:** Reliable (service crash doesn't crash kernel), secure, extensible
- **Cons:** Performance overhead (frequent mode switches)
- **Example:** Mach, QNX, MINIX

#### Comparison
| Property | Monolithic | Microkernel |
|----------|------------|-------------|
| **Size** | Large | Small |
| **Performance** | Fast | Slower (mode switches) |
| **Reliability** | Low (single failure point) | High (isolated services) |
| **Maintenance** | Hard | Easier |

---

## 2. System Calls & Programs

### System Call Mechanism
- **Interface** between user programs and OS services
- **Mode switch:** User mode → Kernel mode (via trap/interrupt)
- **Steps:**
  1. User program invokes library function
  2. Library function loads system call number, arguments into registers
  3. Executes trap instruction
  4. OS kernel handles system call
  5. Returns to user mode

### System Call Categories
| Category | Examples |
|----------|----------|
| **Process Control** | `fork()`, `exec()`, `exit()`, `wait()` |
| **File Management** | `open()`, `read()`, `write()`, `close()` |
| **Device Management** | ` ioctl()`, device-specific calls |
| **Information Maintenance** | `getpid()`, `time()`, `sleep()` |
| **Communication** | `pipe()`, `shmget()`, `socket()` |
| **Protection** | `chmod()`, `chown()` |

### User Mode vs Kernel Mode
- **User Mode:** Limited access, cannot execute privileged instructions
- **Kernel Mode:** Full access to all hardware, memory
- **Privileged Instructions:** I/O operations, interrupt handling, memory management, halt

---

## 3. Processes & Threads

### Process
**Definition:** Program in execution (code + data + PCB + stack + heap)

### Process States
```
        New
         ↓
   ┌─→ Ready ←──┐
   │     ↓      │
   │  Running   │
   │   ↙   ↘    │
Interrupt  I/O wait
   │    Waiting ┘
   │      ↓
   └─ Terminated
```

### Process Control Block (PCB)
| Field | Description |
|-------|-------------|
| **PID** | Process identifier |
| **State** | New, Ready, Running, Waiting, Terminated |
| **PC** | Program counter (next instruction) |
| **Registers** | CPU register values |
| **Memory limits** | Base, limit registers |
| **Open files** | File descriptor table |
| **Priority** | Scheduling priority |

### Process Creation
- **`fork()`:** Creates child process (copy of parent)
  - Returns 0 in child, child PID in parent
- **: `exec()`:** Replaces process memory with new program
- **Common pattern:** `fork()` + `exec()` to run new program

### Inter-Process Communication (IPC)

| Mechanism | Type | Use Case |
|-----------|------|----------|
| **Shared Memory** | Fast, no kernel | Large data transfer |
| **Message Passing** | Send/receive messages | Network communication |
| **Pipes** | Unidirectional stream | Parent-child communication |
| **Named Pipes (FIFO)** | Named file | Unrelated processes |
| **Sockets** | Network communication | Client-server |
| **Signals** | Asynchronous notification | Process control |
| **Semaphores** | Synchronization primitive | Critical section |

### Threads
**Definition:** Lightweight process, shares address space

### Process vs Thread
| Property | Process | Thread |
|----------|---------|--------|
| **Address Space** | Separate | Shared |
| **Creation Time** | Slow | Fast |
| **Context Switch** | Expensive | Cheap |
| **Communication** | IPC needed | Shared memory |
| **Isolation** | Strong | Weak |

### Thread Models
1. **Many-to-One:** Multiple user threads → 1 kernel thread (blocking system call blocks all)
2. **One-to-One:** Each user thread → 1 kernel thread (overhead, but concurrency)
3. **Many-to-Many:** M user threads → N kernel threads (flexible)

---

## 4. Synchronization & Deadlocks

### Critical Section Problem
**Requirements:**
1. **Mutual Exclusion:** Only one process in CS
2. **Progress:** If no process in CS, one will enter
3. **Bounded Waiting:** No starvation

### Peterson's Solution (2 processes)
```c
int turn;
bool flag[2] = {false, false};

Process P0:
  flag[0] = true;
  turn = 1;
  while (flag[1] && turn == 1);  // busy wait
  // Critical Section
  flag[0] = false;
```

### Semaphores
- **Binary Semaphore:** 0 or 1 (mutex)
- **Counting Semaphore:** Can be any non-negative integer

**Operations:**
```c
wait(S): while (S <= 0); S--;  // atomic
signal(S): S++;                 // atomic
```

### Classical Problems

#### Producer-Consumer
```c
semaphore mutex = 1, empty = N, full = 0;

Producer:
  wait(empty);
  wait(mutex);
  // add item to buffer
  signal(mutex);
  signal(full);

Consumer:
  wait(full);
  wait(mutex);
  // remove item from buffer
  signal(mutex);
  signal(empty);
```

#### Readers-Writers
- **First readers-writers:** Readers priority (writers may starve)
- **Second readers-writers:** Writers priority (readers may starve)

#### Dining Philosophers
- **5 philosophers, 5 forks**
- **Deadlock:** All pick left fork simultaneously
- **Solutions:**
  1. At most 4 philosophers eat simultaneously
  2. Odd philosopher picks right fork first
  3. Philosopher picks both forks atomically

### Deadlock
**Four Necessary Conditions (Coffman):**
1. **Mutual Exclusion:** Resources non-shareable
2. **Hold and Wait:** Process holds resources while waiting for more
3. **No Preemption:** Cannot forcibly take resources
4. **Circular Wait:** $P_1 \to P_2 \to ... \to P_n \to P_1$

### Deadlock Handling

| Approach | Strategy | Example |
|----------|----------|---------|
| **Prevention** | Eliminate one of 4 conditions | Resource ordering |
| **Avoidance** | Avoid unsafe states | Banker's algorithm |
| **Detection** | Detect & recover | Wait-for graph, kill process |
| **Ignore** | Assume deadlock won't happen | Ostrich algorithm (Unix/Linux) |

### Banker's Algorithm
- **Safe state:** Allocation sequence exists where all processes finish
- **Algorithm:**
  1. Check if request ≤ available
  2. Pretend allocation
  3. Run safety algorithm (find safe sequence)
  4. If safe, grant; else, deny

**Example:** 5 processes, 3 resource types
- **Allocation, Max, Need, Available matrices**
- **Find safe sequence:** P1 → P3 → P4 → P2 → P0

---

## 5. CPU Scheduling

### Scheduling Criteria
| Criterion | Goal |
|-----------|------|
| **CPU Utilization** | Keep CPU busy (40-90%) |
| **Throughput** | Processes completed per time unit (maximize) |
| **Turnaround Time** | Submission to completion (minimize) |
| **Waiting Time** | Time in ready queue (minimize) |
| **Response Time** | Request to first response (minimize) |

### Scheduling Algorithms

| Algorithm | Type | Selection | Pros | Cons |
|-----------|------|-----------|------|------|
| **FCFS** | Non-preemptive | First come | Simple, fair | Convoy effect |
| **SJF** | Non-preemptive | Shortest burst | Optimal avg waiting time | Starvation, need burst prediction |
| **SRTF** | Preemptive | Shortest remaining | Better than SJF | More overhead |
| **Priority** | Both | Highest priority | Flexible | Starvation (use aging) |
| **Round Robin** | Preemptive | FCFS + time quantum | Fair, no starvation | High context switch if quantum small |
| **Multilevel Queue** | Preemptive | Priority queues | Different policies per queue | Inflexible |
| **MLFQ** | Preemptive | Priority + feedback | Adaptive, prevents starvation | Complex |

### Round Robin Time Quantum
- **Small quantum:** More responsive, high overhead (context switches)
- **Large quantum:** Less overhead, approaches FCFS
- **Typical:** 10-100 ms

### Multilevel Feedback Queue (MLFQ)
- **Multiple queues** with different priorities
- **New processes → highest priority queue**
- **If process uses full quantum:** Demote to lower priority
- **If process yields before quantum:** Stays at same priority (or promoted)
- **Prevents starvation:** Gradually boost priority of starved processes

---

## 6. Memory Management

### Memory Management Functions
1. **Allocation:** Assign memory to processes
2. **Protection:** Prevent unauthorized access
3. **Relocation:** Load process at any memory location
4. **Sharing:** Allow multiple processes to share memory

### Partitioning

#### Fixed Partitioning
- **Memory divided into fixed-size partitions**
- **Internal fragmentation:** Partition larger than process

#### Variable Partitioning
- **Partition size = process size**
- **External fragmentation:** Free memory scattered (cannot satisfy request)
- **Compaction:** Relocate processes to create contiguous freespace (expensive)

### Allocation Strategies
| Strategy | Selects | Pros | Cons |
|----------|---------|------|------|
| **First Fit** | First large enough hole | Fast | Fragmentation at beginning |
| **Best Fit** | Smallest sufficient hole | Less wasted space | Slow (search all), tiny holes |
| **Worst Fit** | Largest hole | Large remaining holes | Slow, wastes large holes |

### Paging
- **Fixed-size blocks:** Pages (logical) → Frames (physical)
- **Page Table:** Maps page number to frame number
- **Address Translation:**
  ```
  Logical Address = Page Number | Offset
  Physical Address = Frame Number | Offset
  ```
- **Advantages:** No external fragmentation, easy allocation
- **Disadvantages:** Internal fragmentation (last page), page table overhead

### Translation Lookaside Buffer (TLB)
- **Cache for page table entries**
- **Effective Access Time (EAT):**
  ```
  EAT = (TLB hit rate × TLB access time) + 
        (TLB miss rate × (TLB access + Memory access + Memory access))
  ```
- **Example:** TLB hit = 80%, TLB time = 20ns, Memory time = 100ns
  ```
  EAT = 0.8×20 + 0.2×(20+100+100) = 16 + 44 = 60ns
  ```

### Virtual Memory
- **Process size > physical memory**
- **Demand Paging:** Load pages only when needed (page fault)
- **Page Replacement:** Select victim page when memory full

### Page Replacement Algorithms

| Algorithm | Selection | Performance | Implementation |
|-----------|-----------|-------------|----------------|
| **FIFO** | Oldest page | Poor (Belady's anomaly) | Simple (queue) |
| **Optimal (OPT)** | Farthest future use | Best (theoretical) | Impossible (needs future knowledge) |
| **LRU** | Least recently used | Good | Expensive (stack/counter) |
| **Clock (Second Chance)** | FIFO + reference bit | Good approximation | Moderate (circular list) |

**Belady's Anomaly:** More frames → More page faults (occurs with FIFO, not with LRU/OPT)

### Thrashing
- **Excessive paging:** More time paging than executing
- **Cause:** Too many processes, insufficient frames per process
- **Solution:** Reduce multiprogramming degree, increase memory, use working set model

---

## 7. File & I/O Management

### File Attributes
- Name, Type, Location, Size, Protection, Time stamps (creation, modification, access)

### File Operations
- Create, Open, Read, Write, Seek, Delete, Truncate, Append, Rename, Close

### Directory Structures
| Structure | Description | Search | Deletion |
|-----------|-------------|--------|----------|
| **Single-Level** | One directory for all files | Fast | Simple |
| **Two-Level** | Per-user directories | Fast | Simple |
| **Tree** | Hierarchical (current +absolute path) | Slower | Complex |
| **Acyclic Graph** | Shared files (links) | Complex | Dangling pointers |

### File Allocation Methods

| Method | Description | Pros | Cons |
|--------|-------------|------|------|
| **Contiguous** | Consecutive blocks | Fast access (sequential/random) | External fragmentation, hard to grow |
| **Linked** | Each block points to next | No fragmentation, easy growth | Slow random access, pointer overhead |
| **Indexed** | Index block contains pointers | Fast random access, no fragmentation | Index block overhead, max file size |

### Unix i-node (Indexed Allocation)
```
Direct blocks: 12 pointers → Data blocks
Single indirect: 1 pointer → Block of pointers → Data blocks
Double indirect: 1 pointer → Block → Block of pointers → Data
Triple indirect: 1 pointer → Block → Block → Block of pointers → Data
```
**Max file size:** Depends on block size and pointer levels

### Free Space Management
1. **Bit Vector:** 1 bit per block (0=free, 1=allocated)
2. **Linked List:** Free blocks linked together
3. **Grouping:** Store pointers to free blocks in first free block
4. **Counting:** Store start address + count of contiguous free blocks

### Disk Scheduling

| Algorithm | Description | Performance |
|-----------|-------------|-------------|
| **FCFS** | Service in order | Fair, but high seek time |
| **SSTF** | Shortest seek time first | Lower seek time, starvation possible |
| **SCAN** | Elevator algorithm (sweep one direction, then reverse) | Fair, moderate seek time |
| **C-SCAN** | Scan one direction, jump back to start | More uniform wait time |
| **LOOK** | Like SCAN but reverse when no more requests ahead | Better than SCAN |
| **C-LOOK** | Like C-SCAN but jump only to first request | Better than C-SCAN |

**Example:** Request queue [98, 183, 37, 122, 14, 124, 65, 67], Head at 53, direction right
- **SSTF:** 53 → 65 → 67 → 37 → 14 → 98 → 122 → 124 → 183
- **SCAN:** 53 → 65 → 67 → 98 → 122 → 124 → 183 → (reverse) → 37 → 14

---

## 8. Linux System

### Linux Architecture
```
User Applications
─────────────────
System Libraries (glibc)
─────────────────
System Call Interface
─────────────────
Kernel (Process, Memory, File, Device Management)
─────────────────
Hardware
```

### Essential Linux Commands

#### File Management
```bash
ls -la          # List files with details
cd /path        # Change directory
pwd             # Print working directory
cp src dst      # Copy
mv old new      # Move/rename
rm file         # Remove
mkdir dir       # Make directory
rmdir dir       # Remove empty directory
chmod 755 file  # Change permissions
chown user file # Change owner
```

#### Process Management
```bash
ps aux          # List processes
top             # Real-time process monitor
kill -9 PID     # Kill process
nice            # Set priority
bg/fg           # Background/foreground
```

#### System Info
```bash
uname -a        # Kernel version
df -h           # Disk usage
free -h         # Memory usage
uptime          # System uptime
```

### File Permissions
```
rwx rwx rwx  (owner group others)
421 421 421  (r=4, w=2, x=1)
Example: chmod 755 file → rwxr-xr-x
```

### Linux Scheduling: CFS (Completely Fair Scheduler)
- **Red-black tree** of runnable processes (ordered by virtual runtime)
- **Virtual runtime:** Actual runtime / priority weight
- **Pick:** Leftmost node (minimum virtual runtime)
- **Fair:** All processes get proportional CPU time

---

## Quick Reference Formulas

### Effective Access Time (Paging)
```
EAT = Hit rate × TLB time + Miss rate × (TLB time + 2 × Memory time)
```

### Turnaround, Waiting, Response Times
```
Turnaround Time = Completion Time - Arrival Time
Waiting Time = Turnaround Time - Burst Time
Response Time = First CPU Time - Arrival Time
```

### Disk Seek Time
```
Total Seek Distance = Sum of |current_track - requested_track|
```

---

## Exam Tips
- ✅ **Process vs Thread:** Know the comparison table cold
- ✅ **Deadlock:** Four conditions + Banker's algorithm (practice with numbers)
- ✅ **Scheduling:** Calculate turnaround/waiting times, draw Gantt charts
- ✅ **Paging:** Calculate EAT with TLB hit rates
- ✅ **Page Replacement:** FIFO can have Belady's anomaly, LRU/OPT don't
- ✅ **Disk Scheduling:** SCAN is elevator, SSTF can starve, calculate seek distances
- ✅ **i-node:** Know direct, single/double/triple indirect structure
- ✅ **Linux commands:** Memorize common commands, file permissions (chmod)

---

**Key Takeaway:** Operating System = **Resource Manager + Abstract Machine**
- Manages: CPU (scheduling), Memory (paging), I/O (drivers), Files (FS)
- Provides: Process abstraction, virtual memory, file system, protection
