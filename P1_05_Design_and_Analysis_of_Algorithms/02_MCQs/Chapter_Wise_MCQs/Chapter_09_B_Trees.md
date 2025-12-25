# Chapter 09: B-Trees - MCQs

## Level 1: Basic / Conceptual

**Q1. B-Tree is primarily designed for:**

A. In-memory operations  
B. Disk-based storage systems  
C. Network protocols  
D. Graphics rendering

**Correct Answer:** B  
**Explanation:**  
B-Trees are designed for disk-based systems (databases, file systems). High fanout reduces tree height, minimizing expensive disk I/O operations. Each node fits in a disk block, making reads efficient.  
**Difficulty Level:** Easy

---

**Q2. In a B-Tree of order m, each node except root has at least:**

A. m keys  
B. ⌈m/2⌉ keys  
C. ⌈m/2⌉ - 1 keys  
D. 1 key

**Correct Answer:** C  
**Explanation:**  
B-Tree of order m: each internal node (except root) has at least ⌈m/2⌉ children, thus at least ⌈m/2⌉ - 1 keys. Root has at least 2 children (or is leaf). This ensures tree remains balanced.  
**Difficulty Level:** Easy

---

**Q3. Maximum keys in a B-Tree node of order m:**

A. m  
B. m - 1  
C. 2m  
D. m + 1

**Correct Answer:** B  
**Explanation:**  
Each node has at most m - 1 keys and m children. When node reaches m keys during insertion, it splits. This bound ensures nodes fit in fixed-size disk blocks.  
**Difficulty Level:** Easy

---

**Q4. Height of B-Tree with n keys and minimum degree t is:**

A. O(n)  
B. O(log_t n)  
C. O(n log n)  
D. O(1)

**Correct Answer:** B  
**Explanation:**  
Height h ≤ log_t((n+1)/2). Base of logarithm is t (minimum degree), so large t gives shallow tree. This is why B-Trees excel on disk - few levels means few disk reads.  
**Difficulty Level:** Easy

---

**Q5. When inserting into a full node, B-Tree:**

A. Discards key  
B. Splits node into two  
C. Creates new tree  
D. Rebalances entire tree

**Correct Answer:** B  
**Explanation:**  
Node split: middle key moves to parent, left keys stay in original node, right keys go to new node. If parent full, it also splits. May propagate to root, increasing tree height by 1.  
**Difficulty Level:** Easy

---

**Q6. B-Tree all leaves are at:**

A. Different levels  
B. Same level  
C. Root level  
D. Random levels

**Correct Answer:** B  
**Explanation:**  
B-Trees are perfectly balanced - all leaves at the same depth. This guarantees consistent search time and is maintained through splitting/merging operations. Unlike BST which can be skewed.  
**Difficulty Level:** Easy

---

**Q7. Searching in B-Tree of height h takes:**

A. O(1)  
B. O(h)  
C. O(n)  
D. O(h log h)

**Correct Answer:** B  
**Explanation:**  
Search traverses from root to leaf, visiting O(h) nodes. Within each node, linear or binary search finds child pointer. For disk-based: O(h) I/O operations, each fetching one disk block.  
**Difficulty Level:** Easy

---

**Q8. B+ Trees differ from B-Trees in that:**

A. Data only in leaves  
B. Leaves are linked  
C. Better for range queries  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
B+ Tree variant: internal nodes have only keys (no data), all data in leaves, leaves are linked. Advantages: larger fanout (more keys per node), efficient range scans, sequential access. Used in most databases.  
**Difficulty Level:** Easy

---

**Q9. Deleting from B-Tree may require:**

A. Only key removal  
B. Borrowing from sibling  
C. Merging with sibling  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Simple case: remove key from leaf with enough keys. Underflow: borrow from sibling (if rich) or merge with sibling (if poor). Merge may propagate up tree. Complex but maintains balance.  
**Difficulty Level:** Easy

---

**Q10. B-Trees are used in:**

A. Database indexes  
B. File systems  
C. NoSQL stores  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
B-Trees (and B+ variants) are ubiquitous: MySQL/PostgreSQL indexes, NTFS/HFS+ file systems, MongoDB, CouchDB. Excellent for: large datasets, disk-based storage, range queries, maintaining sorted order.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Why do databases prefer B+ Trees over B-Trees?**

A. Higher fanout in internal nodes  
B. Efficient range queries via leaf links  
C. All data concentrated in leaves  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
B+ advantages: (1) Internal nodes store more keys (no data), shorter tree. (2) Leaves linked, range scan = sequential leaf traversal. (3) Consistent leaf access for all queries. (4) Better cache utilization.  
**Difficulty Level:** Medium

