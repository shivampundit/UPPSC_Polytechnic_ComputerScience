# Chapter 13: Skip Lists - MCQs

## Level 1: Basic / Conceptual

**Q1. A skip list is:**

A. A randomized layered linked list supporting ordered operations  
B. A hash table  
C. A binary heap  
D. A stack

**Correct Answer:** A  
**Explanation:** Skip lists maintain multiple levels of forward pointers to skip nodes, enabling efficient search.  
**Difficulty Level:** Easy

---

**Q2. Expected search time in a skip list with n elements is:**

A. O(log n)  
B. O(n)  
C. O(1)  
D. O(log log n)

**Correct Answer:** A  
**Explanation:** With geometric level distribution, expected height and path length are logarithmic.  
**Difficulty Level:** Easy

---

**Q3. Insert time in a skip list is (expected):**

A. O(log n)  
B. O(n)  
C. O(1)  
D. O(n log n)

**Correct Answer:** A  
**Explanation:** Search to position is O(log n) expected; level promotions add O(1) expected per level.  
**Difficulty Level:** Easy

---

**Q4. Delete time in a skip list is (expected):**

A. O(log n)  
B. O(n)  
C. O(1)  
D. O(log log n)

**Correct Answer:** A  
**Explanation:** Similar to insert; locate node then update forward pointers across levels.  
**Difficulty Level:** Easy

---

**Q5. Level assignment for nodes typically uses:**

A. Independent coin flips (geometric distribution)  
B. Deterministic balancing  
C. Hashing  
D. Sorting

**Correct Answer:** A  
**Explanation:** Each level added with probability p; height follows geometric distribution.  
**Difficulty Level:** Easy

---

**Q6. Space in skip lists (expected) is:**

A. O(n)  
B. O(n log n)  
C. O(log n)  
D. O(1)

**Correct Answer:** A  
**Explanation:** Expected number of pointers is linear for fixed p.  
**Difficulty Level:** Easy

---

**Q7. Skip lists maintain order by:**

A. Keeping nodes sorted at the base level  
B. Hashing keys  
C. Tree rotations  
D. Random shuffling

**Correct Answer:** A  
**Explanation:** Base level is a sorted linked list; higher levels skip over ranges.  
**Difficulty Level:** Easy

---

**Q8. Typical probability p used for level promotions is:**

A. 1/2  
B. 1  
C. 0  
D. n^{-1}

**Correct Answer:** A  
**Explanation:** p = 1/2 balances levels and expected height; other p values are possible.  
**Difficulty Level:** Easy

---

**Q9. The head node of a skip list:**

A. Has forward pointers at all levels  
B. Is the maximum element  
C. Stores data  
D. Is random

**Correct Answer:** A  
**Explanation:** Sentinel head simplifies traversal from top level downward.  
**Difficulty Level:** Easy

---

**Q10. Searching proceeds by:**

A. Moving forward at current level until overshoot, then dropping a level  
B. Binary search  
C. DFS  
D. Hash lookup

**Correct Answer:** A  
**Explanation:** Standard skip list search strategy for expected O(log n) time.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Expected number of nodes at level i is:**

A. n·p^i  
B. n/i  
C. log n  
D. √n

**Correct Answer:** A  
**Explanation:** Each node appears at level i with probability p^i independently.  
**Difficulty Level:** Medium

---

**Q12. With p=1/2, expected height of the skip list is:**

A. O(log n)  
B. O(1)  
C. O(n)  
D. O(log log n)

**Correct Answer:** A  
**Explanation:** Maximum level with at least one node follows logarithmic expectation.  
**Difficulty Level:** Medium

---

**Q13. To insert, after finding position, we:**

A. Generate node level by coin flips and update forward pointers at each level  
B. Rebalance globally  
C. Sort entire list  
D. Randomly link

**Correct Answer:** A  
**Explanation:** Random level assignment maintains expected balance without deterministic rotations.  
**Difficulty Level:** Medium

---

**Q14. Skip lists compared to balanced BSTs offer:**

A. Similar expected O(log n) bounds with simpler implementation  
B. Worse bounds  
C. O(1) bounds  
D. Exponential bounds

**Correct Answer:** A  
**Explanation:** Probabilistic structure achieves comparable performance without complex rotations.  
**Difficulty Level:** Medium

---

**Q15. Deleting a node requires:**

A. Updating forward pointers at all levels where the node appears  
B. Tree rotations  
C. Hash rehash  
D. No changes

**Correct Answer:** A  
**Explanation:** Remove references from predecessor nodes at each level.  
**Difficulty Level:** Medium

---

**Q16. Range queries (keys between a and b) run in expected:**

A. O(log n + k) where k is output size  
B. O(n)  
C. O(1)  
D. O(k)

