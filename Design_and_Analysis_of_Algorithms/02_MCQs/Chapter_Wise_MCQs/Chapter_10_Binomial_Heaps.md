# Chapter 10: Binomial Heaps - MCQs

## Level 1: Basic / Conceptual

**Q1. A binomial tree B_k has:**

A. k nodes  
B. k edges  
C. 2^k nodes  
D. k! nodes

**Correct Answer:** C  
**Explanation:** Binomial tree B_k has 2^k nodes and height k.  
**Difficulty Level:** Easy

---

**Q2. Degree of the root in binomial tree B_k is:**

A. 0  
B. k  
C. 2k  
D. log k

**Correct Answer:** B  
**Explanation:** Root of B_k has degree k; children are roots of B_0..B_{k-1}.  
**Difficulty Level:** Easy

---

**Q3. A binomial heap is a collection of:**

A. AVL trees  
B. Binomial trees satisfying heap-order  
C. Linked lists  
D. Red-black trees

**Correct Answer:** B  
**Explanation:** Binomial heap consists of binomial trees ordered by degree, each obeying heap property.  
**Difficulty Level:** Easy

---

**Q4. Number of trees in a binomial heap with n elements is at most:**

A. n  
B. log2 n + 1  
C. √n  
D. n/2

**Correct Answer:** B  
**Explanation:** Trees correspond to 1 bits in binary representation of n; at most ⌊log2 n⌋+1.  
**Difficulty Level:** Easy

---

**Q5. Merge (union) of two binomial heaps of sizes n and m runs in:**

A. O(1)  
B. O(log(n+m))  
C. O(n+m)  
D. O(log n · log m)

**Correct Answer:** B  
**Explanation:** Similar to binary addition with carry across degrees; at most logarithmic trees merged.  
**Difficulty Level:** Easy

---

**Q6. Find-min in a binomial heap runs in:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n log n)

**Correct Answer:** B  
**Explanation:** Scan roots of all trees (O(log n)) to find minimum key.  
**Difficulty Level:** Easy

---

**Q7. Insert into a binomial heap is implemented as:**

A. Merge with a single-node heap  
B. Add to the largest tree  
C. Rebuild heap from scratch  
D. Use array push

**Correct Answer:** A  
**Explanation:** Create heap with one element and union with existing heap.  
**Difficulty Level:** Easy

---

**Q8. Delete-min in a binomial heap involves:**

A. Removing min root and merging its child trees back  
B. Swapping with last element  
C. Rotating trees  
D. Randomize keys

**Correct Answer:** A  
**Explanation:** Remove min root; reverse its child list to form a heap, then union with remaining.  
**Difficulty Level:** Easy

---

**Q9. Decrease-key in a binomial heap:**

A. Cuts node and adds to root list  
B. Decreases key then bubbles up by swapping with parent while violating heap-order  
C. Rebuilds heap  
D. Is impossible

**Correct Answer:** B  
**Explanation:** Standard operation decreases key and moves node upward by parent exchanges.  
**Difficulty Level:** Easy

---

**Q10. Binomial heaps support union in:**

A. O(1) amortized  
B. O(log n) worst-case  
C. O(n)  
D. O(n log n)

**Correct Answer:** B  
**Explanation:** Union is efficient due to unique degree representation and carry handling.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. The child list of a binomial tree root is ordered by:**

A. Increasing degree  
B. Decreasing degree  
C. Random  
D. Increasing key

**Correct Answer:** B  
**Explanation:** Children of B_k are roots of B_{k-1}, B_{k-2}, ..., B_0.  
**Difficulty Level:** Medium

---

**Q12. The union operation resembles:**

A. Binary addition of bitstrings representing trees by degree  
B. AVL rotations  
C. Hash table merging  
D. Linked list concatenation

**Correct Answer:** A  
**Explanation:** Carry mechanism when two trees of same degree appear.  
**Difficulty Level:** Medium

---

**Q13. Maximum degree of any node in a binomial heap of size n is:**

A. O(1)  
B. O(log n)  
C. O(√n)  
D. O(n)

**Correct Answer:** B  
**Explanation:** Root degrees bounded by ⌊log2 n⌋; tree degrees increase logarithmically.  
**Difficulty Level:** Medium

---

**Q14. Compared to binary heaps, binomial heaps have faster:**

A. Delete-min  
B. Union  
C. Find-min  
D. Heapify

**Correct Answer:** B  
**Explanation:** Binomial heaps designed for efficient union; binary heaps lack easy union.  
**Difficulty Level:** Medium

---

**Q15. Potential implementation uses:**

A. Linked root list with sibling/child pointers  
B. Array only  
C. Balanced BST  
D. Hash map

