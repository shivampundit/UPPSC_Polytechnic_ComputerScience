# Chapter 15: Trees - MCQs

## Level 1: Basic / Conceptual

**Q1. A tree is a:**
A. Cyclic graph B. Connected acyclic graph C. Disconnected graph D. Complete graph
**Correct Answer:** B **Explanation:** Tree is a connected graph with no cycles. It has exactly V-1 edges for V vertices. **Difficulty Level:** Easy

---

**Q2. The root of a tree is:**
A. Any node B. Top node with no parent C. Leaf node D. Middle node
**Correct Answer:** B **Explanation:** Root is the topmost node in a tree with no parent. All other nodes are descendants of root. **Difficulty Level:** Easy

---

**Q3. A leaf node in a tree has:**
A. No children B. Two children C. One parent and one child D. Multiple children
**Correct Answer:** A **Explanation:** Leaf nodes are terminal nodes with no children. They appear at the bottom levels of the tree. **Difficulty Level:** Easy

---

**Q4. The degree of a node is:**
A. Its level B. Number of children C. Number of ancestors D. Height
**Correct Answer:** B **Explanation:** Degree of a node = number of children it has. Degree of tree = maximum degree among all nodes. **Difficulty Level:** Easy

---

**Q5. The height of a tree is:**
A. Number of nodes B. Number of edges C. Length of longest path from root to leaf D. Number of levels
**Correct Answer:** C **Explanation:** Height = number of edges in longest path from root to leaf. Single node tree has height 0. **Difficulty Level:** Easy

---

**Q6. Depth of a node is:**
A. Number of children B. Number of edges from root to that node C. Number of descendants D. Height
**Correct Answer:** B **Explanation:** Depth/level of node = number of edges from root to that node. Root has depth 0. **Difficulty Level:** Easy

---

**Q7. A tree with n nodes has:**
A. n edges B. n-1 edges C. n+1 edges D. 2n edges
**Correct Answer:** B **Explanation:** Tree with n nodes has exactly n-1 edges. Adding any edge creates a cycle; removing any edge disconnects tree. **Difficulty Level:** Easy

---

