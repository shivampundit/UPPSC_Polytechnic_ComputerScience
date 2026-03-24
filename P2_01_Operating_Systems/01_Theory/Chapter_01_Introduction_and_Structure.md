# Chapter 1: Introduction and OS Structure

## Operating System Definition

An operating system is system software that manages hardware and software resources, provides common services for applications, and acts as an intermediary between users and hardware.

### OS Functions

| Function | Description |
|---|---|
| **Process management** | Create, schedule, terminate processes; synchronization |
| **Memory management** | Allocate/deallocate memory; virtual memory |
| **File management** | Create, delete, read, write files; directory management |
| **Device management** | Manage I/O devices via drivers |
| **Security** | User authentication, access control, protection |
| **User interface** | CLI, GUI, batch interface |

### OS Services

| Service | Example |
|---|---|
| Program execution | Load and run programs |
| I/O operations | Read/write to devices |
| File system manipulation | Create, delete, search files |
| Communication | IPC between processes (shared memory, message passing) |
| Error detection | Hardware/software error handling |
| Resource allocation | CPU, memory, I/O scheduling |
| Accounting | Track resource usage |
| Protection and security | Control access to resources |

---

## Types of Operating Systems

| Type | Description | Example |
|---|---|---|
| **Batch** | Jobs collected and processed sequentially without interaction | Early mainframes |
| **Multiprogramming** | Multiple jobs in memory; CPU switches when one waits for I/O | IBM OS/360 |
| **Multitasking (Time-sharing)** | CPU time shared among users/processes via time slices | Unix, Linux |
| **Real-time (RTOS)** | Strict timing deadlines; hard (must meet) vs. soft (should meet) | VxWorks, FreeRTOS |
| **Distributed** | Multiple machines appear as single system | LOCUS, Amoeba |
| **Network** | Each machine independent; shares resources over network | Windows Server, NFS |
| **Embedded** | Specialized for specific devices | Android, iOS, embedded Linux |
| **Mobile** | Designed for smartphones/tablets | Android, iOS |

---

## Operating System Structure

### Simple (Monolithic) Structure

All OS services run in a single large kernel in kernel mode.

```
┌────────────────────────────────┐
│         User Programs          │  User mode
├────────────────────────────────┤
│                                │
│     Monolithic Kernel          │  Kernel mode
│  (process, memory, file,       │
│   device, network management)  │
│                                │
├────────────────────────────────┤
│         Hardware               │
└────────────────────────────────┘
```

| Pros | Cons |
|---|---|
| Fast (no context switching between components) | Difficult to maintain and extend |
| Efficient communication between components | One bug can crash entire system |

### Layered Structure

OS organized as a hierarchy of layers; each layer uses only the layer below it.

```
Layer N:   User programs
Layer N-1: User interface
  ...
Layer 2:   Memory management
Layer 1:   Process scheduling
Layer 0:   Hardware
```

| Pros | Cons |
|---|---|
| Modularity, easier debugging | Difficult to define layers properly |
| Each layer independently testable | Performance overhead from layer traversal |

### Microkernel

Minimal kernel handles only: IPC, basic scheduling, memory management. All other services run as user-space processes.

```
┌───────────┬───────────┬───────────┐
│ File      │ Network   │ Device    │  User mode
│ Server    │ Server    │ Driver    │  (servers)
├───────────┴───────────┴───────────┤
│        Microkernel                 │  Kernel mode
│  (IPC, scheduling, basic memory)   │
├────────────────────────────────────┤
│           Hardware                 │
└────────────────────────────────────┘
```

| Pros | Cons |
|---|---|
| Reliable (crash of server doesn't crash kernel) | Performance overhead from IPC |
| Extensible, portable | More complex design |
| Example: Minix, QNX, L4 | |

### Monolithic vs. Microkernel

| Feature | Monolithic | Microkernel |
|---|---|---|
| Kernel size | Large | Small |
| Services in kernel | All | Only IPC, scheduling, memory |
| Performance | Faster (direct calls) | Slower (IPC overhead) |
| Reliability | One bug crashes all | Isolated failures |
| Examples | Linux, Windows NT (hybrid) | Minix, QNX, L4 |

### Reentrant Kernels

A reentrant kernel allows multiple processes to execute kernel code simultaneously (different paths). Critical sections are protected by locking. Linux kernel is reentrant — multiple system calls can be in progress concurrently.

### System Components

| Component | Function |
|---|---|
| **Process manager** | Create, terminate, schedule, synchronize processes |
| **Memory manager** | Allocate/deallocate, virtual memory, paging |
| **File system** | Organize, store, retrieve files |
| **I/O system** | Buffer management, device drivers, interrupt handling |
| **Network manager** | Protocol stack, socket management |
| **Protection system** | Access control, user authentication |
