# Chapter 08: Red-Black Trees

## 1. Chapter Objective
Learn the structure, invariants, and operations of red-black trees (RBTs), including rotations, insertion fix-ups, deletion fix-ups, and height guarantees that enable O(log n) ordered operations.

## 2. Syllabus Coverage
* Topic: Red-Black Trees  
* Module: 02 (Advanced Data Structures)

## 3. Conceptual Introduction
Red-black trees are balanced binary search trees with coloring rules that maintain near-perfect balance without expensive rebalancing. They underpin ordered maps/sets in many libraries.

## 4. Core Theory Explanation

### A. Structure and Invariants
Each node is colored red or black and the BST property holds. The five RBT properties:
1. Every node is either red or black.  
2. The root is black.  
3. All leaves (NIL/sentinels) are black.  
4. Red nodes have black children (no two reds in a row).  
5. For any node, all paths to descendant leaves contain the same number of black nodes (black-height).

Implication: Tree height is O(log n).

### B. Rotations (Local Restructuring)
Left and right rotations adjust local structure while preserving BST order:
* Left rotation around `x`: promotes `x.right` as new parent, moves its left subtree to `x.right`, and sets `x` as left child of the promoted node.
* Right rotation is symmetric.  
Used in rebalancing after insertions/deletions.

### C. Insertion and Fix-Up
1. Insert node as in BST; color new node red.  
2. If parent is black → done; if parent is red → violation of property 4.  
3. Cases depend on uncle’s color:
	* Case 1 (uncle red): recolor parent and uncle to black, grandparent to red; continue at grandparent.  
	* Case 2 (uncle black, triangle): rotate to convert into line case.  
	* Case 3 (uncle black, line): rotate at grandparent and recolor to fix violation.  
4. Ensure root is black at end.

Complexity: O(log n) time; at most a constant number of rotations per insertion.

### D. Deletion and Fix-Up
Delete as in BST; if removing a black node, a “double-black” deficiency may arise. Fix-up cases (sibling `s`):
* Case 1: `s` red → rotate to make sibling black (color swap), proceed to other cases.  
* Case 2: `s` black with black children → recolor `s` red, move the double-black up.  
* Case 3: `s` black with a red “near” child → rotate at `s` to transform into Case 4.  
* Case 4: `s` black with a red “far” child → rotate at parent and recolor, resolving double-black.

Complexity: O(log n); a small constant number of rotations.

### E. Height Guarantees
Let `bh(x)` be the black-height of node `x`. With properties above, the shortest root-to-leaf path has length ≥ `bh(root)`, and the longest has length ≤ 2·`bh(root)` (no consecutive reds). Since each subtree contains at least 2^{bh} nodes, tree height is O(log n).

## 5. Definitions & Key Terminology
* Black-height: number of black nodes on any path from node to leaves.  
* NIL leaf: sentinel leaf used to simplify invariants.  
* Uncle: sibling of parent in fix-up logic.

## 6. Visual Learning (Descriptions)
* Rotations: diagrams showing left/right rotation pointer changes.  
* Insert fix-up: color changes and rotations for the three main cases.  
* Delete fix-up: double-black propagation and resolution.

## 7. Properties and Use Cases
* Ordered operations (search/insert/delete, predecessor/successor) run in O(log n).  
* Widely used in `std::map`/`std::set` (C++), `TreeMap` (Java).  
* Robust performance with simple invariants vs strict AVL balancing.

## 8. Exam-Oriented Highlights
* Prove height O(log n) via black-height.  
* Work through insertion/deletion fix-up cases.  
* Compare AVL vs RBT rotations and balance criteria.

## 9. Practice Problems
1. Trace an insertion sequence; list rotations and recolors.  
2. Perform a deletion causing double-black; show case transitions.  
3. Prove the no-two-reds property ensures longest path ≤ 2×shortest.

## 10. Summary
Red-black trees maintain balanced height with simple coloring rules and localized rotations, yielding predictable O(log n) ordered operations.
- Property 3

## 8. Solved Examples

**Example 1:** Basic example

**Solution:**
Step-by-step solution

## 9. Lecturer Notes

* **Analogy:** Real-world analogy
* **Common Mistakes:** List of common mistakes
* **Teaching Tip:** How to teach this effectively

## 10. Exam-Oriented Highlights

* **V. Imp:** Most important concept
* **V. Imp:** Second most important
* **Imp:** Other important topics

## 11. Practice Problems

**Problem 1:** Practice problem
**Answer:** Solution

**Problem 2:** Practice problem
**Answer:** Solution

## 12. Summary

Key takeaways from this chapter:
- Point 1
- Point 2
- Point 3

---

## 📑 Navigation

⬅️ [Previous: Chapter 07 Sorting and Order Statistics](Chapter_07_Sorting_and_Order_Statistics.md) | 🏠 [Home](../../README.md) | ➡️ [Next: Chapter 09 B Trees](Chapter_09_B_Trees.md)

---

**Master red-black trees to excel in algorithm design!**