**Q8. An ordered tree is one where:**
A. Nodes are sorted B. Children of each node are ordered C. Height is balanced D. All leaves at same level
**Correct Answer:** B **Explanation:** Ordered tree has a defined order among children of each node (e.g., left-to-right). Binary trees are ordered. **Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. For a tree with n nodes, number of NULL pointers in standard pointer representation:**
A. n B. n+1 C. n-1 D. 2n
**Correct Answer:** B **Explanation:** n nodes have total 2n pointers (if binary). n-1 point to children, leaving n+1 NULL pointers (including root's parent). **Difficulty Level:** Medium

---

**Q10. Maximum nodes at level L in a binary tree:**
A. L B. 2^L C. L² D. 2L
**Correct Answer:** B **Explanation:** Level 0: 1 node, Level 1: 2 nodes, Level L: 2^L nodes (if full). Each node can have 2 children. **Difficulty Level:** Medium

---

**Q11. A full binary tree has:**
A. All nodes with 2 children B. Every node has 0 or 2 children C. All leaves at same level D. Balanced height
**Correct Answer:** B **Explanation:** Full binary tree: each node has either 0 children (leaf) or 2 children (internal). No nodes with 1 child. **Difficulty Level:** Medium

---

**Q12. A complete binary tree fills:**
A. All levels completely B. All levels except possibly last, filled left-to-right C. Only left side D. Random ly
**Correct Answer:** B **Explanation:** Complete binary tree: all levels full except possibly last, which is filled left to right without gaps. **Difficulty Level:** Medium

---

**Q13. Pre-order traversal visits nodes in order:**
A. Left-Root-Right B. Root-Left-Right C. Left-Right-Root D. Right-Root-Left
**Correct Answer:** B **Explanation:** Pre-order: visit Root first, then Left subtree, then Right subtree. Useful for copying trees. **Difficulty Level:** Medium

---

**Q14. Post-order traversal visits nodes in order:**
A. Left-Root-Right B. Root-Left-Right C. Left-Right-Root D. Right-Root-Left
**Correct Answer:** C **Explanation:** Post-order: visit Left subtree, then Right subtree, then Root. Useful for deleting trees. **Difficulty Level:** Medium

---

**Q15. In-order traversal visits nodes in order:**
A. Left-Root-Right B. Root-Left-Right C. Left-Right-Root D. Right-Root-Left
**Correct Answer:** A **Explanation:** In-order: visit Left subtree, then Root, then Right subtree. For BST, gives sorted sequence. **Difficulty Level:** Medium

---

**Q16. Level-order traversal uses:**
A. Stack B. Queue C. Heap D. Array only
**Correct Answer:** B **Explanation:** Level-order traversal uses queue to visit nodes level by level (BFS on tree). Enqueue root, then process level by level. **Difficulty Level:** Medium

---

**Q17. For a binary tree with n nodes, time complexity to count nodes:**
A. O(1) B. O(log n) C. O(n) D. O(n²)
**Correct Answer:** C **Explanation:** Must visit all n nodes to count them. Any traversal (pre/in/post-order) takes O(n) time. **Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. Maximum nodes in a binary tree of height h:**
A. h B. 2^h C. 2^(h+1) - 1 D. h²
**Correct Answer:** C **Explanation:** Sum of nodes at each level: 2^0 + 2^1 + ... + 2^h = 2^(h+1) - 1. Geometric series formula. **Difficulty Level:** Hard

---

**Q19. Minimum height of binary tree with n nodes:**
A. log n B. ⌊log₂ n⌋ C. ⌊log₂(n+1)⌋ - 1 D. n
**Correct Answer:** C **Explanation:** Minimum height when tree is complete/balanced: h = ⌊log₂(n+1)⌋ - 1. Maximizes nodes at each level. **Difficulty Level:** Hard

---

**Q20. For a full binary tree with L leaves, number of internal nodes:**
A. L B. L-1 C. L+1 D. 2L
**Correct Answer:** B **Explanation:** Full binary tree property: Internal nodes = Leaves - 1. Total nodes = 2L - 1. **Difficulty Level:** Hard

---

**Q21. Expression tree for "a + b * c" has root:**
A. + B. * C. a D. c
**Correct Answer:** A **Explanation:** Root is last operator applied (considering precedence). + is last, so it's root. * evaluated first, so it's child. **Difficulty Level:** Hard

---

**Q22. Threaded binary tree has threads pointing to:**
A. Children B. Inorder predecessor/successor C. Parents D. Siblings
**Correct Answer:** B **Explanation:** Threaded tree uses NULL pointers to store inorder predecessor/successor, enabling traversal without stack/recursion. **Difficulty Level:** Hard

---

**Q23. Converting tree to binary tree uses:**
A. Random assignment B. Left-child right-sibling representation C. Sorting D. Hashing
**Correct Answer:** B **Explanation:** General tree converted to binary using left-child right-sibling: left pointer to first child, right pointer to next sibling. **Difficulty Level:** Hard

---

**Q24. Mirror image of tree is obtained by:**
A. Reversing traversal B. Swapping left and right children at every node C. Rotating D. Sorting
**Correct Answer:** B **Explanation:** Mirror tree created by recursively swapping left and right children of all nodes. Takes O(n) time. **Difficulty Level:** Hard

---

**Q25. Diameter of tree is:**
A. Height B. Longest path between any two nodes C. Number of nodes D. Root value
**Correct Answer:** B **Explanation:** Diameter = length of longest path between any two nodes (may or may not pass through root). Compute recursively. **Difficulty Level:** Hard

---

**Q26. LCA (Lowest Common Ancestor) of two nodes:**
A. Root B. Deepest node that's ancestor of both C. Parent of one D. Any node
**Correct Answer:** B **Explanation:** LCA is lowest/deepest node in tree that has both given nodes as descendants. Multiple algorithms exist. **Difficulty Level:** Hard

---

**Q27. Trie is specialized tree for:**
A. Numbers B. Strings C. Graphs D. Arrays
**Correct Answer:** B **Explanation:** Trie (prefix tree) stores strings efficiently. Each path from root represents a string. Used for auto-complete, spell-check. **Difficulty Level:** Hard

---

**Q28. Segment tree is used for:**
A. Sorting B. Range queries C. Searching D. Graph traversal
**Correct Answer:** B **Explanation:** Segment tree answers range queries (sum, min, max) in O(log n) time with O(n) space. Build time: O(n). **Difficulty Level:** Hard

---

**Q29. Tree isomorphism checks if:**
A. Trees are identical B. Trees have same structure C. Trees have same values D. Trees have same height
**Correct Answer:** B **Explanation:** Two trees are isomorphic if they have same structure (can be made identical by renaming vertices). Different from equality. **Difficulty Level:** Hard

---

**Q30. N-ary tree to binary tree conversion preserves:**
A. Nothing B. Tree structure via encoding C. All values D. Height exactly
**Correct Answer:** B **Explanation:** N-ary tree converted to binary using left-child right-sibling maintains structure but changes representation. Can be reversed. **Difficulty Level:** Hard

---

## 📚 Navigation
<div align="center">
[⬅️ Previous](Chapter_14_Graphs.md) | [🏠 TOC](../../README.md) | [Next ➡️](Chapter_16_Binary_Trees.md)
</div>