---

**Q12. For a B-Tree of order 5 (minimum degree t=3), a node has:**

A. 2-4 keys, 3-5 children  
B. 3-5 keys, 4-6 children  
C. 2-5 keys, 3-6 children  
D. 1-4 keys, 2-5 children

**Correct Answer:** A  
**Explanation:**  
Order m=5 means maximum m-1=4 keys and m=5 children. Minimum (except root): ⌈m/2⌉-1 = 2 keys and ⌈m/2⌉ = 3 children. Range: 2-4 keys, 3-5 children (root: 1-4 keys, 2-5 children).  
**Difficulty Level:** Medium

---

**Q13. B-Tree insertion time complexity:**

A. O(log n) disk accesses  
B. O(t log_t n) key comparisons  
C. Both A and B  
D. O(n)

**Correct Answer:** C  
**Explanation:**  
Traverse height O(log_t n) nodes (disk I/O). At each node, search among O(t) keys. Total: O(log_t n) I/O, O(t log_t n) = O(log n) comparisons. Splitting is O(t) per node but amortized O(1).  
**Difficulty Level:** Medium

---

**Q14. Choosing B-Tree order (fanout) depends on:**

A. Disk block size  
B. Key size  
C. Pointer size  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Fit node in disk block: block_size ≈ (order * pointer_size) + ((order-1) * key_size). Typical: 4KB block, 8B pointers, 32B keys gives order ≈ 100. Larger order = shallower tree = fewer I/Os.  
**Difficulty Level:** Medium

---

**Q15. Splitting the root of a B-Tree:**

A. Increases height by 1  
B. Creates new root  
C. Is the only way height increases  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Height increases only when root splits. New root created with middle key, pointing to two resulting nodes. B-Trees grow upward from root, unlike BSTs which grow downward. Ensures balance.  
**Difficulty Level:** Medium

---

**Q16. Borrowing a key from sibling (during deletion) requires:**

A. Sibling has extra keys  
B. Move key from parent to deficient node  
C. Move key from sibling to parent  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Rotation: (1) Check if sibling has > minimum keys. (2) Move separating key from parent to deficient node. (3) Move appropriate key from sibling to parent. Restores balance without merging.  
**Difficulty Level:** Medium

---

**Q17. B-Tree merge operation happens when:**

A. Node underflows  
B. Sibling can't spare a key  
C. Combines two nodes with parent key  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Merge: deficient node has too few keys, sibling also at minimum. Solution: combine both nodes with separating parent key into one node. Parent loses a key, may cause parent to underflow (propagates up).  
**Difficulty Level:** Medium

---

**Q18. Compared to Binary Search Trees, B-Trees have:**

A. Lower height  
B. More keys per node  
C. Better disk I/O performance  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
BST: binary (fanout 2), height log₂ n. B-Tree: fanout t, height log_t n. For t=100: log₁₀₀(1M) ≈ 3 vs log₂(1M) ≈ 20. Fewer levels = fewer disk accesses = dramatically faster on disk.  
**Difficulty Level:** Medium

---

**Q19. B-Tree minimum degree t=2 is equivalent to:**

A. Binary tree  
B. 2-3-4 tree  
C. AVL tree  
D. Red-Black tree

**Correct Answer:** B  
**Explanation:**  
t=2: minimum 1 key (2 children), maximum 3 keys (4 children) per node. This is exactly a 2-3-4 tree. Red-Black trees are isomorphic to 2-3-4 trees. All have similar balance properties.  
**Difficulty Level:** Medium

---

**Q20. Sequential access in B-Tree:**

A. Requires in-order traversal  
B. Slower than array  
C. Can be optimized by linking leaves  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
In-order traversal: O(n) but lots of pointer chasing. Slower than array sequential scan. B+ Tree improvement: link leaves, sequential = follow leaf links (much faster). Critical for range queries in databases.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Problem Solving

**Q21. Prove: B-Tree of height h with minimum degree t has ≥ 2t^(h) - 1 keys**

A. Root has ≥1 key (2 children)  
B. Other levels have ≥2t^(i-1) nodes  
C. Each node has ≥t-1 keys  
D. All of the above proves the bound

