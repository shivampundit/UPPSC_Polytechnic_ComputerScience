# Operating Systems – Chapter 06: Memory Management (MCQs)

1) Paging avoids:
A. External fragmentation
B. Internal fragmentation
C. Thrashing
D. All fragmentation
Answer: A
Explanation: Paging can suffer internal fragmentation but avoids external.

2) Segmentation groups memory based on:
A. Equal-sized frames
B. Logical units like functions/modules
C. Random chunks
D. Cache lines
Answer: B
Explanation: Segmentation organizes memory into variable-sized logical segments.

3) Which page replacement policy uses the oldest page in memory?
A. LRU
B. FIFO
C. Optimal
D. Clock (Second chance)
Answer: B
Explanation: FIFO evicts the oldest loaded page.

4) Thrashing occurs when:
A. CPU overheats
B. Time spent on paging dominates useful work due to low locality
C. Disk is full
D. Stack overflow
Answer: B
Explanation: Excessive page faults reduce effective CPU utilization.

5) The working set concept aims to:
A. Maximize page faults
B. Keep the set of pages a process actively uses in memory
C. Remove all pages
D. Disable virtual memory
Answer: B
Explanation: Working set stabilizes memory residency for active pages.

6) TLB stands for:
A. Translation Lookaside Buffer
B. Temporary Local Buffer
C. Transfer Link Block
D. Translation Linked Block
Answer: A
Explanation: TLB caches page table translations to speed up address mapping.

7) In demand paging, a page is brought into memory:
A. At program load time
B. Only when referenced
C. Only on I/O
D. Never
Answer: B
Explanation: Demand paging loads pages upon access (page fault).

8) Belady’s anomaly is observed in:
A. FIFO page replacement
B. LRU page replacement
C. Optimal replacement
D. Clock algorithm
Answer: A
Explanation: Increasing frames can increase faults under FIFO.

9) Page table entries typically contain:
A. Physical frame number, valid bit, protection bits
B. CPU frequency
C. Process priority
D. Device ID
Answer: A
Explanation: PTE maps virtual pages with status and access controls.

10) Internal fragmentation occurs when:
A. Process cannot be allocated due to small holes
B. Allocated memory block is larger than requested
C. File system has too many files
D. Cache misses occur
Answer: B
Explanation: Padding within fixed-size blocks causes internal waste.

11) Thrashing occurs when:
A. CPU overheats
B. Excessive paging activity reduces CPU utilization
C. Disk is full
D. File system is fragmented
Answer: B
Explanation: When working set is too large, system spends most time paging.

12) TLB (Translation Lookaside Buffer) improves:
A. Disk throughput
B. Virtual-to-physical address translation speed
C. Process creation
D. File locking
Answer: B
Explanation: TLB caches page table entries for fast translation.

13) Demand paging loads:
A. Entire process into memory at once
B. Pages only when referenced
C. Only code pages
D. Only stack pages
Answer: B
Explanation: Demand paging brings pages on first access (page fault).

14) Copy-on-write is used to:
A. Duplicate entire memory immediately
B. Share pages until modification, then create a private copy
C. Delete shared memory segments
D. Reboot system
Answer: B
Explanation: COW reduces overhead of fork by sharing until write.

15) Page replacement “Clock” algorithm approximates:
A. Optimal
B. LRU using reference bits
C. FIFO only
D. Random
Answer: B
Explanation: Clock uses a circular buffer and reference bits to emulate LRU.

16) Segmentation differs from paging because:
A. Segments are fixed-size blocks
B. Segments are variable-sized logical units
C. Paging uses variable-size blocks
D. Segmentation uses frames only
Answer: B
Explanation: Segmentation reflects logical divisions; paging uses fixed-size pages.

17) Working set model aims to:
A. Minimize CPU time only
B. Keep the set of pages currently used by a process in memory
C. Disable IO
D. Remove all caches
Answer: B
Explanation: Proper working set sizing reduces page faults.

18) External fragmentation occurs when:
A. Free memory is split into small noncontiguous holes
B. Internal padding grows
C. Disk has bad sectors
D. Cache lines misalign
Answer: A
Explanation: Variable-size allocation leads to scattered free spaces.

19) Huge pages (e.g., 2MB) help by:
A. Increasing TLB coverage and reducing misses
B. Slowing IO
C. Reducing CPU speed
D. Eliminating caches
Answer: A
Explanation: Larger pages reduce page table and TLB pressure.

20) Swapping refers to:
A. Exchanging disks
B. Moving entire processes or pages to backing store and back
C. Replacing CPUs
D. Changing priorities
Answer: B
Explanation: Swapping frees RAM by offloading to disk.
