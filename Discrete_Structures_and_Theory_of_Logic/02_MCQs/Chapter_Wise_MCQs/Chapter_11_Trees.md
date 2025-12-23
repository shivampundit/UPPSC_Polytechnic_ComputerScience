# Chapter 11: Trees - MCQs

## Level 1: Basic / Conceptual

**Q1. A tree is:**

A. A connected graph with cycles  
B. A connected acyclic graph  
C. A disconnected graph  
D. A graph with all vertices connected to all others

**Correct Answer:** B  
**Explanation:**  
A tree is a connected graph that contains no cycles. Equivalently, there is exactly one path between any two vertices.  
**Difficulty Level:** Easy

---

**Q2. A tree with n vertices has exactly:**

A. n edges  
B. n - 1 edges  
C. n + 1 edges  
D. 2n edges

**Correct Answer:** B  
**Explanation:**  
A fundamental property of trees: a tree with n vertices has exactly n - 1 edges. This is both necessary and sufficient for a connected acyclic graph.  
**Difficulty Level:** Easy

---

**Q3. The root of a rooted tree is:**

A. Any vertex  
B. A designated vertex at the top level  
C. The vertex with the most edges  
D. Always labeled 'R'

**Correct Answer:** B  
**Explanation:**  
In a rooted tree, one vertex is designated as the root. The tree is then organized into levels, with the root at level 0.  
**Difficulty Level:** Easy

---

**Q4. A leaf (or terminal node) in a tree is:**

A. The root node  
B. A node with no children  
C. A node with exactly one child  
D. An internal node

**Correct Answer:** B  
**Explanation:**  
A leaf (or external node) is a vertex with degree 1 in a rooted tree (no children), or equivalently, a vertex with no descendants other than itself.  
**Difficulty Level:** Easy

---

**Q5. In a binary tree, each node has at most:**

A. One child  
B. Two children  
C. Three children  
D. Unlimited children

**Correct Answer:** B  
**Explanation:**  
A binary tree is a rooted tree where each node has at most two children, typically called left child and right child.  
**Difficulty Level:** Easy

---

**Q6. The height of a tree is:**

A. The number of nodes  
B. The number of edges  
C. The length of the longest path from root to a leaf  
D. Always 1

**Correct Answer:** C  
**Explanation:**  
The height of a tree is the length (number of edges) of the longest path from the root to any leaf. A single-node tree has height 0.  
**Difficulty Level:** Easy

---

**Q7. The depth (or level) of a node is:**

A. Its number of children  
B. The length of the path from the root to that node  
C. Always 0  
D. The height of the subtree rooted at that node

**Correct Answer:** B  
**Explanation:**  
The depth of a node is the number of edges on the path from the root to that node. The root has depth 0.  
**Difficulty Level:** Easy

---

**Q8. A full binary tree is one where:**

A. All leaves are at the same level  
B. Every node has 0 or 2 children  
C. The tree has maximum nodes  
D. All nodes have 2 children

**Correct Answer:** B  
**Explanation:**  
A full (or strict) binary tree is one where every node has either 0 children (leaf) or 2 children (internal node). No node has exactly 1 child.  
**Difficulty Level:** Easy

---

**Q9. A complete binary tree is one where:**

A. All levels are completely filled  
B. All levels are completely filled except possibly the last, which is filled left to right  
C. All nodes have 2 children  
D. The tree has minimum nodes

**Correct Answer:** B  
**Explanation:**  
A complete binary tree has all levels filled except possibly the last level, which is filled from left to right without gaps.  
**Difficulty Level:** Easy

---

**Q10. Inorder traversal of a binary tree visits nodes in order:**

A. Root, Left, Right  
B. Left, Root, Right  
C. Left, Right, Root  
D. Right, Root, Left

**Correct Answer:** B  
**Explanation:**  
Inorder traversal recursively visits: left subtree, root, right subtree. For binary search trees, this gives nodes in sorted order.  
**Difficulty Level:** Easy

---

**Q11. Preorder traversal visits nodes in order:**

