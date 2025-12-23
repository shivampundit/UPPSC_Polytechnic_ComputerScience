# MCQs: Overall Database Structure

## Level 1 — Basic
1) A page is the unit of:
	A. Transaction  B. Disk I/O  C. Query  D. Index only
	Answer: B
	Explanation: DBMS reads/writes entire pages (typically 4KB-16KB) to/from disk.

2) Buffer pool stores:
	A. Query results only  B. Cached database pages in memory  C. Transaction log  D. Schema definitions
	Answer: B
	Explanation: Buffer pool caches frequently accessed pages to reduce disk I/O.

3) B+ tree index is used for:
	A. Hashing only  B. Ordered access and range queries  C. No queries  D. Schema design
	Answer: B
	Explanation: B+ tree supports efficient point and range lookups with sorted order.

4) Write-Ahead Logging (WAL) ensures:
	A. No logs  B. Log records written before data changes  C. Data first  D. No durability
	Answer: B
	Explanation: WAL guarantees transaction durability by logging changes before data updates.

5) Dirty page is:
	A. Page with errors  B. Modified page not yet written to disk  C. Clean page  D. Deleted page
	Answer: B
	Explanation: Dirty pages have in-memory changes pending disk flush.

## Level 2 — Intermediate
6) LRU buffer replacement evicts:
	A. Most recently used  B. Least recently used page  C. Random page  D. Largest page
	Answer: B
	Explanation: LRU assumes recently accessed pages will be needed again soon.

7) Clustered index means:
	A. Multiple indexes  B. Data rows stored in index order  C. No ordering  D. Hash only
	Answer: B
	Explanation: Clustered index dictates physical row order (one per table).

8) Non-clustered index contains:
	A. Actual data rows  B. Pointers to data rows  C. No data  D. Only keys
	Answer: B
	Explanation: Non-clustered index stores key+pointer; multiple per table allowed.

9) Extent is:
	A. Single page  B. Group of contiguous pages  C. Table  D. Schema
	Answer: B
	Explanation: Extents (e.g., 64 pages) are allocated together for efficiency.

10) Hash index supports:
	A. Range queries efficiently  B. Exact match lookups only  C. Sorting  D. All queries
	Answer: B
	Explanation: Hash destroys order, making range queries require full scan.

## Level 3 — Advanced
11) B+ tree height for 1 million records with fanout 200 is approximately:
	A. 10 levels  B. 4 levels  C. 100 levels  D. 2 levels
	Answer: B
	Explanation: Height = ceil(log₂₀₀(1,000,000)) ≈ ceil(3.3) = 4 levels from root to leaves.

12) Checkpoint in WAL:
	A. Deletes log  B. Marks consistent state, flushes dirty pages  C. Rolls back  D. No effect
	Answer: B
	Explanation: Checkpoint reduces recovery time by establishing known good state.

13) REDO recovery:
	A. Reverses changes  B. Reapplies committed transaction changes  C. No action  D. Deletes data
	Answer: B
	Explanation: REDO ensures durability by replaying committed transactions.

14) UNDO recovery:
	A. Reapplies committed  B. Rolls back uncommitted transactions  C. Commits all  D. No recovery
	Answer: B
	Explanation: UNDO ensures atomicity by reversing incomplete transactions.

15) Covering index includes:
	A. Only key columns  B. All columns needed by query  C. No columns  D. Primary key only
	Answer: B
	Explanation: Covering index eliminates table access; query satisfied from index alone.

16) Sequential file organization:
	A. Unordered  B. Records sorted by key  C. Random only  D. No structure
	Answer: B
	Explanation: Sequential files maintain sorted order for efficient range access.

17) Heap file organization:
	A. Sorted records  B. Unordered, fast inserts  C. Indexed only  D. Hash-based
	Answer: B
	Explanation: Heap appends new records at end; no ordering maintained.

18) Fanout in B+ tree refers to:
	A. Tree height  B. Number of children per node  C. Leaf count  D. Key size
	Answer: B
	Explanation: High fanout (100-1000) keeps tree shallow, reducing I/O.

19) LSN (Log Sequence Number) identifies:
	A. Table  B. Unique log record  C. Page  D. Transaction only
	Answer: B
	Explanation: LSN orders log records for recovery and consistency.

20) Pages in buffer exceed disk capacity when:
	A. Always  B. Never (buffer << disk)  C. Equal  D. No relation
	Answer: B
	Explanation: Buffer is RAM cache; much smaller than total database on disk.

21) Clock replacement policy uses:
	A. Age counter  B. Reference bit, circular scan  C. Random  D. FIFO only
	Answer: B
	Explanation: Clock approximates LRU with lower overhead via second-chance bit.

22) Transaction log is written:
	A. Randomly  B. Sequentially for fast append  C. Indexed  D. In-memory only
	Answer: B
	Explanation: Sequential writes maximize log throughput.

23) Hashed file organization best for:
	A. Range queries  B. Exact match on hash key  C. Sorting  D. Join operations
	Answer: B
	Explanation: Hash provides O(1) average lookup for equality predicates.

24) Redo-only recovery requires:
	A. Before images  B. After images and no-steal policy  C. No logs  D. Immediate writes
	Answer: B
	Explanation: No-steal keeps dirty pages in buffer until commit, simplifying recovery.

25) Buffer hit ratio of 90% means:
	A. 90% misses  B. 90% of requests served from memory  C. 10% hit  D. No caching
	Answer: B
	Explanation: High hit ratio reduces expensive disk I/O dramatically.
