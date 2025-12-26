# Operating Systems – Quick Revision Notes (Ch01–Ch08)

- OS Functions: Resource management (CPU, memory, I/O), process and thread management, file systems, security, and user interface (shell/GUI). Modes: user vs kernel.
- OS Types: Batch, time-sharing, real-time (hard vs soft), distributed, networked; monolithic vs microkernel architecture.
- System Calls: Interface to kernel; categories—process control (fork, exec, wait), file ops (open, read, write, close), device ops (ioctl), info maintenance (stat), communications (pipe, socket).
- Processes & Threads: PCB, states (new, ready, running, waiting, terminated), context switch, IPC (pipes, message queues, shared memory), user-level vs kernel-level threads, models (many-to-one, one-to-one, many-to-many).
- Synchronization: Critical section requirements (mutual exclusion, progress, bounded waiting), busy waiting vs blocking, semaphores (binary/counting), mutexes, monitors, classical problems (producer-consumer, readers-writers, dining philosophers), deadlock conditions (mutual exclusion, hold-and-wait, no preemption, circular wait) and avoidance/prevention.
- CPU Scheduling: FCFS, SJF/SRTF, Priority (preemptive/non), Round-robin (quantum), Multilevel queue vs multilevel feedback queue; metrics—waiting, turnaround, response, throughput; starvation and aging.
- Memory Management: Paging (frames/pages, PTE, TLB), segmentation (logical units), virtual memory (demand paging), page replacement (FIFO, LRU, Optimal, Clock), working set, thrashing, Belady’s anomaly; internal vs external fragmentation.
- File & Device Management: File allocation (contiguous, linked, indexed), directory structures (tree, acyclic graph), disk scheduling (FCFS, SSTF, SCAN), journaling, inodes/superblock; device drivers and spooling; SSD vs HDD considerations.
- UNIX/Linux Commands: Common tools—grep, sed, awk, ls, cp, mv, rm, chmod, chown, ps, kill, wc, head, tail, man, gzip, tar, cd, pwd.

Exam Tips:
- Be ready to compute scheduling metrics from small Gantt charts.
- Know deadlock conditions and at least one avoidance method (Banker’s algorithm conceptually).
- Distinguish paging vs segmentation clearly; recall TLB role.
- Understand differences between monolithic and microkernel architectures with pros/cons.
- Practice UNIX commands with flags (e.g., ps -ef, ls -l, grep -r).

Advanced Quick Notes:
- Kernel Designs: Monolithic (fast, less isolation) vs Microkernel (small kernel, user-space services) vs Hybrid (Windows/macOS). Modular kernels use loadable modules.
- Virtualization: Type-1 (bare-metal) vs Type-2 (hosted). Containers use namespaces + cgroups (process, mount, net, pid). Hypervisor assist: VT-x/AMD-V.
- NUMA & Affinity: Place threads near their memory; use `taskset`/`sched_setaffinity`. First-touch memory allocation impacts locality.
- Syscalls: Overhead from mode switch; VDSO accelerates some time syscalls. Seccomp-BPF filters dangerous syscalls for sandboxing.
- Capabilities: Fine-grained privileges (`CAP_NET_ADMIN`, `CAP_SYS_ADMIN`) instead of full root.
- IPC Performance: Shared memory + ring buffers outperform pipes/sockets for throughput; watch cache coherency.
- Synchronization: Use mutex/RW locks; avoid busy waits except short critical sections (spinlocks). Priority inversion → apply inheritance.
- Scheduling: CFS with vruntime; RT (SCHED_FIFO/RR) for bounded latency; EDF/RM for real-time tasks; aging prevents starvation.
- Memory: Multi-level page tables; TLB shootdowns are costly on SMP; huge pages reduce misses; OOM killer heuristics; page cache buffering.
- Filesystems: Journaling (ordered/writeback), snapshots (Btrfs/ZFS), checksums for integrity; inodes store metadata.
- I/O: DMA and zero-copy (`sendfile`, `splice`) reduce CPU overhead; pick schedulers per device (deadline/BFQ for HDD, noop for SSD).
- Linux Ops: `systemd` units/timers; observability via `perf`, `strace`, eBPF; security via SELinux/AppArmor and `auditd`.
