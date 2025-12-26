# At a Glance

Scheduling Metrics
- Waiting = turnaround − burst; Response = first CPU start − arrival; Throughput = completed/time.
- RR: small quantum → responsive but overhead; large quantum → FCFS-like.

Deadlock Essentials
- Coffman: mutual exclusion, hold-and-wait, no preemption, circular wait.
- Avoidance: Banker’s; Prevention: break one condition; Detection: wait-for graph.

Memory Clarity
- Paging: fixed-size frames/pages; eliminates external fragmentation.
- Segmentation: variable-size logical units; suffers external fragmentation.
- TLB: caches translations; huge pages reduce misses.

Kernel & Virtualization
- Monolithic vs Microkernel vs Hybrid; loadable modules add features at runtime.
- Type-1 hypervisor on bare metal; containers use namespaces + cgroups.

Filesystem & I/O
- Journaling improves crash recovery; inodes hold metadata, names are in directories.
- DMA enables device↔memory transfers without CPU; zero-copy APIs reduce overhead.

UNIX Quick Commands
- Inspect: `ls -l`, `stat` | Processes: `ps aux`, `top` | Network: `ip a`, `ss -tulpn`
- Files: `grep`, `sed`, `awk` | Permissions: `chmod`, `chown` | Archive: `tar`, `gzip`

Security & Access
- Least privilege; SELinux/AppArmor confine processes; `sudo` for elevation.
