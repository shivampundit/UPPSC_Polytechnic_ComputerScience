# Chapter 11: Fibonacci Heaps - MCQs

## Level 1: Basic / Conceptual

**Q1. A Fibonacci heap supports which amortized times?**

A. insert O(log n), decrease-key O(log n), delete-min O(log n)  
B. insert O(1), decrease-key O(1), delete-min O(log n) (amortized)  
C. All O(1)  
D. All O(n)

**Correct Answer:** B  
**Explanation:** Potential function analysis yields O(1) amortized for insert/decrease-key and O(log n) for delete-min.  
**Difficulty Level:** Easy

---

**Q2. The structure of a Fibonacci heap is:**

A. Single binary heap  
B. Collection of heap-ordered trees in a root list  
C. Balanced BST  
D. Linked list only

**Correct Answer:** B  
**Explanation:** Uses a circular doubly-linked root list of trees with child pointers.  
**Difficulty Level:** Easy

---

**Q3. The degree of a node in Fibonacci heap is bounded by:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. Unbounded

**Correct Answer:** B  
**Explanation:** After consolidations, maximum degree is O(log n).  
**Difficulty Level:** Easy

---

**Q4. Consolidation in delete-min does:**

A. Pairwise combine roots of the same degree  
B. Randomize roots  
C. Delete all children  
D. No operation

**Correct Answer:** A  
**Explanation:** Root list is consolidated by linking equal-degree trees to maintain unique degrees.  
**Difficulty Level:** Easy

---

**Q5. Decrease-key may trigger:**

A. Cascading cuts from child to parent  
B. Rebuild of entire heap  
C. Sorting keys  
D. No change

**Correct Answer:** A  
**Explanation:** If heap order violated, cut node to root list; if parent marked, continue cutting upward.  
**Difficulty Level:** Easy

---

**Q6. Mark bits in Fibonacci heaps indicate:**

A. Node was cut once from a child  
B. Node is minimum  
C. Node is maximum  
D. Node is isolated

**Correct Answer:** A  
**Explanation:** Marked nodes have lost a child; second loss triggers cascading cut.  
**Difficulty Level:** Easy

---

**Q7. Find-min in a Fibonacci heap:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n log n)

**Correct Answer:** A  
**Explanation:** Maintains a pointer to minimum root; access is constant time.  
**Difficulty Level:** Easy

---

**Q8. Union (meld) of two Fibonacci heaps runs in:**

A. O(1) amortized by concatenating root lists  
B. O(log n)  
C. O(n)  
D. O(n log n)

**Correct Answer:** A  
**Explanation:** Concatenate circular lists and update min pointer.  
**Difficulty Level:** Easy

---

**Q9. Delete-min steps are:**

A. Remove min, add its children to root list, consolidate  
B. Swap with last and heapify  
C. Randomize  
D. Only cut

**Correct Answer:** A  
**Explanation:** Standard algorithm; consolidation yields unique degrees.  
**Difficulty Level:** Easy

---

**Q10. The potential function in analysis counts:**

A. Number of trees plus twice the number of marked nodes  
B. Only nodes  
C. Only edges  
D. Only degree

**Correct Answer:** A  
**Explanation:** Φ = number of trees + 2×marked nodes; supports amortized bounds.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Using Fibonacci heap, Dijkstra’s algorithm on sparse graphs runs in:**

A. O(m + n log n)  
B. O(m log n)  
C. O(n^2)  
D. O(m + n)

**Correct Answer:** A  
**Explanation:** decrease-key becomes O(1) amortized, reducing overall time to O(m + n log n).  
**Difficulty Level:** Medium

---

**Q12. After delete-min, why consolidate by degree?**

A. To limit number of trees to O(log n)  
B. To sort keys  
C. To balance depths  
D. To avoid cascading cuts

**Correct Answer:** A  
**Explanation:** Ensures efficient future operations by bounding root list size.  
**Difficulty Level:** Medium

---

**Q13. Cascading cuts ensure:**

A. Trees remain shallow and degrees bounded  
B. Trees become deep  
C. Fewer roots  
D. No consolidation

**Correct Answer:** A  
**Explanation:** Cutting marked ancestors prevents long chains of child losses.  
**Difficulty Level:** Medium

---

**Q14. Increase-key is typically implemented by:**

A. Delete node then reinsert with new key  
B. Bubble down  
C. No operation  
D. Randomize

**Correct Answer:** A  
**Explanation:** Heap-order for min-heap breaks; simplest is delete and reinsert with increased key.  
**Difficulty Level:** Medium

---

**Q15. Compared to binomial heaps, Fibonacci heaps improve:**

A. Decrease-key from O(log n) to O(1) amortized  
B. Union from O(log n) to O(n)  
C. Delete-min to O(1)  
D. Find-min worse

**Correct Answer:** A  
**Explanation:** Key advantage is reduced amortized cost for decrease-key.  
**Difficulty Level:** Medium