**Correct Answer:** A  
**Explanation:** Nodes store parent, child, sibling pointers and degree.  
**Difficulty Level:** Medium

---

**Q16. If two binomial trees of degree k exist in a heap, union must:**

A. Link them to form a tree of degree k+1  
B. Delete one  
C. Randomize  
D. Swap roots only

**Correct Answer:** A  
**Explanation:** Unique degree invariant requires at most one tree per degree.  
**Difficulty Level:** Medium

---

**Q17. Amortized cost of insert in binomial heap is:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(√n)

**Correct Answer:** A  
**Explanation:** Inserting via union with single element has amortized constant time across sequences.  
**Difficulty Level:** Medium

---

**Q18. The heap-order property ensures:**

A. Parent key ≤ child keys (min-heap)  
B. Parent key ≥ child keys  
C. No ordering  
D. Keys are unique

**Correct Answer:** A  
**Explanation:** Guarantees minimum element is at a root.  
**Difficulty Level:** Medium

---

**Q19. Deleting an arbitrary node is implemented by:**

A. Increase-key then bubble down  
B. Decrease-key to −∞ then delete-min  
C. Direct removal  
D. Rebuild

**Correct Answer:** B  
**Explanation:** Trick converts delete to decrease-key followed by delete-min.  
**Difficulty Level:** Medium

---

**Q20. The number of comparisons during union is bounded by:**

A. O(log n)  
B. O(n)  
C. O(1)  
D. O(log^2 n)

**Correct Answer:** A  
**Explanation:** Each degree handled once; links involve comparing roots.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove union is O(log n) by:**

A. Analyzing carries across degrees like binary addition  
B. Amortized potential  
C. Randomization  
D. Contradiction

**Correct Answer:** A  
**Explanation:** At most one carry per degree; number of degrees ≤ ⌊log2 n⌋+1.  
**Difficulty Level:** Hard

---

**Q22. For Dijkstra’s algorithm, using binomial heap yields time:**

A. O(m + n log n)  
B. O(m log n)  
C. O(n^2)  
D. O(m + n)

**Correct Answer:** B  
**Explanation:** decrease-key O(log n) and delete-min O(log n) produce O(m log n + n log n).  
**Difficulty Level:** Hard

---

**Q23. The maximum number of children of a node of degree k is:**

A. k  
B. 2k  
C. log k  
D. n

**Correct Answer:** A  
**Explanation:** Degree equals number of children.  
**Difficulty Level:** Hard

---

**Q24. Comparing binomial vs Fibonacci heaps:**

A. Fibonacci heaps have better amortized decrease-key  
B. Binomial heaps have better union  
C. Both have identical bounds  
D. Fibonacci are worse for delete-min

**Correct Answer:** A  
**Explanation:** Fibonacci: decrease-key O(1) amortized; binomial: O(log n).  
**Difficulty Level:** Hard

---

**Q25. The structure invariant of a binomial heap is:**

A. At most one binomial tree of each degree  
B. At least two per degree  
C. No invariant  
D. Balanced AVL per degree

**Correct Answer:** A  
**Explanation:** Ensures efficient union and searching for min.  
**Difficulty Level:** Hard

---

**Q26. Potential method on binomial heaps shows:**

A. Amortized O(1) insert due to limited carries  
B. O(n) per operation  
C. O(√n)  
D. No bound

**Correct Answer:** A  
**Explanation:** Small average number of tree links per sequence of inserts yields constant amortized time.  
**Difficulty Level:** Hard

---

**Q27. To merge k binomial heaps total size N efficiently, use:**

A. Pairwise union in O(N log N)  
B. Multiway merging by degree in O(N log N)  
C. O(N)  
D. O(log N)

**Correct Answer:** B  
**Explanation:** Degree buckets combine trees similarly to binary addition; overall O(N log N).  
**Difficulty Level:** Hard

---

**Q28. Space overhead per node includes pointers to:**

A. Parent, child, sibling, and degree field  
B. Only value  
C. Only children  
D. Hash

**Correct Answer:** A  
**Explanation:** Standard node structure supports linking and navigation.  
**Difficulty Level:** Hard

---

**Q29. The amortized number of links per insert is:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. 0

**Correct Answer:** A  
**Explanation:** Binary increment causes few carries on average.  
**Difficulty Level:** Hard

---

**Q30. Using binomial heaps for meldable priority queues is preferable when:**

A. Union operations are frequent  
B. Only delete-min needed  
C. No unions  
D. Keys are strings only

**Correct Answer:** A  
**Explanation:** Meldable priority queues benefit from fast union; binomial heaps excel here.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 09 - B-Trees](Chapter_09_B_Trees.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 11 - Fibonacci Heaps](Chapter_11_Fibonacci_Heaps.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
