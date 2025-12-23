# Chapter 17: Hashing and B+ Trees - MCQs

## Level 1: Basic / Conceptual

**Q1. Hash function maps:**
A. Keys to same value B. Keys to table indices C. Values to keys D. Random mapping
**Correct Answer:** B **Explanation:** Hash function h(key) maps keys to indices in hash table. Good hash function distributes keys uniformly to minimize collisions. **Difficulty Level:** Easy

---

**Q2. A collision in hashing occurs when:**
A. Table is empty B. Two keys hash to same index C. Key not found D. Table is full
**Correct Answer:** B **Explanation:** Collision: two different keys produce same hash value (same index). Collision resolution strategies handle this. **Difficulty Level:** Easy

---

**Q3. Load factor in hash table is:**
A. Number of keys B. Number of keys / Table size C. Table size D. Number of collisions
**Correct Answer:** B **Explanation:** Load factor α = n/m where n = number of keys, m = table size. Indicates how full the table is. Affects performance. **Difficulty Level:** Easy

---

**Q4. Separate chaining resolves collisions using:**
A. Linear probing B. Linked lists at each index C. Rehashing D. No resolution
**Correct Answer:** B **Explanation:** Separate chaining: each table index contains linked list of all keys hashing to that index. Simple, allows α > 1. **Difficulty Level:** Easy

---

**Q5. Linear probing is:**
A. Chaining method B. Open addressing: try next slot sequentially C. No collision handling D. External hashing
**Correct Answer:** B **Explanation:** Linear probing: if h(k) occupied, try (h(k)+1) % m, then (h(k)+2) % m, etc. Open addressing method. **Difficulty Level:** Easy

---

**Q6. Good hash function should:**
A. Always return 0 B. Distribute keys uniformly C. Return random values D. Be slow
**Correct Answer:** B **Explanation:** Good hash function: (1) uniform distribution, (2) fast computation, (3) deterministic, (4) minimizes collisions. **Difficulty Level:** Easy

---

**Q7. B+ tree stores data:**
A. In all nodes B. Only in leaf nodes C. Only in root D. Randomly
**Correct Answer:** B **Explanation:** B+ tree: internal nodes store only keys for navigation, all actual data stored in leaf nodes. Leaves form linked list. **Difficulty Level:** Easy

---

**Q8. B+ tree is used in:**
A. RAM B. Databases and file systems C. Networking D. Graphics
**Correct Answer:** B **Explanation:** B+ trees optimize disk I/O in databases/filesystems. High fanout reduces tree height, minimizing disk accesses. **Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. Average search time in hash table with chaining (uniform hashing):**
A. O(1) B. O(1 + α) C. O(n) D. O(log n)
**Correct Answer:** B **Explanation:** With uniform hashing, average chain length = α. Search: compute hash O(1) + traverse chain O(α) = O(1+α). **Difficulty Level:** Medium

---

**Q10. Quadratic probing uses:**
A. Linear sequence B. Quadratic sequence: (h(k) + i²) % m C. Random D. Chaining
**Correct Answer:** B **Explanation:** Quadratic probing: try h(k), h(k)+1², h(k)+2², h(k)+3², ... (mod m). Reduces clustering compared to linear probing. **Difficulty Level:** Medium

---

**Q11. Double hashing uses:**
A. One hash function B. Two hash functions C. Three hash functions D. No hash function
**Correct Answer:** B **Explanation:** Double hashing: h(k,i) = (h₁(k) + i×h₂(k)) % m. Second hash determines probe sequence. Effective collision resolution. **Difficulty Level:** Medium

---

**Q12. Primary clustering in linear probing:**
A. Doesn't occur B. Long runs of occupied slots C. Always beneficial D. Only with chaining
**Correct Answer:** B **Explanation:** Primary clustering: consecutive filled slots form clusters. Subsequent collisions make clusters grow, degrading performance. **Difficulty Level:** Medium

---

**Q13. B+ tree of order m has:**
A. At most m-1 keys per node B. At most m keys per node C. Exactly m keys D. No key limit
**Correct Answer:** A **Explanation:** B+ tree node of order m: at most m children, at most m-1 keys. Root: 1 to m children. Others: ⌈m/2⌉ to m children. **Difficulty Level:** Medium

---

**Q14. In B+ tree, leaf nodes are:**
A. Unconnected B. Linked in sequence C. Random D. At different levels
**Correct Answer:** B **Explanation:** B+ tree leaves linked sequentially (left to right), enabling efficient range queries and sequential access. **Difficulty Level:** Medium

---

**Q15. Rehashing is done when:**
A. Key not found B. Load factor exceeds threshold C. Table is empty D. Never
**Correct Answer:** B **Explanation:** When α exceeds threshold (typically 0.7-0.8), rehash: create larger table, recompute hash for all keys, insert into new table. **Difficulty Level:** Medium

---

**Q16. Perfect hash function:**
A. Has collisions B. No collisions for given key set C. Random D. Always impossible
**Correct Answer:** B **Explanation:** Perfect hash function has no collisions for a specific static set of keys. Minimal perfect hash: table size = number of keys. **Difficulty Level:** Medium