**Correct Answer:** D  
**Explanation:**  
Proof: Level 0 (root): ≥1 key. Level 1: ≥2 nodes. Level i (i≥2): ≥2t^(i-1) nodes. Each non-root node: ≥t-1 keys. Total: 1 + Σ(i=1 to h)(2t^(i-1)(t-1)) = 2t^h - 1.  
**Difficulty Level:** Hard

---

**Q22. Optimal B-Tree order for disk block size B, key size k, pointer size p:**

A. Maximize m such that (m-1)k + mp ≤ B  
B. Typically m ≈ B/(k+p)  
C. Larger m = shallower tree  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Node size: (m-1) keys + m pointers ≤ B. Solve for m: m ≤ (B+k)/(k+p). Practical: m ≈ 100-200 for typical values (B=4KB, k=32B, p=8B). Larger fanout reduces height, improves performance.  
**Difficulty Level:** Hard

---

**Q23. B-Tree splitting strategy: eager vs lazy**

A. Eager: split on way down (proactive)  
B. Lazy: split only when needed (reactive)  
C. Eager simplifies implementation  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Eager: split full nodes during descent before insertion. Guarantees space for new key. Simpler: no backtracking. More splits than needed. Lazy: split only when inserting into full leaf. Fewer splits, but may need to propagate up.  
**Difficulty Level:** Hard

---

**Q24. Concurrent B-Tree using lock coupling:**

A. Lock parent and child  
B. Release parent when child locked  
C. Prevents deadlock  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Lock coupling (crabbing): (1) Lock root. (2) Lock child. (3) If child safe (won't split/merge), release parent lock. (4) Continue down. Allows concurrent operations. B-link trees variant eliminates coupling, better concurrency.  
**Difficulty Level:** Hard

---

**Q25. B-Tree bulk loading optimization:**

A. Sort all keys first  
B. Build tree bottom-up  
C. Fill nodes to capacity  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Bulk load algorithm: (1) Sort n keys. (2) Build leaves left-to-right, fill to ≈100% or ≈67% (leaves room for growth). (3) Build parent level from leaf keys. (4) Repeat. O(n) vs O(n log n) for sequential insertions.  
**Difficulty Level:** Hard

---

**Q26. B-Tree compression techniques:**

A. Prefix compression in leaves  
B. Suffix truncation in internals  
C. Delta encoding  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Compression: (1) Prefix: store common prefix once per leaf. (2) Suffix: internal nodes only need enough to separate, truncate rest. (3) Delta: store differences. Increases effective fanout, reduces height, improves cache performance.  
**Difficulty Level:** Hard

---

**Q27. B-Tree vs LSM-Tree for write-heavy workloads:**

A. B-Tree: in-place updates, random I/O  
B. LSM: append-only, sequential I/O  
C. LSM better for writes, B-Tree for reads  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
B-Tree: update-in-place, random I/O for writes, good read performance. LSM (Log-Structured Merge): buffered writes, sequential I/O (fast writes), reads need multiple lookups. Trade-off: write vs read performance. Modern DBs use both.  
**Difficulty Level:** Hard

---

**Q28. Fractional cascading in B-Trees:**

A. Optimize range queries  
B. Store pointers between levels  
C. Reduce repeated searches  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Technique: augment internal nodes with "bridges" to elements in children. Range query: find start in root, follow bridges to leaves (skip searches in intermediate levels). Complex but can improve range query by constant factor.  
**Difficulty Level:** Hard

---

**Q29. B-Tree for multidimensional data:**

A. R-Tree for spatial data  
B. k-d-B-Tree for k dimensions  
C. Different splitting/bounding strategies  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Extensions: (1) R-Tree: rectangles, spatial overlap OK, used in GIS. (2) k-d-B-Tree: combines k-d tree and B-Tree. (3) UB-Tree: Z-order curve mapping. Challenges: curse of dimensionality, overlap, efficient splits.  
**Difficulty Level:** Hard

---

**Q30. Persistent B-Trees (versioning):**

A. Copy-on-write for updates  
B. Path copying: O(log n) space per version  
C. Multiple snapshots coexist  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Functional B-Tree: immutable nodes, update creates new version. Copy modified path from leaf to root (O(log n) nodes). Old versions remain valid. Applications: version control, time-travel queries, concurrent readers/writers. Space overhead manageable.  
**Difficulty Level:** Hard

---

## 📝 Navigation

[← Previous: Chapter 08](Chapter_08_Red_Black_Trees.md) | [Next: Chapter 10 →](Chapter_10_Binomial_Heaps.md)

[🏠 Back to MCQs Home](../README.md) | [📚 Back to Main](../../README.md)
