# Chapter 11: Trees

## 1. Chapter Objective
To understand tree structures, their properties, traversal algorithms, and applications in computer science.

## 2. Syllabus Coverage
* **Topic:** Trees
* **Module:** 04 (Logic and Discrete Structures)

## 3. Conceptual Introduction
A tree is a hierarchical data structure consisting of nodes connected by edges, with a single root node and no cycles. Trees are fundamental to organizing hierarchical data.

* **The Big Picture:** Trees model hierarchical relationships naturally: file systems, org charts, HTML DOM, decision trees, and parse trees all use tree structures.
* **Why Trees Matter:** Efficient searching, sorting, and hierarchical organization all rely on tree structures. Binary search trees enable O(log n) search, and file systems use trees for organization.

## 4. Core Theory Explanation

### A. Tree Definitions

**Tree:** Connected acyclic undirected graph with n nodes and n-1 edges

**Rooted Tree:** Tree with one designated node as root

**Key Terms:**
- **Root:** Top node (no parent)
- **Parent:** Node directly above another node
- **Child:** Node directly below another node
- **Leaf:** Node with no children (terminal node)
- **Internal Node:** Node with at least one child
- **Siblings:** Nodes with same parent
- **Ancestors:** All nodes on path from root to node
- **Descendants:** All nodes in subtree rooted at node
- **Edge:** Connection between parent and child
- **Path:** Sequence of nodes connected by edges
- **Height of Node:** Length of longest path from node to leaf
- **Depth/Level of Node:** Length of path from root to node
- **Height of Tree:** Height of root = maximum level

### B. Tree Properties

**For tree with n nodes:**
1. Has n-1 edges
2. Unique path between any two nodes
3. Adding any edge creates a cycle
4. Removing any edge disconnects tree

**Rooted Tree Properties:**
- Level 0: root only
- Level i nodes have level i+1 children
- Maximum nodes at level i: depends on tree type

### C. Binary Trees

**Binary Tree:** Each node has at most 2 children (left and right)

**Types of Binary Trees:**

1. **Full Binary Tree:** Every node has 0 or 2 children
2. **Complete Binary Tree:** All levels filled except possibly last, which fills left to right
3. **Perfect Binary Tree:** All internal nodes have 2 children, all leaves at same level
4. **Balanced Binary Tree:** Height difference between left and right subtrees ≤ 1 for all nodes

**Binary Tree Properties:**
- Maximum nodes at level i: 2^i
- Maximum nodes in tree of height h: 2^(h+1) - 1
- Minimum height for n nodes: ⌈log₂(n+1)⌉ - 1
- If n leaves, then n-1 internal nodes (for full binary tree)

### D. Tree Traversals

**1. Preorder (NLR):**
- Visit node
- Traverse left subtree
- Traverse right subtree
- Usage: Creating copy of tree, prefix expression

**2. Inorder (LNR):**
- Traverse left subtree
- Visit node
- Traverse right subtree
- Usage: BST gives sorted order, infix expression

**3. Postorder (LRN):**
- Traverse left subtree
- Traverse right subtree
- Visit node
- Usage: Deleting tree, postfix expression

**4. Level-order:**
- Visit nodes level by level, left to right
- Usage: BFS in trees

**Example Tree:**
```
      1
     / \
    2   3
   / \
  4   5
```
- Preorder: 1, 2, 4, 5, 3
- Inorder: 4, 2, 5, 1, 3
- Postorder: 4, 5, 2, 3, 1
- Level-order: 1, 2, 3, 4, 5

### E. Binary Search Tree (BST)

**BST Property:** For every node:
- All nodes in left subtree have values < node value
- All nodes in right subtree have values > node value

**Operations:**
- **Search:** O(h) where h is height
- **Insert:** O(h)
- **Delete:** O(h)
- Best case: h = log n (balanced)
- Worst case: h = n (skewed)

**Example BST:**
```
      15
     /  \
    10   20
   /  \   \
  5   12  25
```
Inorder: 5, 10, 12, 15, 20, 25 (sorted!)

### F. Expression Trees

**Expression Tree:** Binary tree representing arithmetic expression
- Leaves: operands
- Internal nodes: operators

**Example:** Expression (a + b) * (c - d)
```
       *
      / \
     +   -
    / \ / \
   a  b c  d
```
- Inorder: a + b * c - d (needs parentheses)
- Postorder: a b + c d - * (postfix notation)
- Preorder: * + a b - c d (prefix notation)

## 5. Table: Binary Tree Types

| Type | Definition | Max nodes at level i | Max total nodes (height h) |
|:-----|:-----------|:---------------------|:---------------------------|
| **Binary** | ≤2 children per node | 2^i | 2^(h+1) - 1 |
| **Full** | 0 or 2 children | 2^i | 2^(h+1) - 1 |
| **Complete** | All levels full except last | 2^i | Between 2^h and 2^(h+1)-1 |
| **Perfect** | All leaves at same level | 2^i | 2^(h+1) - 1 |

## 6. Solved Examples

**Example 1:** For binary tree with 7 nodes, what are possible heights?

**Solution:**
- Minimum height: ⌈log₂8⌉ - 1 = 2 (perfect tree)
- Maximum height: 6 (skewed tree)
- Possible heights: 2, 3, 4, 5, 6

**Example 2:** Draw BST after inserting 15, 10, 20, 8, 12, 25, 6

**Solution:**
```
        15
       /  \
      10   20
     /  \   \
    8   12   25
   /
  6
```

**Example 3:** What's the postorder traversal of:
```
      A
     / \
    B   C
   /   / \
  D   E   F
```

**Solution:** D, B, E, F, C, A

## 7. Applications in Computer Science

1. **File Systems:** Directory hierarchies
2. **Compilers:** Parse trees, syntax trees
3. **Databases:** B-trees, B+ trees for indexing
4. **AI:** Decision trees, game trees
5. **Graphics:** Scene graphs, bounding volume hierarchies
6. **Networks:** Spanning trees, routing protocols
7. **XML/HTML:** DOM (Document Object Model)
8. **Compression:** Huffman coding trees

## 8. Exam-Oriented Highlights

* **V. Imp:** Tree with n nodes has n-1 edges
* **V. Imp:** Three main traversals: preorder (NLR), inorder (LNR), postorder (LRN)
* **V. Imp:** BST inorder traversal gives sorted sequence
* **V. Imp:** Height of tree with n nodes: min ⌈log₂(n+1)⌉-1, max n-1
* **Q:** What's the maximum number of nodes in binary tree of height 3?
  **A:** 2^4 - 1 = 15
* **Q:** Which traversal is used to get sorted order from BST?
  **A:** Inorder

## 9. Key Takeaways

1. ✅ Tree is hierarchical acyclic structure with n nodes and n-1 edges
2. ✅ Binary tree: each node has at most 2 children
3. ✅ Three main traversals: preorder, inorder, postorder
4. ✅ BST maintains ordered property for efficient searching
5. ✅ Height determines efficiency of tree operations
6. ✅ Trees fundamental to file systems, compilers, databases

## 10. Summary

Trees are hierarchical data structures fundamental to computer science. Binary trees, with at most two children per node, enable efficient searching and sorting through structures like binary search trees. Understanding tree traversals (preorder, inorder, postorder) and tree properties is essential for algorithm design and data organization.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 10: Propositional Logic](Chapter_10_Propositional_Logic.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 12: Graphs ➡️](Chapter_12_Graphs.md)

</div>
