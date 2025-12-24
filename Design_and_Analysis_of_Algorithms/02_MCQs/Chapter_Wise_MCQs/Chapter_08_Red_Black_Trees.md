# Chapter 08: Red-Black Trees - MCQs

## Level 1: Basic / Conceptual

**Q1. Red-Black tree is a type of:**

A. Hash table  
B. Self-balancing BST  
C. Heap  
D. Linked list

**Correct Answer:** B  
**Explanation:**  
Red-Black tree is a self-balancing Binary Search Tree that maintains balance through color properties and rotations, ensuring O(log n) operations.  
**Difficulty Level:** Easy

---

**Q2. In a Red-Black tree, the root must be:**

A. Red  
B. Black  
C. Any color  
D. Not defined

**Correct Answer:** B  
**Explanation:**  
Property 1: The root is always black. This is a fundamental invariant maintained by all operations. If a new root is created red, it's immediately recolored black.  
**Difficulty Level:** Easy

---

**Q3. What is the maximum height of a Red-Black tree with n nodes?**

A. O(n)  
B. O(log n)  
C. 2 log₂(n+1)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
The height is at most 2 log₂(n+1). The black-height property ensures no path is more than twice as long as any other, guaranteeing O(log n) height and thus O(log n) operations.  
**Difficulty Level:** Easy

---

**Q4. Red nodes in a Red-Black tree must have:**

A. Red children  
B. Black children  
C. Any color children  
D. No children

**Correct Answer:** B  
**Explanation:**  
Property 3: If a node is red, both its children must be black (no two red nodes in a row). This prevents long red chains and maintains balance.  
**Difficulty Level:** Easy

---

**Q5. Black-height of a node is:**

A. Total height  
B. Number of black nodes on path to leaf (excluding self)  
C. Number of red nodes  
D. Depth of node

**Correct Answer:** B  
**Explanation:**  
Black-height (bh) is the number of black nodes from a node to any leaf, not counting the node itself. Property 4: all paths from a node to leaves have the same black-height.  
**Difficulty Level:** Easy

---

**Q6. Left rotation in Red-Black tree:**

A. Changes tree structure  
B. Maintains BST property  
C. Used for rebalancing  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Rotations change tree structure while preserving in-order traversal (BST property). Left rotation moves right child up. Used with color changes to restore Red-Black properties after insertion/deletion.  
**Difficulty Level:** Easy

---

**Q7. After inserting a node in Red-Black tree, it's initially colored:**

A. Black  
B. Red  
C. Either  
D. No color

**Correct Answer:** B  
**Explanation:**  
New nodes are colored red to avoid violating property 4 (equal black-height). This may violate property 3 (red children must be black), which is fixed through recoloring/rotation.  
**Difficulty Level:** Easy

---

**Q8. Red-Black trees guarantee:**

A. O(log n) insertion  
B. O(log n) deletion  
C. O(log n) search  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Balanced height (≤ 2 log n) ensures all operations - insert, delete, search - take O(log n) time. Better than unbalanced BST which can degrade to O(n).  
**Difficulty Level:** Easy

---

**Q9. Compared to AVL trees, Red-Black trees:**

A. Require fewer rotations  
B. Have looser balance  
C. Faster insertion/deletion  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Red-Black trees are less strictly balanced than AVL (height ≤ 2 log n vs 1.44 log n), requiring fewer rotations. Better for insertion/deletion-heavy workloads. AVL better for search-heavy.  
**Difficulty Level:** Easy

---

**Q10. NIL (leaf) nodes in Red-Black tree are:**

A. Not considered  
B. Black  
C. Red  
D. Any color

**Correct Answer:** B  
**Explanation:**  
Property 2: Every NIL (null/leaf) node is black. This simplifies algorithms and ensures property 4 (equal black-height) is satisfied at leaves.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Why are new nodes inserted as red?**

A. Random choice  
B. Preserves black-height immediately  
C. Red is faster  
D. Convention only

**Correct Answer:** B  
**Explanation:**  
Inserting red doesn't change black-height on any path, preserving property 4 immediately. May violate property 3 (red children), which is easier to fix locally with recoloring/rotation than fixing violated black-heights.  
**Difficulty Level:** Medium

---

