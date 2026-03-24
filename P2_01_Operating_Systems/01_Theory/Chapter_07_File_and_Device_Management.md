# Chapter 7: File and Device Management

## File System

### File Attributes

| Attribute | Description |
|---|---|
| Name | Human-readable identifier |
| Type | Extension or magic number (e.g., .txt, .exe) |
| Size | Current file size in bytes |
| Location | Pointer to file data on disk |
| Protection | Access permissions (read, write, execute) |
| Timestamps | Creation, modification, last access times |
| Owner | User who owns the file |

### File Operations

Create, Open, Read, Write, Seek (reposition), Close, Delete, Truncate, Append, Rename.

### File Access Methods

| Method | Description | Use |
|---|---|---|
| **Sequential** | Read/write in order from beginning | Tape, log files |
| **Direct (Random)** | Access any record/block directly by position | Database files |
| **Indexed** | Index structure maps keys to record positions | Large databases |

---

## Directory Structure

| Structure | Description | Pros | Cons |
|---|---|---|---|
| **Single-level** | All files in one directory | Simple | Name conflicts, no grouping |
| **Two-level** | One directory per user | Isolates users | No sub-grouping |
| **Tree** | Hierarchical directories | Organized, scalable | No sharing |
| **Acyclic graph** | Tree + shared files (links) | Sharing via hard/soft links | Dangling references |
| **General graph** | Allows cycles | Maximum flexibility | Cycle detection needed for GC |

### Path Names

| Type | Example |
|---|---|
| **Absolute** | /home/user/docs/file.txt |
| **Relative** | docs/file.txt (from /home/user) |

---

## File Allocation Methods

| Method | Description | Pros | Cons |
|---|---|---|---|
| **Contiguous** | File occupies consecutive blocks | Fast sequential and direct access | External fragmentation, need file size at creation |
| **Linked** | Each block has pointer to next | No external fragmentation | Slow random access, pointer overhead |
| **Indexed** | Index block holds pointers to all data blocks | Fast direct access | Index block overhead |

### Indexed Allocation (Unix i-node)

```
i-node
┌────────────────┐
│ Direct block 0  │──→ data block
│ Direct block 1  │──→ data block
│ ... (12 direct) │
│ Single indirect │──→ [index block] ──→ data blocks
│ Double indirect │──→ [index block] ──→ [index blocks] ──→ data blocks
│ Triple indirect │──→ ...
└────────────────┘
```

### Free Space Management

| Method | Description |
|---|---|
| **Bit vector (bitmap)** | One bit per block (1=free, 0=allocated); fast but needs memory |
| **Linked list** | Free blocks linked together; slow traversal |
| **Grouping** | First free block stores addresses of n free blocks |
| **Counting** | Store (start, count) for contiguous free regions |

---

## Device Management

### I/O Software Layers

```
┌──────────────────────────┐
│  User-level I/O software  │  (library calls: printf, scanf)
├──────────────────────────┤
│  Device-independent SW    │  (naming, buffering, caching, spooling)
├──────────────────────────┤
│  Device drivers           │  (translate commands for specific hardware)
├──────────────────────────┤
│  Interrupt handlers       │  (respond to device interrupts)
├──────────────────────────┤
│  Hardware                 │  (physical devices + controllers)
└──────────────────────────┘
```

### I/O Techniques

| Technique | Description | CPU Involvement |
|---|---|---|
| **Programmed I/O** | CPU actively waits for device | Full (polling/busy wait) |
| **Interrupt-driven** | Device interrupts CPU when ready | Less (handles interrupt) |
| **DMA** | DMA controller transfers data directly to memory | Minimal (setup + interrupt at end) |

### Buffering Strategies

| Type | Description |
|---|---|
| **Single buffer** | OS assigns one buffer; device fills while process reads |
| **Double buffer** | Two buffers alternated; one fills while other empties |
| **Circular buffer** | Multiple buffers in ring; producer-consumer pattern |

---

## Disk Scheduling

Goal: minimize seek time (movement of disk arm to correct track).

### Disk Scheduling Algorithms

Given: Current head position = 53, request queue = {98, 183, 37, 122, 14, 124, 65, 67}

| Algorithm | Description | Seek sequence (from 53) | Total Movement |
|---|---|---|---|
| **FCFS** | Serve in arrival order | 98, 183, 37, 122, 14, 124, 65, 67 | 640 |
| **SSTF** | Nearest request first | 65, 67, 37, 14, 98, 122, 124, 183 | 236 |
| **SCAN (Elevator)** | Move in one direction, serve all, reverse | 65, 67, 98, 122, 124, 183, 37, 14 | 332 |
| **C-SCAN** | Like SCAN but only serves in one direction, then jumps back | 65, 67, 98, 122, 124, 183, 14, 37 | 382 |
| **LOOK** | Like SCAN but reverses at last request (doesn't go to end) | 65, 67, 98, 122, 124, 183, 37, 14 | 322 |
| **C-LOOK** | Like C-SCAN but reverses at last request | 65, 67, 98, 122, 124, 183, 14, 37 | 322 |

### SCAN (Elevator) Visualization (moving toward 0 first):

```
  0    14  37  53  65 67  98  122 124  183  199
  |     |   |   ↓   |  |   |    |   |     |    |
  |  ←──|←──|←──|   |  |   |    |   |     |    |  (go to 0 end)
  |     |   |       |  |   |    |   |     |    |
  |     |   |   →→──|──|───|────|───|─────|    |  (reverse toward 199)
```

### Algorithm Comparison

| Algorithm | Starvation | Variance | Best For |
|---|---|---|---|
| FCFS | No | High | Light load |
| SSTF | Yes (far requests) | Low | General use |
| SCAN | No | Medium | Heavy load |
| C-SCAN | No | Low (uniform wait) | Heavy load, fair |
| LOOK/C-LOOK | No | Low | Practical default |