---

**Q17. B+ tree search complexity:**
A. O(1) B. O(log n) C. O(n) D. O(n log n)
**Correct Answer:** B **Explanation:** B+ tree height = O(log_m n) where m is order. Search traverses root to leaf: O(log n) disk accesses. **Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. Universal hashing:**
A. One fixed hash function B. Random function from family of hash functions C. No hashing D. Perfect hashing
**Correct Answer:** B **Explanation:** Universal hashing: select hash function randomly from family. For any two keys, collision probability ≤ 1/m. Protects against worst-case inputs. **Difficulty Level:** Hard

---

**Q19. Cuckoo hashing uses:**
A. One table, one hash B. Two tables, two hash functions C. Three tables D. No tables
**Correct Answer:** B **Explanation:** Cuckoo hashing: two tables (or one with two hash functions). If collision, displace existing key to alternate location. O(1) worst-case lookup. **Difficulty Level:** Hard

---

**Q20. Hopscotch hashing:**
A. Random probing B. Open addressing with neighborhood concept C. Chaining only D. No collision handling
**Correct Answer:** B **Explanation:** Hopscotch hashing: open addressing where keys stay within small neighborhood of hash location. Good cache performance, O(1) expected time. **Difficulty Level:** Hard

---

**Q21. Robin Hood hashing:**
A. Random redistribution B. Reduces variance in probe lengths C. No collision handling D. Only chaining
**Correct Answer:** B **Explanation:** Robin Hood hashing: when collision, compare probe distances. Key with longer distance displaces one with shorter. Reduces variance, improves worst case. **Difficulty Level:** Hard

---

**Q22. B* tree differs from B+ tree:**
A. No difference B. Higher minimum occupancy (2/3 vs 1/2) C. Stores data in all nodes D. Not sorted
**Correct Answer:** B **Explanation:** B* tree ensures nodes are at least 2/3 full (not 1/2). Uses redistribution before splitting, better space utilization. **Difficulty Level:** Hard

---

**Q23. Extendible hashing is:**
A. Static B. Dynamic with directory C. No hashing D. Only for small data
**Correct Answer:** B **Explanation:** Extendible hashing: dynamic scheme with directory of bucket pointers. Directory doubles when needed. Efficient for databases with growing data. **Difficulty Level:** Hard

---

**Q24. Linear hashing:**
A. Same as linear probing B. Dynamic hashing with controlled growth C. Static D. No splitting
**Correct Answer:** B **Explanation:** Linear hashing: dynamic scheme splitting buckets incrementally in linear order. No directory, gradual growth. Used in databases. **Difficulty Level:** Hard

---

**Q25. Consistent hashing is used for:**
A. Single machine B. Distributed systems (load balancing) C. Local arrays D. Small data
**Correct Answer:** B **Explanation:** Consistent hashing: distributes keys across nodes such that adding/removing node affects only K/n keys (K=total keys, n=nodes). Used in distributed caches, DHT. **Difficulty Level:** Hard

---

**Q26. Bloom filter:**
A. Exact membership test B. Probabilistic membership (no false negatives, possible false positives) C. Sorting structure D. Tree structure
**Correct Answer:** B **Explanation:** Bloom filter: space-efficient probabilistic data structure. Can say "definitely not in set" or "probably in set". No false negatives, possible false positives. **Difficulty Level:** Hard

---

**Q27. In B+ tree, splitting a full node:**
A. Deletes data B. Creates two nodes, promotes middle key C. Fails D. Does nothing
**Correct Answer:** B **Explanation:** When node full during insertion, split into two nodes, distribute keys evenly, promote middle key to parent. May cascade to root. **Difficulty Level:** Hard

---

**Q28. Complexity of range query in B+ tree:**
A. O(1) B. O(log n + k) where k is result size C. O(n²) D. O(n log n)
**Correct Answer:** B **Explanation:** Search for start of range: O(log n). Then follow leaf links for k results: O(k). Total: O(log n + k). **Difficulty Level:** Hard

---

**Q29. Coalescing in B+ tree:**
A. Splits nodes B. Merges underfull nodes C. Adds data D. Removes tree
**Correct Answer:** B **Explanation:** After deletion, if node below minimum occupancy, coalesce (merge) with sibling. If resulting node too full, redistribute keys. **Difficulty Level:** Hard

---

**Q30. Cryptographic hash functions require:**
A. Fast inversion B. Collision resistance, preimage resistance C. Many collisions D. No properties
**Correct Answer:** B **Explanation:** Cryptographic hash (SHA-256, etc.): (1) collision resistant (hard to find two inputs with same hash), (2) preimage resistant (given hash, hard to find input). **Difficulty Level:** Hard

---

## 📚 Navigation
<div align="center">
[⬅️ Previous](Chapter_16_Binary_Trees.md) | [🏠 TOC](../../README.md) | [🎉 Complete!](../../README.md)
</div>
