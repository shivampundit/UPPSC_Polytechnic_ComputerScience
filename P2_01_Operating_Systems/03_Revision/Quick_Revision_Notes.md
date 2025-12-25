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
