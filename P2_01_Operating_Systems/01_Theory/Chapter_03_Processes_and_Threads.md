# Chapter 3: Processes and Threads

## Process Concept

A **process** is a program in execution — it includes the program code, current activity (PC, registers), stack, data section, and heap.

### Process States

```
         ┌──────────┐        ┌───────────┐
  new ──→│  Ready   │───────→│  Running   │──→ terminated
         │ (queue)  │←──────│ (on CPU)   │
         └────┬─────┘ dispatch└─────┬─────┘
              ↑ I/O complete        │ I/O wait
              │                     ↓
         ┌────┴──────────────────────┐
         │       Waiting (Blocked)   │
         └───────────────────────────┘
```

| State | Description |
|---|---|
| **New** | Process being created |
| **Ready** | Waiting to be assigned to CPU |
| **Running** | Instructions being executed |
| **Waiting (Blocked)** | Waiting for an event (I/O, signal) |
| **Terminated** | Process finished execution |

### Process Control Block (PCB)

| Field | Content |
|---|---|
| Process ID (PID) | Unique identifier |
| Process state | Current state (ready, running, etc.) |
| Program counter | Address of next instruction |
| CPU registers | Contents of all registers |
| Memory pointers | Base/limit registers, page table pointer |
| Scheduling info | Priority, scheduling queue pointers |
| I/O status | Open files, allocated devices |
| Accounting | CPU time used, time limits |

### Context Switch

When CPU switches from one process to another:
1. Save state (registers, PC) of current process into its PCB
2. Load state of next process from its PCB
3. Resume execution of next process

Context switch is **overhead** — no useful work during the switch.

---

## Process Creation and Termination

### fork() and exec()

```
Parent process calls fork():
  → Creates child process (copy of parent)
  → fork() returns:
      0 to child process
      child's PID to parent

Child may call exec() to replace its memory with a new program.
Parent calls wait() to collect child's exit status.

Parent (PID 100)
    │
    fork()
    ├──→ Child (PID 101)
    │       exec("/bin/ls")
    wait()
```

---

## Inter-Process Communication (IPC)

### Shared Memory

Processes share a region of memory. Fast (no kernel involvement after setup). Needs synchronization (semaphores, mutexes).

```
Process A ──→ ┌──────────────┐ ←── Process B
              │Shared Memory │
              │  Region      │
              └──────────────┘
```

### Message Passing

Processes communicate through send/receive primitives. Kernel manages message transfer.

| Aspect | Shared Memory | Message Passing |
|---|---|---|
| Speed | Faster (direct access) | Slower (kernel copy) |
| Synchronization | Manual (programmer) | Built-in (send/receive) |
| Ease of use | Complex | Simpler |
| Good for | Large data, tight coupling | Distributed, loose coupling |

### IPC Mechanisms

| Mechanism | Description |
|---|---|
| **Pipe** | Unidirectional byte stream between related processes |
| **Named pipe (FIFO)** | Pipe with name in file system; unrelated processes |
| **Message queue** | Queue of messages in kernel; processes send/receive by type |
| **Shared memory** | Common memory segment (shmget, shmat) |
| **Semaphore** | Synchronization primitive (counting or binary) |
| **Socket** | Network/local communication endpoint (TCP/UDP, Unix domain) |
| **Signal** | Asynchronous notification to a process (SIGKILL, SIGTERM, etc.) |

---

## Threads

A **thread** is the smallest unit of CPU execution within a process. Threads within the same process share code, data, and file descriptors, but each has its own stack, registers, and program counter.

### Process vs. Thread

| Feature | Process | Thread |
|---|---|---|
| Memory | Separate address space | Shared address space |
| Creation cost | High (copy memory) | Low (share memory) |
| Context switch | Expensive | Cheap |
| Communication | IPC (complex) | Shared memory (direct) |
| Crash isolation | One process crash doesn't affect others | Thread crash can crash entire process |

### Thread Models

| Model | Description | Example |
|---|---|---|
| **Many-to-One** | Many user threads mapped to one kernel thread | Green threads (early Java) |
| **One-to-One** | Each user thread maps to a kernel thread | Linux (NPTL), Windows |
| **Many-to-Many** | Many user threads mapped to many kernel threads | Solaris (historical) |

### User-Level vs. Kernel-Level Threads

| Feature | User-Level | Kernel-Level |
|---|---|---|
| Management | Thread library (no kernel) | OS kernel |
| Context switch | Fast (no mode switch) | Slower (kernel involved) |
| Blocking | One thread blocks → all block | Only blocking thread blocked |
| Multiprocessor | Cannot use multiple CPUs | Can run on multiple CPUs |
| Example | POSIX pthreads (user), GNU Pth | Linux NPTL, Windows threads |

### Benefits of Threads

| Benefit | Description |
|---|---|
| Responsiveness | UI thread stays responsive while worker threads process |
| Resource sharing | Threads share process memory — efficient |
| Economy | Thread creation/switching cheaper than processes |
| Scalability | Threads can run on multiple processors/cores |