A. Root, Left, Right  
B. Left, Root, Right  
C. Left, Right, Root  
D. Right, Root, Left

**Correct Answer:** A  
**Explanation:**  
Preorder traversal visits: root first, then left subtree, then right subtree. This is useful for copying trees or prefix expression notation.  
**Difficulty Level:** Easy

---

**Q12. Postorder traversal visits nodes in order:**

A. Root, Left, Right  
B. Left, Root, Right  
C. Left, Right, Root  
D. Right, Left, Root

**Correct Answer:** C  
**Explanation:**  
Postorder traversal visits: left subtree, right subtree, then root. This is useful for deleting trees or postfix expression evaluation.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q13. A binary tree with height h has at most how many nodes?**

A. h  
B. 2h  
C. 2^(h+1) - 1  
D. h²

**Correct Answer:** C  
**Explanation:**  
A binary tree with height h has at most 2^(h+1) - 1 nodes. This occurs when the tree is perfect (all internal nodes have 2 children, all leaves at the same level).  
**Difficulty Level:** Medium

---

**Q14. A complete binary tree with n nodes has height:**

A. n  
B. ⌊log₂(n)⌋  
C. n - 1  
D. 2ⁿ

**Correct Answer:** B  
**Explanation:**  
A complete binary tree with n nodes has height h = ⌊log₂(n)⌋. This is the most balanced structure, minimizing height for given n.  
**Difficulty Level:** Medium

---

**Q15. If a binary tree has 15 nodes, what is its minimum possible height?**

A. 2  
B. 3  
C. 4  
D. 14

**Correct Answer:** B  
**Explanation:**  
Minimum height occurs in a complete tree. With 15 nodes, we can fill levels 0-3 completely: 1 + 2 + 4 + 8 = 15 nodes, giving height 3.  
**Difficulty Level:** Medium

---

**Q16. In a full binary tree with n leaves, how many internal nodes are there?**

A. n  
B. n - 1  
C. n + 1  
D. 2n

**Correct Answer:** B  
**Explanation:**  
In a full binary tree, the number of internal nodes is always n - 1 where n is the number of leaves. Total nodes = 2n - 1.  
**Difficulty Level:** Medium

---

**Q17. For the expression tree of (a + b) * (c - d), the root contains:**

A. +  
B. -  
C. *  
D. a

**Correct Answer:** C  
**Explanation:**  
In an expression tree, the last operation performed is at the root. Here, * is the final operation, so it's at the root. The root's children are subtrees for (a+b) and (c-d).  
**Difficulty Level:** Medium

---

**Q18. A binary search tree (BST) has the property:**

A. All nodes in the left subtree < root < all nodes in right subtree  
B. All nodes are equal  
C. Random ordering  
D. Leaves are sorted

**Correct Answer:** A  
**Explanation:**  
BST property: for every node, all values in its left subtree are smaller, and all values in its right subtree are larger. This enables efficient searching.  
**Difficulty Level:** Medium

---

**Q19. Inorder traversal of a BST yields:**

A. Random order  
B. Sorted order (ascending)  
C. Reverse sorted order  
D. Preorder sequence

**Correct Answer:** B  
**Explanation:**  
Inorder traversal of a binary search tree visits nodes in sorted (ascending) order. This is a key property used to verify BST correctness.  
**Difficulty Level:** Medium

---

**Q20. A spanning tree of a connected graph G is:**

A. Any subgraph of G  
B. A tree that contains all vertices of G  
C. A path in G  
D. A cycle in G

**Correct Answer:** B  
**Explanation:**  
A spanning tree of graph G is a subgraph that: (1) is a tree (connected, acyclic), and (2) includes all vertices of G. It has |V| - 1 edges.  
**Difficulty Level:** Medium

---

**Q21. The number of spanning trees in a complete graph K₃ (triangle) is:**

A. 1  
B. 2  
C. 3  
D. 6

