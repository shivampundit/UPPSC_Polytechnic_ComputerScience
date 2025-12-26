# Tables Summary

## Scheduling Algorithms
| Algorithm | Preemptive | Pros | Cons | Best For |
|-----------|------------|------|------|----------|
| FCFS | No | Simple | Convoy effect | Batch jobs |
| SJF | Optional (SRTF) | Optimal avg waiting | Needs burst estimates; starvation | Short jobs |
| Priority | Optional | Flexible | Starvation (fix: aging) | Mixed workloads |
| Round Robin | Yes | Responsive | Context switch overhead | Interactive |
| MLFQ | Yes | Adaptive | Complex tuning | Mixed/desktop |

## Real-Time Scheduling
| Algorithm | Type | Guarantee |
|-----------|------|-----------|
| RM | Fixed priority | Schedulable if ∑(Ci/Ti) ≤ n(2^(1/n)−1) |
| EDF | Dynamic priority | Optimal on single CPU if ∑(Ci/Ti) ≤ 1 |

## Page Replacement
| Algorithm | Info Needed | Pros | Cons |
|-----------|-------------|------|------|
| FIFO | Age | Simple | Belady’s anomaly |
| LRU | Recent usage | Good approx | Tracking overhead |
| Optimal | Future | Theoretical best | Not implementable |
| Clock | Ref bit | Efficient approx | Needs hardware bits |

## Memory Management
| Method | Fragmentation | Notes |
|--------|--------------|-------|
| Paging | Internal (last page) | Fixed-size frames/pages |
| Segmentation | External | Logical units; base+limit |
| Combined | Both possible | Flexibility, protection |

## File Allocation Methods
| Method | Random Access | Pros | Cons |
|--------|--------------|------|------|
| Contiguous | Fast | Simple, fast sequential | External frag, resize hard |
| Linked | Slow | No external frag | Poor random access |
| Indexed | Fast | Good random access | Index overhead |

## Disk Scheduling
| Algorithm | Movement | Notes |
|----------|----------|------|
| FCFS | Arrival order | Simple, fair |
| SSTF | Shortest seek | Good average time | Starvation possible |
| SCAN | Elevator | Sweeps back and forth |
| C-SCAN | Circular | Uniform wait |

## Kernel Architecture
| Type | Characteristics | Examples |
|------|----------------|---------|
| Monolithic | All services in kernel | Linux (traditional), older UNIX |
| Microkernel | Minimal kernel; user-space services | Minix, QNX |
| Hybrid | Mix of both | Windows, macOS |

## IPC Mechanisms
| Mechanism | Direction | Use Case |
|----------|-----------|---------|
| Pipes | Uni/bi | Simple stream communication |
| Message Queues | Uni/bi | Structured messaging |
| Shared Memory | Bi | High throughput, low latency |
| Semaphores | N/A | Synchronization |

## UNIX/Linux Command Groups
| Task | Commands |
|------|----------|
| Inspect files | ls, stat, file |
| Search text | grep, sed, awk |
| Processes | ps, top, kill, nice |
| Network | ip, ss/netstat, ping |
| Storage | df, du, mount, umount |
