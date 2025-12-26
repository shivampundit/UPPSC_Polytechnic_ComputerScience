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

11) Journaling file systems (e.g., ext4) improve reliability by:
A. Eliminating metadata
B. Recording intent before committing changes to disk
C. Disabling caching
D. Using only RAM
Answer: B
Explanation: Journals ensure recoverability after crashes.

12) `fsync()` ensures:
A. Data is cached only
B. Dirty buffers for a file are flushed to disk
C. File is closed
D. Permission change only
Answer: B
Explanation: fsync persists data to storage for durability.

13) I/O scheduler purpose:
A. Adjust CPU frequency
B. Order disk requests to improve throughput and latency
C. Create processes
D. Manage permissions
Answer: B
Explanation: Schedulers (CFQ, noop, deadline) optimize disk access patterns.

14) DMA (Direct Memory Access) allows devices to:
A. Use CPU for every byte transfer
B. Transfer data to/from memory without CPU intervention
C. Only read from disks
D. Only write to disks
Answer: B
Explanation: DMA reduces CPU overhead on I/O.

15) `inodes` store:
A. File name and data
B. Metadata (size, permissions, timestamps) and pointers to data blocks
C. Network addresses
D. Only file owner
Answer: B
Explanation: Filenames are stored in directory entries; inode holds metadata.

16) Btrfs/XFS features include:
A. No journaling
B. Checksums, snapshots (Btrfs), scalability (XFS)
C. Only FAT32 compatibility
D. Tape-only support
Answer: B
Explanation: Modern filesystems enable integrity and advanced management.

17) Hot-plugging devices uses:
A. Static configuration only
B. udev rules to manage dynamic device events
C. Manual kernel rebuild
D. BIOS-only setup
Answer: B
Explanation: udev dynamically creates device nodes and triggers actions.

18) Soft block vs soft inode limit refers to:
A. Process priority
B. User quotas on blocks/inodes with grace periods
C. CPU usage caps
D. Network bandwidth limits
Answer: B
Explanation: Quotas control per-user resource usage in filesystems.

19) Hard disk seek time is:
A. Time to rotate the platter only
B. Time to move the head to the correct track
C. Time to transfer data only
D. Irrelevant
Answer: B
Explanation: Seek positions the head; rotational latency follows.

20) Mounting a filesystem means:
A. Formatting disk
B. Attaching filesystem to directory tree at a mount point
C. Deleting files
D. Copying data
Answer: B
Explanation: Mount integrates filesystem into the global namespace.
