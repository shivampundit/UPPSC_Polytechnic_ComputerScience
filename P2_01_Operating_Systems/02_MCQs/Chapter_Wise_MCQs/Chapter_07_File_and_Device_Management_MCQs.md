# Operating Systems – Chapter 07: File and Device Management (MCQs)

1) Which is NOT a file allocation method?
A. Contiguous
B. Linked
C. Indexed
D. Fragmented-only
Answer: D
Explanation: Fragmentation is an issue, not an allocation method.

2) Which directory structure allows the same file to appear in multiple directories?
A. Single-level
B. Two-level
C. Acyclic graph
D. Linear list
Answer: C
Explanation: Acyclic graph supports shared subtrees and links.

3) Which disk scheduling algorithm minimizes seek time by sweeping across tracks?
A. FCFS
B. SSTF
C. SCAN (Elevator)
D. FIFO
Answer: C
Explanation: SCAN moves back and forth like an elevator.

4) Spooling is used to:
A. Speed up CPU execution
B. Buffer device output like printing to permit overlapping operations
C. Encrypt files
D. Allocate memory
Answer: B
Explanation: Spooling decouples producer/consumer with disk-buffered I/O.

5) A file’s metadata is stored in UNIX:
A. Superblock
B. inode
C. PCB
D. Boot block
Answer: B
Explanation: inode contains owner, permissions, size, pointers etc.

6) Journaling in file systems helps with:
A. Increasing network speed
B. Crash recovery by logging changes before applying them
C. Removing all fragmentation
D. Disabling caching
Answer: B
Explanation: Journals ensure consistency after failures.

7) Device drivers operate primarily in:
A. User space
B. Kernel space
C. Hypervisor space
D. Firmware only
Answer: B
Explanation: Drivers handle privileged hardware interactions.

8) Which is TRUE for SSDs vs HDDs in scheduling?
A. SSDs require complex seek optimization
B. SSDs have negligible seek time; scheduling is less critical
C. HDDs have no mechanical delays
D. SSDs cannot be scheduled
Answer: B
Explanation: SSDs access is near-random; seek latency is negligible.

9) Which improves disk throughput by grouping adjacent blocks?
A. Fragmentation
B. Block clustering
C. Randomizing writes only
D. Reducing queue length only
Answer: B
Explanation: Clustering reduces head movement on HDDs.

10) Hard links vs soft links:
A. Soft links point to inode; hard links store path
B. Hard links point to inode; soft links store path
C. Both store inode numbers only
D. Both store absolute paths only
Answer: B
Explanation: Hard links share inode; soft links are path references.