**Correct Answer:** A  
**Explanation:** Find start in O(log n); iterate base level to output k items.  
**Difficulty Level:** Medium

---

**Q17. Memory overhead of skip lists vs arrays is:**

A. Higher due to pointer storage at multiple levels  
B. Lower  
C. Equal  
D. Zero

**Correct Answer:** A  
**Explanation:** Multiple forward pointers per node increase memory compared to contiguous arrays.  
**Difficulty Level:** Medium

---

**Q18. Deterministic level assignment can be achieved by:**

A. Maintaining invariants similar to balanced BSTs (less common)  
B. Hashing  
C. Sorting  
D. Random shuffling

**Correct Answer:** A  
**Explanation:** Some variants keep strict level size bounds; typical skip lists use randomness.  
**Difficulty Level:** Medium

---

**Q19. Expected number of pointer updates for an insertion is:**

A. O(log n)  
B. O(1)  
C. O(n)  
D. O(log log n)

**Correct Answer:** A  
**Explanation:** One update per level up to the node’s height, expected logarithmic.  
**Difficulty Level:** Medium

---

**Q20. Probability p closer to 1 results in:**

A. More levels and larger expected height  
B. Fewer levels  
C. No effect  
D. Constant height

**Correct Answer:** A  
**Explanation:** Higher promotion probability yields taller structures; trade-off with pointer overhead.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Expected search path length derivation uses:**

A. Geometric distribution of levels and linearity of expectation  
B. Master theorem  
C. Dynamic programming  
D. FFT

**Correct Answer:** A  
**Explanation:** Each step’s chance to drop a level modeled by geometric probability; sum expectations.  
**Difficulty Level:** Hard

---

**Q22. With p=1/2, expected number of nodes appearing at or above level i is:**

A. n/2^i  
B. i  
C. log n  
D. √n

**Correct Answer:** A  
**Explanation:** Each node independently appears with probability 2^{-i}.  
**Difficulty Level:** Hard

---

**Q23. The variance of search time is:**

A. Bounded; concentration around O(log n) expected  
B. Unbounded  
C. Constant  
D. Zero

**Correct Answer:** A  
**Explanation:** Chernoff-style bounds show high-probability O(log n) behavior.  
**Difficulty Level:** Hard

---

**Q24. Comparing skip lists to treaps:**

A. Both randomized; treaps use heap priority over BST, skip lists use layered lists  
B. Treaps deterministic  
C. Skip lists deterministic  
D. Both use hashing

**Correct Answer:** A  
**Explanation:** Randomization yields expected balanced structures in both, via different representations.  
**Difficulty Level:** Hard

---

**Q25. Finger search (start from a known position) runs in:**

A. Expected O(log d) where d is distance to target  
B. O(1)  
C. O(n)  
D. O(log n)

**Correct Answer:** A  
**Explanation:** Using the finger’s position, traversal height depends on local distance.  
**Difficulty Level:** Hard

---

**Q26. Parallel skip lists can support:**

A. Lock-free operations using compare-and-swap on pointers  
B. Only global locks  
C. No concurrency  
D. Batch-only updates

**Correct Answer:** A  
**Explanation:** Fine-grained atomic pointer updates enable concurrent insert/delete.  
**Difficulty Level:** Hard

---

**Q27. Cache behavior compared to trees is:**

A. Pointer chasing may hurt locality; arrays often better  
B. Always better  
C. Identical  
D. Unaffected

**Correct Answer:** A  
**Explanation:** Linked lists suffer poor locality; skip list variants may use arrays to improve cache usage.  
**Difficulty Level:** Hard

---

**Q28. Deterministic skip lists with maintained level sizes achieve:**

A. Worst-case O(log n) bounds similar to balanced BSTs  
B. Only expected bounds  
C. O(1)  
D. O(n)

**Correct Answer:** A  
**Explanation:** Tight invariants yield deterministic performance guarantees.  
**Difficulty Level:** Hard

---

**Q29. Expected total pointers in a skip list with promotion probability p is:**

A. O(n/(1-p))  
B. O(n) independent of p  
C. O(log n)  
D. O(n log n)

**Correct Answer:** A  
**Explanation:** Each node’s expected height is 1/(1-p); total forward pointers scale accordingly.  
**Difficulty Level:** Hard

---

**Q30. Using skip lists for ordered maps supports:**

A. predecessor/successor, range queries, and order statistics (with augmentations)  
B. only exact search  
C. only hashing  
D. only stacks

**Correct Answer:** A  
**Explanation:** Ordered structure enables common ordered-map operations; order statistics require additional counters.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 12 - Tries](Chapter_12_Tries.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 14 - Divide and Conquer (Introduction)](Chapter_14_Divide_and_Conquer_Introduction.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Solidify your understanding with regular practice!**
