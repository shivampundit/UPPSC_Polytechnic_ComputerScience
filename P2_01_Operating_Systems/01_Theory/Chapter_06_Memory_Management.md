# Chapter 06: Memory Management

## 1. Introduction to Memory Management
Memory management is a core function of the operating system, responsible for managing the computer’s primary memory (RAM). It ensures efficient allocation, protection, and sharing of memory among multiple processes, maximizing system performance and stability.

### Objectives of Memory Management
- **Relocation:** Move processes in memory as needed.
- **Protection:** Prevent processes from accessing each other’s memory.
- **Sharing:** Allow controlled sharing of memory between processes.
- **Logical Organization:** Organize memory as per program needs (code, data, stack, heap).
- **Physical Organization:** Manage mapping between logical and physical memory.

## 2. Memory Management Strategies

### Single Contiguous Allocation
- Only one process is loaded in memory at a time, along with the OS.
- Simple but inefficient; leads to poor CPU utilization.

### Partitioned Allocation
- **Fixed Partitioning:** Memory divided into fixed-size partitions. Each partition holds one process.
  - **Drawbacks:** Internal fragmentation (unused space within partitions).
- **Variable Partitioning:** Partitions created dynamically to fit process size.
  - **Drawbacks:** External fragmentation (unused space between partitions).

### Paging
- **Concept:** Physical memory divided into fixed-size frames; logical memory divided into pages of the same size.
- **Address Translation:** Uses a page table to map logical pages to physical frames.
- **Advantages:** Eliminates external fragmentation, allows non-contiguous allocation.
- **Disadvantages:** Overhead of page tables, internal fragmentation in last page.
- **Example:**
  - Logical address: (page number, offset)
  - Physical address: (frame number, offset)

### Segmentation
- **Concept:** Memory divided into variable-sized segments based on logical divisions (code, data, stack, heap).
- **Address Translation:** Uses a segment table with base and limit for each segment.
- **Advantages:** Supports modular programming, sharing, and protection.
- **Disadvantages:** External fragmentation.

### Combined Paging and Segmentation
- Some systems use both paging and segmentation for flexibility and efficiency.

## 3. Virtual Memory
Virtual memory allows execution of processes that may not be completely loaded in physical memory. It provides the illusion of a large, continuous memory space.

### Demand Paging
- Pages are loaded into memory only when needed (on demand).
- **Page Fault:** Occurs when a referenced page is not in memory; OS loads it from disk.

### Page Replacement Algorithms
- **FIFO (First-In, First-Out):** Oldest page is replaced first. Simple but can suffer from Belady’s anomaly.
- **LRU (Least Recently Used):** Replaces the page that has not been used for the longest time. Good performance but requires tracking usage.
- **Optimal:** Replaces the page that will not be used for the longest time in the future (theoretical, not implementable in practice).
- **Clock (Second Chance):** Circular buffer with reference bits; gives pages a second chance before replacement.

### Thrashing
- Occurs when the system spends more time swapping pages in and out than executing processes.
- **Causes:** Too many processes, insufficient memory, poor locality of reference.
- **Solutions:** Reduce multiprogramming, use working set model, increase RAM.

## 4. Contiguous and Non-Contiguous Allocation
- **Contiguous Allocation:** Each process occupies a single, continuous block of memory. Simple but leads to fragmentation.
- **Non-Contiguous Allocation:** Process memory is scattered (paging, segmentation), improving flexibility and utilization.

## 5. Fragmentation
- **Internal Fragmentation:** Wasted space within allocated memory blocks (e.g., last page/frame not fully used).
- **External Fragmentation:** Wasted space between allocated blocks (e.g., small holes between partitions).
- **Compaction:** Rearranging memory contents to combine free space and reduce external fragmentation.

## 6. Advanced Topics

### Translation Lookaside Buffer (TLB)
- A small, fast cache that stores recent page table entries to speed up address translation.

### Memory Protection
- **Base and Limit Registers:** Define the legal address space for a process.
- **Segmentation and Paging:** Provide hardware support for protection and isolation.

### Swapping
- Moving entire processes between main memory and disk to free up memory.

### Working Set Model
- Defines the set of pages a process is currently using. Helps in managing thrashing and optimizing memory allocation.

---
## Advanced Topics
- **Page Tables:** Multi-level vs inverted; huge pages; TLB shootdown costs on SMP.
- **NUMA:** Memory locality, interconnects; first-touch allocation; balancing remote vs local access.
- **Allocators:** Slab/slub/slob for kernel objects; buddy system for page allocation.
- **Copy-on-Write:** Fork optimization, shared page management, dirty page tracking.
- **Memory Pressure:** OOM killer heuristics; cgroups memory limits, PSI (Pressure Stall Information).
- **Caching:** Page cache, buffer cache; write-back vs write-through policies.
- **ASLR & Security:** Randomization of address space to mitigate exploitation.