**Q12. In insertion fixup, uncle is red means:**

A. Rotation needed  
B. Recolor parent, uncle, grandparent  
C. No fix needed  
D. Delete node

**Correct Answer:** B  
**Explanation:**  
Case 1: If uncle is red, recolor: parent→black, uncle→black, grandparent→red. Pushes red violation up tree. No rotation needed. May need to continue fixup at grandparent.  
**Difficulty Level:** Medium

---

**Q13. Maximum rotations needed for one Red-Black insertion:**

A. 0  
B. 1  
C. 2  
D. O(log n)

**Correct Answer:** C  
**Explanation:**  
At most 2 rotations per insertion. Recoloring may propagate up O(log n) levels, but rotations terminate fixup. This makes Red-Black trees efficient for insertion-heavy workloads.  
**Difficulty Level:** Medium

---

**Q14. Deletion in Red-Black tree is complex when deleted node is:**

A. Red  
B. Black  
C. Root  
D. Leaf

**Correct Answer:** B  
**Explanation:**  
Deleting black node violates property 4 (equal black-height). Requires complex fixup with multiple cases. Deleting red node is simple - no properties violated.  
**Difficulty Level:** Medium

---

**Q15. If both children of a node are black, what's the node's black-height?**

A. 0  
B. 1  
C. bh(child) + 1  
D. Can't determine

**Correct Answer:** C  
**Explanation:**  
If node is black, bh(node) = bh(child) + 1. If node is red, bh(node) = bh(child). Black-height counts black nodes on path; adding black node increases bh by 1.  
**Difficulty Level:** Medium

---

**Q16. Red-Black tree with black-height h has at least:**

A. 2^h - 1 nodes  
B. 2^(h-1) nodes  
C. h nodes  
D. 2h nodes

**Correct Answer:** A  
**Explanation:**  
Subtree with black-height h has at least 2^h - 1 internal nodes (proven by induction). This gives minimum nodes for given black-height, relating to overall height bound.  
**Difficulty Level:** Medium

---

**Q17. Which operation maintains Red-Black properties?**

A. Rotation  
B. Recoloring  
C. Both A and B  
D. Neither

**Correct Answer:** C  
**Explanation:**  
Rotations restructure tree while maintaining BST property. Recoloring changes node colors. Together, they restore violated Red-Black properties after insertion/deletion while preserving BST ordering.  
**Difficulty Level:** Medium

---

**Q18. In worst case, Red-Black tree search takes:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n log n)

**Correct Answer:** B  
**Explanation:**  
Search follows path from root to leaf/target. Height ≤ 2 log₂(n+1) guarantees O(log n) worst case. Unlike unbalanced BST which can degrade to O(n) for skewed trees.  
**Difficulty Level:** Medium

---

**Q19. Right rotation makes:**

A. Left child parent  
B. Right child parent  
C. Parent child  
D. No change

**Correct Answer:** A  
**Explanation:**  
Right rotation: left child becomes new parent, original parent becomes right child of new parent. Mirror of left rotation. Preserves in-order traversal (BST property).  
**Difficulty Level:** Medium

---

**Q20. Red-Black trees are used in:**

A. C++ STL map/set  
B. Java TreeMap  
C. Linux kernel  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Red-Black trees balance performance across operations. Used in: C++ std::map/set, Java TreeMap/TreeSet, Linux CFS scheduler, many database systems. Practical choice for general-purpose balanced BST.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Problem Solving

**Q21. Prove: Red-Black tree height ≤ 2 log₂(n+1)**

A. Use black-height and minimum nodes  
B. Every path has bh ≥ h/2 black nodes  
C. Tree has ≥ 2^(h/2) - 1 nodes  
D. All of the above proves the bound

**Correct Answer:** D  
**Explanation:**  
Proof: (1) Longest path ≤ 2× shortest (red-black alternation). (2) Shortest has ≥ h/2 black nodes (bh ≥ h/2). (3) Subtree with bh has ≥ 2^bh - 1 nodes. (4) So n ≥ 2^(h/2) - 1, thus h ≤ 2 log₂(n+1).  
**Difficulty Level:** Hard

---

**Q22. Insertion fixup cases: Uncle is red vs black:**

