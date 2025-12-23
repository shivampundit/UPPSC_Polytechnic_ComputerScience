# Chapter 16: Binary Trees - MCQs

## Level 1: Basic / Conceptual

**Q1. A binary tree node has at most:**
A. 1 child B. 2 children C. 3 children D. Unlimited children
**Correct Answer:** B **Explanation:** Binary tree nodes have at most 2 children - left child and right child. Definition of binary tree. **Difficulty Level:** Easy

---

**Q2. In a Binary Search Tree (BST), for any node:**
A. Left < Node < Right B. Left > Node > Right C. All equal D. Random
**Correct Answer:** A **Explanation:** BST property: all nodes in left subtree < node value < all nodes in right subtree. Enables efficient search. **Difficulty Level:** Easy

---

**Q3. Inorder traversal of BST gives:**
A. Random sequence B. Sorted sequence C. Reverse sorted D. Level order
**Correct Answer:** B **Explanation:** Inorder traversal (Left-Root-Right) of BST visits nodes in ascending sorted order due to BST property. **Difficulty Level:** Easy

---

**Q4. Time complexity to search in BST (average case):**
A. O(1) B. O(log n) C. O(n) D. O(n²)
**Correct Answer:** B **Explanation:** In balanced BST, search compares with root and recurses to left/right subtree, halving search space. Average: O(log n). **Difficulty Level:** Easy

---

**Q5. Worst case time complexity of search in BST:**
A. O(1) B. O(log n) C. O(n) D. O(n log n)
**Correct Answer:** C **Explanation:** Worst case: skewed tree (like linked list). Must traverse all n nodes. Occurs when inserting sorted data. **Difficulty Level:** Easy

---

**Q6. AVL tree is:**
A. Unbalanced tree B. Self-balancing BST C. Not a BST D. Complete tree
**Correct Answer:** B **Explanation:** AVL tree is self-balancing BST where height difference between left and right subtrees (balance factor) is at most 1 for all nodes. **Difficulty Level:** Easy

---

**Q7. Balance factor of a node in AVL tree is:**
A. Height of node B. height(left) - height(right) C. Number of children D. Depth
**Correct Answer:** B **Explanation:** Balance Factor = height(left subtree) - height(right subtree). AVL property: |BF| ≤ 1 for all nodes. **Difficulty Level:** Easy

---

**Q8. Red-Black tree ensures:**
A. Perfect balance B. Approximate balance C. No balance D. Complete structure
**Correct Answer:** B **Explanation:** Red-Black tree maintains approximate balance (height ≤ 2 log(n+1)), ensuring O(log n) operations. Less strict than AVL. **Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. To find minimum in BST:**
A. Check root B. Go to leftmost node C. Go to rightmost node D. Check all nodes
**Correct Answer:** B **Explanation:** In BST, minimum is leftmost node. Keep following left children until no left child exists. Time: O(h) where h is height. **Difficulty Level:** Medium

---

**Q10. To find maximum in BST:**
A. Check root B. Go to leftmost node C. Go to rightmost node D. Traverse all
**Correct Answer:** C **Explanation:** In BST, maximum is rightmost node. Keep following right children until no right child exists. Time: O(h). **Difficulty Level:** Medium

---

**Q11. Deleting a node with two children from BST:**
A. Delete directly B. Replace with inorder successor/predecessor then delete C. Cannot delete D. Replace with root
**Correct Answer:** B **Explanation:** Find inorder successor (smallest in right subtree) or predecessor (largest in left subtree), copy value, then delete successor/predecessor. **Difficulty Level:** Medium

---

**Q12. AVL tree rotations are:**
A. Never needed B. Single (LL, RR) and Double (LR, RL) C. Only single D. Random
**Correct Answer:** B **Explanation:** Four rotation types: LL (right rotation), RR (left rotation), LR (left-right rotation), RL (right-left rotation). Restore balance after insert/delete. **Difficulty Level:** Medium

---

**Q13. In AVL tree, after insertion, rebalancing may require:**
A. No rotations B. At most one rotation (or double rotation) C. Multiple rotations D. Always rotation
**Correct Answer:** B **Explanation:** After insertion, at most one single or double rotation suffices to restore balance. Ancestors may need BF update but not rotation. **Difficulty Level:** Medium

---

**Q14. Red-Black tree properties include:**
A. All nodes red B. All nodes black C. Root is black, leaves (NULL) are black D. Random colors
**Correct Answer:** C **Explanation:** RB properties: (1) root black, (2) leaves (NULL) black, (3) red node has black children, (4) all paths have same black height. **Difficulty Level:** Medium

---

**Q15. Perfect binary tree has:**
A. Random structure B. All levels completely filled C. Only left filled D. Only leaves
**Correct Answer:** B **Explanation:** Perfect binary tree: all internal nodes have 2 children, all leaves at same level. Nodes = 2^(h+1) - 1. **Difficulty Level:** Medium

---

