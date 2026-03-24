# Chapter 6: Memory Management

## Memory Management Functions

| Function | Description |
|---|---|
| **Allocation** | Assign memory to processes |
| **Deallocation** | Free memory when process terminates |
| **Protection** | Prevent processes from accessing each other's memory |
| **Address translation** | Map logical addresses to physical addresses |

---

## Contiguous Memory Allocation

### Fixed Partitioning

Memory divided into fixed-size partitions at boot time.

| Pros | Cons |
|---|---|
| Simple | Internal fragmentation (unused space within partition) |
| Fast allocation | Maximum process size limited by largest partition |

### Variable Partitioning

Partitions created dynamically to match process sizes.

| Pros | Cons |
|---|---|
| No internal fragmentation | External fragmentation (scattered free holes) |
| Better utilization | Need compaction (expensive) |

### Allocation Strategies

| Strategy | Method | Characteristic |
|---|---|---|
| **First Fit** | Allocate first hole that fits | Fast; good overall |
| **Best Fit** | Allocate smallest hole that fits | Least wasted space; creates tiny fragments |
| **Worst Fit** | Allocate largest hole | Leaves largest remnant; poor in practice |
| **Next Fit** | First fit starting from last allocation point | Distributes allocation across memory |

---

## Paging

Divide physical memory into fixed-size **frames** and logical memory into same-size **pages**.

### Address Translation

```
Logical address: [Page Number | Page Offset]
                      │              │
                      ↓              │
              ┌──────────────┐       │
              │  Page Table  │       │
              │  PN → FN     │       │
              └──────┬───────┘       │
                     ↓               │
Physical address: [Frame Number | Offset]
```

**Page size** = Frame size (typically 4 KB)

For logical address space of $2^m$ bytes and page size of $2^n$ bytes:
- Page number = upper $(m-n)$ bits
- Offset = lower $n$ bits

### Page Table

| Page # | Frame # | Valid | Protection |
|---|---|---|---|
| 0 | 5 | 1 | RW |
| 1 | 2 | 1 | R |
| 2 | — | 0 | — |
| 3 | 8 | 1 | RW |

### TLB (Translation Lookaside Buffer)

Hardware cache for page table entries. Speeds up address translation.

```
Logical Address → Check TLB
  TLB Hit  → get frame number directly (fast)
  TLB Miss → consult page table → update TLB
```

**Effective Access Time (EAT):**

$$EAT = h \times (t_{TLB} + t_{mem}) + (1-h) \times (t_{TLB} + 2 \times t_{mem})$$

where $h$ = TLB hit ratio, $t_{TLB}$ = TLB access time, $t_{mem}$ = memory access time.

### Multi-level Paging

For large address spaces, page table itself is paged.

Two-level paging (32-bit address, 4 KB pages):
- Outer page number: 10 bits → 1024 entries
- Inner page number: 10 bits → 1024 entries per inner table
- Offset: 12 bits

---

## Segmentation

Divide logical memory into variable-size **segments** based on logical units (code, stack, data, heap).

| Feature | Paging | Segmentation |
|---|---|---|
| Division | Fixed-size pages | Variable-size logical segments |
| Fragmentation | Internal | External |
| User view | No (transparent) | Yes (matches program structure) |
| Address | (page#, offset) | (segment#, offset) |
| Table | Page table | Segment table (base + limit) |

**Segmentation with Paging:** Each segment is paged (Intel x86 uses this approach).

---

## Virtual Memory

Allows execution of processes that are not completely in memory. Only needed pages are loaded.

### Demand Paging

Pages loaded into memory only when accessed (on demand). If page not in memory → **page fault**.

```
Page Fault Handling:
1. Trap to OS
2. Find page on disk (swap space)
3. Find free frame (or evict one)
4. Load page from disk to frame
5. Update page table
6. Restart instruction
```

### Page Replacement Algorithms

| Algorithm | Description | Optimal? |
|---|---|---|
| **FIFO** | Replace oldest page | No (Belady's anomaly) |
| **Optimal (OPT)** | Replace page not used for longest future time | Yes (theoretical — needs future knowledge) |
| **LRU** | Replace least recently used page | Good approximation of optimal |
| **Clock (Second Chance)** | FIFO with reference bit; skip recently used | Practical LRU approximation |
| **LFU** | Replace least frequently used | May keep old pages |
| **MFU** | Replace most frequently used (newly loaded) | Rarely used |

### FIFO Example (3 frames)

Reference string: 7, 0, 1, 2, 0, 3, 0, 4, 2, 3

```
7: [7, -, -] fault     2: [2, 0, 1→] fault   0: [2, 0, 3] hit     2: [2, 4→, 3→] hit
0: [7, 0, -] fault     0: [2, 0, 1] hit       4: [4, 0, 3] fault   3: [2, 4, 3] hit
1: [7, 0, 1] fault     3: [2, 3, 1→] fault    
                                                Page faults = 6
```

### Belady's Anomaly

With FIFO, increasing frames can sometimes **increase** page faults. Does not occur with LRU or Optimal.

### Thrashing

If a process does not have enough frames, it page-faults constantly → CPU utilization drops → OS admits more processes → worse thrashing.

**Solution:** Working set model — keep in memory the set of pages referenced in the last $\Delta$ time units.