**Correct Answer:** C  
**Explanation:**  
K₃ has 3 vertices and 3 edges. A spanning tree needs 2 edges. We can remove any one of the 3 edges to get a spanning tree, giving 3 distinct spanning trees.  
**Difficulty Level:** Medium

---

**Q22. An AVL tree is:**

A. Any binary tree  
B. A self-balancing binary search tree  
C. A tree with maximum height  
D. A tree with only left children

**Correct Answer:** B  
**Explanation:**  
An AVL tree is a self-balancing BST where heights of left and right subtrees of any node differ by at most 1. This ensures O(log n) operations.  
**Difficulty Level:** Medium

---

**Q23. Level-order traversal visits nodes:**

A. In depth-first order  
B. Level by level from top to bottom, left to right  
C. In random order  
D. Only leaf nodes

**Correct Answer:** B  
**Explanation:**  
Level-order (breadth-first) traversal visits all nodes at depth 0, then depth 1, then depth 2, etc., visiting nodes left to right at each level. Uses a queue.  
**Difficulty Level:** Medium

---

**Q24. A B-tree of order m has:**

A. At most m children per node  
B. Exactly 2 children per node  
C. No limit on children  
D. Only leaves at the same level

**Correct Answer:** A  
**Explanation:**  
A B-tree of order m has at most m children per node (and at least ⌈m/2⌉ for non-root nodes). Used in databases for efficient disk access.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q25. Statement I: Every tree is a bipartite graph.**  
**Statement II: Every tree is planar.**

A. Only Statement I is correct  
B. Only Statement II is correct  
C. Both statements are correct  
D. Neither statement is correct

**Correct Answer:** C  
**Explanation:**  
Both are correct. Trees are bipartite (2-colorable: alternate levels get different colors). Trees are also planar (can be drawn without edge crossings).  
**Difficulty Level:** Hard

---

**Q26. Cayley's formula states that the number of labeled trees on n vertices is:**

A. n!  
B. n^(n-2)  
C. 2^n  
D. n²

**Correct Answer:** B  
**Explanation:**  
Cayley's formula: There are n^(n-2) distinct labeled trees with n vertices. For example, 3³⁻² = 3 labeled trees on 3 vertices.  
**Difficulty Level:** Hard

---

**Q27. The number of structurally different binary trees with 3 nodes is:**

A. 3  
B. 5  
C. 6  
D. 8

**Correct Answer:** B  
**Explanation:**  
With 3 nodes, there are 5 distinct shapes (Catalan number C₂ = 5): linear right, linear left, root with 2 children, root with left child having left child, root with left child having right child.  
**Difficulty Level:** Hard

---

**Q28. The Catalan number Cₙ = (2n)! / ((n+1)! × n!) gives:**

A. Number of binary trees with n edges  
B. Number of full binary trees with n+1 leaves  
C. Number of paths in a tree  
D. Height of a tree

**Correct Answer:** B  
**Explanation:**  
Catalan numbers count many structures including: number of full binary trees with n+1 leaves (or n internal nodes), number of different BSTs with n nodes.  
**Difficulty Level:** Hard

---

**Q29. In a red-black tree, every path from root to leaf has:**

A. Different number of black nodes  
B. The same number of black nodes  
C. No red nodes  
D. Only red nodes

**Correct Answer:** B  
**Explanation:**  
Red-black tree property: every path from root to leaf contains the same number of black nodes (black-height). This ensures the tree is approximately balanced.  
**Difficulty Level:** Hard

---

**Q30. Kruskal's algorithm finds a minimum spanning tree by:**

A. Depth-first search  
B. Adding edges in order of increasing weight, avoiding cycles  
C. Starting from the root  
D. Random selection

**Correct Answer:** B  
**Explanation:**  
Kruskal's algorithm sorts edges by weight and adds them one by one to the spanning tree, skipping edges that would create a cycle. Uses union-find data structure.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 10 MCQs](Chapter_10_Propositional_Logic.md) | [🏠 MCQs Home](../README.md) | [Next: Chapter 12 MCQs ➡️](Chapter_12_Graphs.md)

</div>