**Q16. BST insertion time complexity:**
A. Always O(1) B. O(log n) average, O(n) worst C. Always O(n) D. O(n²)
**Correct Answer:** B **Explanation:** Insertion follows search path. Balanced tree: O(log n). Skewed tree: O(n). AVL/RB trees guarantee O(log n). **Difficulty Level:** Medium

---

**Q17. To check if binary tree is BST:**
A. Check only root B. Verify BST property recursively with valid ranges C. Sort and check D. Count nodes
**Correct Answer:** B **Explanation:** Recursively verify: for each node, all left subtree nodes < node < all right subtree nodes. Pass valid range down recursion. O(n) time. **Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. Complexity of building BST from n sorted elements (naive):**
A. O(n) B. O(n log n) C. O(n²) D. O(log n)
**Correct Answer:** C **Explanation:** Inserting sorted elements one-by-one creates skewed tree. Each insertion O(i) for ith element. Total: O(1+2+...+n) = O(n²). **Difficulty Level:** Hard

---

**Q19. To build balanced BST from sorted array:**
A. Insert sequentially B. Middle element as root, recurse on halves C. Random insertion D. Impossible
**Correct Answer:** B **Explanation:** Choose middle element as root (balances subtrees), recursively build left/right subtrees from left/right halves. O(n) time. **Difficulty Level:** Hard

---

**Q20. AVL tree height with n nodes is:**
A. O(n) B. O(log n) C. O(√n) D. O(1)
**Correct Answer:** B **Explanation:** AVL tree maintains balance, ensuring height = O(log n). More precisely, height ≤ 1.44 log(n+2). **Difficulty Level:** Hard

---

**Q21. Number of structurally different BSTs with n nodes (Catalan number):**
A. n B. n! C. C(n) = (2n)!/(n+1)!n! D. 2^n
**Correct Answer:** C **Explanation:** Number of structurally unique BSTs with n nodes = nth Catalan number. C(3) = 5, C(4) = 14, etc. **Difficulty Level:** Hard

---

**Q22. Splay tree amortized complexity:**
A. O(1) B. O(log n) C. O(n) D. O(n²)
**Correct Answer:** B **Explanation:** Splay tree: self-adjusting BST with splaying (moving accessed node to root). Amortized O(log n) per operation despite O(n) worst case. **Difficulty Level:** Hard

---

**Q23. B-tree of order m has:**
A. At most m children per node B. Exactly m children C. At least m children D. One child
**Correct Answer:** A **Explanation:** B-tree of order m: each node has at most m children and m-1 keys. Used in databases for disk I/O efficiency. **Difficulty Level:** Hard

---

**Q24. Red-Black tree insertion may require:**
A. No recoloring or rotation B. At most O(log n) recolorings and 2 rotations C. Always many rotations D. Only recoloring
**Correct Answer:** B **Explanation:** After insertion, may need O(log n) recolorings up the tree and at most 2 rotations to restore RB properties. **Difficulty Level:** Hard

---

**Q25. Treap combines:**
A. Tree and Graph B. BST property (key) and Heap property (priority) C. Two trees D. Tree and array
**Correct Answer:** B **Explanation:** Treap: each node has (key, priority). BST by key, max-heap by priority. Random priorities ensure balance with high probability. **Difficulty Level:** Hard

---

**Q26. To find kth smallest element in BST:**
A. Full traversal B. Modified inorder or augmented tree with subtree sizes C. Random search D. Sort first
**Correct Answer:** B **Explanation:** Method 1: inorder traversal, stop at kth visit - O(k). Method 2: augment with subtree sizes, navigate directly - O(h). **Difficulty Level:** Hard

---

**Q27. BST to sorted doubly linked list conversion:**
A. Not possible B. Inorder traversal with threading C. Sort separately D. Use extra space
**Correct Answer:** B **Explanation:** Inorder traversal, threading nodes to create list. Can be done in-place by reusing tree pointers. O(n) time, O(1) extra space. **Difficulty Level:** Hard

---

**Q28. Threaded BST eliminates:**
A. All pointers B. Recursion/stack for traversal C. Keys D. Values
**Correct Answer:** B **Explanation:** Threaded BST uses NULL pointers to store inorder predecessor/successor, enabling iterative traversal without stack or recursion. **Difficulty Level:** Hard

---

**Q29. Scapegoat tree rebalances:**
A. After every operation B. When subtree becomes too imbalanced C. Never D. Randomly
**Correct Answer:** B **Explanation:** Scapegoat tree uses partial rebuilding. When node becomes too imbalanced (size ratio violation), rebuild that subtree. Amortized O(log n). **Difficulty Level:** Hard

---

**Q30. Morris traversal achieves:**
A. O(n) time, O(n) space B. O(n) time, O(1) space C. O(n²) time D. O(log n) time
**Correct Answer:** B **Explanation:** Morris traversal uses threading to traverse tree iteratively without stack or recursion. O(n) time, O(1) space by temporarily modifying tree. **Difficulty Level:** Hard

---

## 📚 Navigation
<div align="center">
[⬅️ Previous](Chapter_15_Trees.md) | [🏠 TOC](../../README.md) | [Next ➡️](Chapter_17_Hashing_and_B_Plus_Trees.md)
</div>