---

**Q16. The maximum degree bound relies on:**

A. Each tree being roughly balanced via linking trees of equal degree  
B. Randomization  
C. Hashing  
D. BFS

**Correct Answer:** A  
**Explanation:** Repeated consolidation maintains logarithmic degrees.  
**Difficulty Level:** Medium

---

**Q17. Practical performance of Fibonacci heaps is:**

A. Often worse than binary heaps due to high constants  
B. Always better  
C. Identical  
D. Undefined

**Correct Answer:** A  
**Explanation:** Despite better asymptotics, overhead can make binary heaps faster in practice.  
**Difficulty Level:** Medium

---

**Q18. Cutting a node adds it to:**

A. Root list  
B. Its sibling list  
C. Another child  
D. Deleted nodes

**Correct Answer:** A  
**Explanation:** Cut child to root list; mark parent if first loss.  
**Difficulty Level:** Medium

---

**Q19. The amortized analysis assumes:**

A. Potential decreases enough during expensive operations  
B. Random inputs  
C. Fixed degree  
D. No consolidations

**Correct Answer:** A  
**Explanation:** Potential method spreads cost over cheap operations.  
**Difficulty Level:** Medium

---

**Q20. The children of a node are stored:**

A. In a doubly-linked circular list  
B. Array  
C. Stack  
D. Queue

**Correct Answer:** A  
**Explanation:** Enables efficient cuts and concatenations.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove decrease-key is O(1) amortized by:**

A. Potential function: each cut reduces potential; few actual links per operation  
B. Randomness  
C. Contradiction  
D. Master theorem

**Correct Answer:** A  
**Explanation:** Cascading cuts reduce marked nodes and tree count, lowering potential.  
**Difficulty Level:** Hard

---

**Q22. Delete-min is O(log n) amortized because:**

A. Consolidation creates at most O(log n) trees  
B. Cuts are constant  
C. Potential increases  
D. Keys sorted

**Correct Answer:** A  
**Explanation:** Degree-bounded linking ensures logarithmic work.  
**Difficulty Level:** Hard

---

**Q23. The golden-ratio bound on degrees arises from:**

A. Fibonacci-like growth in subtree sizes  
B. Binary tree property  
C. Hashing  
D. Randomization

**Correct Answer:** A  
**Explanation:** Subtree sizes grow exponentially with degree; bound uses Fibonacci numbers.  
**Difficulty Level:** Hard

---

**Q24. Multi-meld operations across k heaps total size N cost:**

A. O(k)  
B. O(N) using root-list concatenations  
C. O(N log N)  
D. O(log N)

**Correct Answer:** B  
**Explanation:** Meld is constant; k melds over N nodes linear in N.  
**Difficulty Level:** Hard

---

**Q25. Dijkstra with Fibonacci heaps improves over binary heaps by:**

A. Replacing O(m log n) with O(m + n log n)  
B. Replacing O(n^2) with O(n)  
C. No improvement  
D. Exponential speedup

**Correct Answer:** A  
**Explanation:** Faster decrease-key reduces per-edge relaxation cost.  
**Difficulty Level:** Hard

---

**Q26. k-way merging of root lists is effectively:**

A. Concatenation followed by single consolidation when needed  
B. Sorting  
C. BFS  
D. Heapify

**Correct Answer:** A  
**Explanation:** Meld defers work until delete-min triggers consolidation.  
**Difficulty Level:** Hard

---

**Q27. Marking policy (first child loss marks, second triggers cut) ensures:**

A. Amortized bounds via limited cascading frequency  
B. No cuts  
C. Infinite loops  
D. Constant degrees

**Correct Answer:** A  
**Explanation:** Limits number of cuts per node before it becomes unmarked.  
**Difficulty Level:** Hard

---

**Q28. Potential Φ decreases by how much on a cut?**

A. At least 1 (due to tree count increase) and 1 for unmarking ancestor  
B. 0  
C. Increases  
D. Unknown

**Correct Answer:** A  
**Explanation:** Cuts adjust marked status and tree count to reduce potential.  
**Difficulty Level:** Hard

---

**Q29. Using Fibonacci heaps for Prim’s MST achieves:**

A. O(m + n log n)  
B. O(m log n)  
C. O(n^2)  
D. O(m)

**Correct Answer:** A  
**Explanation:** Similar to Dijkstra; decrease-key operations dominate.  
**Difficulty Level:** Hard

---

**Q30. Practical alternatives to Fibonacci heaps include:**

A. Pairing heaps with competitive performance  
B. Only binary heaps  
C. No alternatives  
D. Arrays

**Correct Answer:** A  
**Explanation:** Pairing heaps often perform well in practice with simpler implementations.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 10 - Binomial Heaps](Chapter_10_Binomial_Heaps.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 12 - Tries](Chapter_12_Tries.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