A. Red uncle: recolor, continue up  
B. Black uncle: rotate + recolor, done  
C. Different strategies for different structures  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Case 1 (red uncle): Recolor parent, uncle, grandparent. Pushes violation up, may iterate O(log n) times. Case 2/3 (black uncle): 1-2 rotations + recolor terminates fixup. Total: O(log n) time, O(1) rotations.  
**Difficulty Level:** Hard

---

**Q23. Why is deletion fixup more complex than insertion?**

A. More cases to handle  
B. Double-black concept  
C. Sibling involvement  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Deletion: 4 main cases (vs 3 for insertion). Concept of double-black (extra black deficit). Must consider sibling and nephew colors. Can propagate up tree. Up to 3 rotations per deletion.  
**Difficulty Level:** Hard

---

**Q24. Persistent Red-Black tree (functional):**

A. Path copying for updates  
B. O(log n) space per update  
C. Multiple versions coexist  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Persistent data structure maintains all versions. Update creates new version by copying O(log n) nodes on path. Old versions remain accessible. Used in functional programming, undo systems, concurrent data structures.  
**Difficulty Level:** Hard

---

**Q25. Amortized analysis of Red-Black insertion:**

A. Recoloring: O(1) amortized  
B. Rotation: O(1) per insertion  
C. Overall O(1) structural changes  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Though recoloring propagates O(log n) levels, amortized cost is O(1) structural changes per insertion. At most 2 rotations ever. Recoloring doesn't change structure. Makes Red-Black trees efficient for batched insertions.  
**Difficulty Level:** Hard

---

**Q26. Left-Leaning Red-Black (LLRB) tree simplification:**

A. Red links always lean left  
B. Simpler implementation  
C. Same properties, fewer cases  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
LLRB variant by Sedgewick: red links only on left. Reduces cases, simpler code (~100 vs ~500 lines). Same asymptotic performance. Isometric to 2-3 trees. Popular in educational settings.  
**Difficulty Level:** Hard

---

**Q27. Concurrent Red-Black tree using lock-free techniques:**

A. Hand-over-hand locking  
B. Compare-and-swap for updates  
C. Read-copy-update (RCU)  
D. All are possible approaches

**Correct Answer:** D  
**Explanation:**  
Concurrent RB-trees are complex. Approaches: fine-grained locking (hand-over-hand), lock-free (CAS-based, complex), optimistic (validate), RCU (readers don't block). Trade-offs between complexity and performance.  
**Difficulty Level:** Hard

---

**Q28. Red-Black tree vs B-tree for databases:**

A. B-tree better for disk: high fanout  
B. RB-tree better for memory: simpler  
C. B-tree matches disk block size  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
B-trees: high fanout (100s of keys per node) matches disk blocks, fewer I/Os, cache-friendly. RB-trees: binary (fanout 2), more cache misses. For in-memory: RB competitive. For disk: B-tree wins. Use case determines choice.  
**Difficulty Level:** Hard

---

**Q29. Augmented Red-Black tree for order statistics:**

A. Store subtree size at each node  
B. Select(k) finds kth smallest in O(log n)  
C. Maintain sizes during rotations  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Augmentation: add subtree size to each node. Select(k): navigate based on left subtree size. Rank(x): sum sizes along path. Rotations update O(1) sizes locally. O(log n) operations with O(n) space.  
**Difficulty Level:** Hard

---

**Q30. Trade-off: Red-Black vs AVL vs Splay trees:**

A. RB: balanced insertions, deletions  
B. AVL: faster searches (strictly balanced)  
C. Splay: self-adjusting, amortized O(log n)  
D. All have different use cases

**Correct Answer:** D  
**Explanation:**  
RB: general-purpose, O(1) rotations per update. AVL: search-intensive workloads, stricter balance. Splay: adaptive to access patterns, amortized bounds, simple code. Choice depends on: workload characteristics, implementation complexity, worst-case vs amortized guarantees.  
**Difficulty Level:** Hard

---

## 📝 Navigation

[← Previous: Chapter 07](Chapter_07_Sorting_and_Order_Statistics.md) | [Next: Chapter 09 →](Chapter_09_B_Trees.md)

[🏠 Back to MCQs Home](../README.md) | [📚 Back to Main](../../README.md)
