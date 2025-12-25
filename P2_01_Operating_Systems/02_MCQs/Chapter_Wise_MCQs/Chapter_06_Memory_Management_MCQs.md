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
