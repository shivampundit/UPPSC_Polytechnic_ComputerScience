# Quick Revision Notes - Data Structures

## 📖 Module 1: Elementary Data Organization

### Chapter 01: Elementary Data Organization
- **Memory Organization:** Contiguous vs. Non-contiguous
- **Access Patterns:** Sequential O(n), Direct O(1), Indexed O(log n)
- **Memory Addressing:** Byte-addressable, word-aligned
- **Key Formula:** Address(A[i]) = Base + (i × Size)

### Chapter 02: Built-in Data Types
- **C/C++ Integer Types:** char(1), short(2), int(4), long(4/8), long long(8)
- **Floating Types:** float(4), double(8), long double(10-16)
- **Java Types:** byte, short, int, long, float, double, char(2 bytes-Unicode), boolean
- **Key Point:** Java sizes are fixed; C/C++ are platform-dependent

### Chapter 03: Algorithms and Efficiency
- **Algorithm Characteristics:** Input, Output, Definiteness, Finiteness, Effectiveness
- **Efficiency Measures:** Time complexity, Space complexity
- **Cases:** Best, Average, Worst
- **Key Principle:** Analyze worst case for guarantees

### Chapter 04: Time and Space Complexity
- **Common Complexities:** O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)
- **Rules:** Drop constants, keep dominant term
- **Space Components:** Fixed + Variable space
- **Recursion Space:** Stack depth = O(n) for linear recursion

## 📊 Module 2: Asymptotic Analysis

### Chapter 05: Asymptotic Notations
- **Big O (O):** Upper bound, worst case ≤
- **Big Omega (Ω):** Lower bound, best case ≥
- **Big Theta (Θ):** Tight bound, exact growth =
- **Growth Hierarchy:** Θ(1) < Θ(log n) < Θ(n) < Θ(n log n) < Θ(n²)

### Chapter 06: Time-Space Trade-off
- **Principle:** More space → Less time (often)
- **Techniques:** Memoization, Lookup tables, Precomputation
- **Decision:** Based on constraints (memory vs. speed)
- **Example:** Fibonacci - O(2ⁿ) → O(n) with memoization

## 🔢 Module 3: Abstract Data Types and Arrays

### Chapter 07: Abstract Data Types
- **ADT Definition:** Logical view - what operations, not how
- **ADT vs Data Structure:** Interface vs. Implementation
- **Common ADTs:** List, Stack, Queue, Set, Map
- **Benefits:** Encapsulation, Modularity, Reusability

### Chapter 08: Arrays
- **Definition:** Contiguous memory, fixed size, same type
- **Time Complexity:**
  - Access: O(1)
  - Search: O(n) unsorted, O(log n) sorted
  - Insert/Delete: O(n)
- **Applications:** Matrices, Buffers, Lookup tables

### Chapter 09: Sparse Matrices
- **Definition:** Matrix with mostly zero elements
- **Representations:** Triplet (row, col, value), Linked list
- **Space Saving:** Store only non-zero elements
- **Operations:** Addition, Multiplication, Transpose

## 📝 Module 4: Linear Data Structures

### Chapter 10: Linked Lists
- **Types:** Singly, Doubly, Circular
- **Time Complexity:**
  - Access: O(n)
  - Insert/Delete at head: O(1)
  - Insert/Delete at tail: O(n) singly, O(1) doubly
  - Search: O(n)
- **Advantage:** Dynamic size, efficient insertion/deletion
- **Disadvantage:** Extra space for pointers, no direct access

### Chapter 11: Stacks
- **Principle:** LIFO (Last In First Out)
- **Operations:** Push, Pop, Peek - all O(1)
- **Applications:** Function calls, Expression evaluation, Backtracking
- **Implementations:** Array (fixed), Linked List (dynamic)

### Chapter 12: Queues
- **Principle:** FIFO (First In First Out)
- **Operations:** Enqueue, Dequeue, Front - all O(1)
- **Types:** Simple, Circular, Priority, Deque
- **Applications:** Scheduling, BFS, Buffering

## 🌳 Module 5: Algorithms and Advanced Structures

### Chapter 13: Searching and Sorting
**Searching:**
- Linear Search: O(n)
- Binary Search: O(log n) - requires sorted array

**Sorting:**
- Bubble/Selection/Insertion: O(n²)
- Merge/Quick/Heap Sort: O(n log n)
- Counting/Radix Sort: O(n) - special cases

### Chapter 14: Graphs
- **Representation:** Adjacency Matrix O(V²), Adjacency List O(V+E)
- **Traversal:**
  - BFS: O(V+E) - Queue-based
  - DFS: O(V+E) - Stack/Recursion-based
- **Applications:** Social networks, Maps, Web crawling

### Chapter 15: Trees
- **Properties:** Hierarchical, One root, No cycles
- **Terms:** Root, Leaf, Parent, Child, Sibling, Depth, Height
- **Types:** Binary, BST, AVL, B-Tree
- **Traversals:** Inorder, Preorder, Postorder, Level-order

### Chapter 16: Binary Trees
- **Max Nodes at Level L:** 2^L
- **Max Nodes in Tree of Height h:** 2^(h+1) - 1
- **BST Property:** Left < Root < Right
- **Operations:** Search, Insert, Delete - O(log n) average, O(n) worst

### Chapter 17: Hashing and B+ Trees
**Hashing:**
- Average O(1) for insert, delete, search
- Collision Resolution: Chaining, Open Addressing
- Load Factor: α = n/m

**B+ Trees:**
- Used in databases for indexing
- All data in leaf nodes
- Operations: O(log n)

---

## 🔑 Key Formulas

1. **Array Address:** Address(A[i]) = Base + (i × ElementSize)
2. **2D Array (Row-Major):** Address(A[i][j]) = Base + (i × Cols + j) × Size
3. **Binary Tree Nodes:** 2^(h+1) - 1 (complete tree)
4. **Binary Tree Height:** log₂(n+1) - 1 (complete tree)
5. **Load Factor:** α = n/m (hash table)

## 📊 Comparison Table

| Structure | Access | Search | Insert | Delete | Space |
|:----------|:-------|:-------|:-------|:-------|:------|
| **Array** | O(1) | O(n) | O(n) | O(n) | O(n) |
| **Linked List** | O(n) | O(n) | O(1)* | O(1)* | O(n) |
| **Stack** | O(n) | O(n) | O(1) | O(1) | O(n) |
| **Queue** | O(n) | O(n) | O(1) | O(1) | O(n) |
| **BST** | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| **Hash Table** | - | O(1)† | O(1)† | O(1)† | O(n) |

*At head/tail with pointer
†Average case

---

**Good luck with your preparation! 🎓**
