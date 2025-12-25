# Tables Summary - Data Structures

### Contents
- Time Complexity Comparison
- Sorting Algorithms Comparison
- Searching Algorithms
- Graph Algorithms Complexity
- Trees/Heaps/Hashing (if present)
- Recursion vs Iteration
- Complexity Growth Rates
- Hash Collision Resolution Methods
- Trie vs Hash Table vs BST

## 1. Time Complexity Comparison

| Data Structure | Access | Search | Insert | Delete | Space |
|:---------------|:-------|:-------|:-------|:-------|:------|
| **Array** | O(1) | O(n) | O(n) | O(n) | O(n) |
| **Sorted Array** | O(1) | O(log n) | O(n) | O(n) | O(n) |
| **Linked List** | O(n) | O(n) | O(1)* | O(1)* | O(n) |
| **Doubly Linked** | O(n) | O(n) | O(1)* | O(1)* | O(n) |
| **Stack** | O(n) | O(n) | O(1) | O(1) | O(n) |
| **Queue** | O(n) | O(n) | O(1) | O(1) | O(n) |
| **Hash Table** | N/A | O(1)† | O(1)† | O(1)† | O(n) |
| **BST** | O(log n)† | O(log n)† | O(log n)† | O(log n)† | O(n) |
| **AVL Tree** | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| **B-Tree** | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| **Heap** | O(n) | O(n) | O(log n) | O(log n) | O(n) |

*Note: O(1) assumes pointer to position is known  
†Note: Average case; worst case may be O(n) for hash table and unbalanced BST

---

## 2. Sorting Algorithms Comparison

| Algorithm | Best Case | Average Case | Worst Case | Space | Stable | Method |
|:----------|:----------|:-------------|:-----------|:------|:-------|:-------|
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes | Exchange |
| **Selection Sort** | O(n²) | O(n²) | O(n²) | O(1) | No | Selection |
| **Insertion Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes | Insertion |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | Divide & Conquer |
| **Quick Sort** | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Divide & Conquer |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Selection |
| **Counting Sort** | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes | Non-comparison |
| **Radix Sort** | O(d(n+k)) | O(d(n+k)) | O(d(n+k)) | O(n+k) | Yes | Non-comparison |
| **Bucket Sort** | O(n+k) | O(n+k) | O(n²) | O(n) | Yes | Distribution |

---

## 3. Searching Algorithms

| Algorithm | Data Structure | Time (Avg) | Time (Worst) | Space | Prerequisite |
|:----------|:---------------|:-----------|:-------------|:------|:-------------|
| **Linear Search** | Array/List | O(n) | O(n) | O(1) | None |
| **Binary Search** | Array | O(log n) | O(log n) | O(1) | Sorted |
| **Jump Search** | Array | O(√n) | O(√n) | O(1) | Sorted |
| **Interpolation** | Array | O(log log n) | O(n) | O(1) | Sorted, Uniform |
| **Exponential** | Array | O(log n) | O(log n) | O(1) | Sorted |
| **Hashing** | Hash Table | O(1) | O(n) | O(n) | Hash Function |

---

## 4. Graph Algorithms Complexity

| Algorithm | Purpose | Time Complexity | Space | Notes |
|:----------|:--------|:----------------|:------|:------|
| **BFS** | Traversal | O(V + E) | O(V) | Shortest path (unweighted) |
| **DFS** | Traversal | O(V + E) | O(V) | Topological sort |
| **Dijkstra** | Shortest Path | O((V+E) log V) | O(V) | Non-negative weights |
| **Bellman-Ford** | Shortest Path | O(VE) | O(V) | Allows negative weights |
| **Floyd-Warshall** | All Pairs | O(V³) | O(V²) | All pairs shortest path |
| **Kruskal** | MST | O(E log E) | O(V) | Edge-based MST |
| **Prim** | MST | O((V+E) log V) | O(V) | Vertex-based MST |
| **Topological Sort** | Ordering | O(V + E) | O(V) | DAG only |

---

## 5. Tree Types Comparison

| Tree Type | Balance | Height | Search | Insert | Delete | Use Case |
|:----------|:--------|:-------|:-------|:-------|:-------|:---------|
| **Binary Tree** | No | O(n) | O(n) | O(n) | O(n) | General hierarchy |
| **BST** | No | O(n) | O(h) | O(h) | O(h) | Ordered data |
| **AVL Tree** | Strict | O(log n) | O(log n) | O(log n) | O(log n) | Frequent searches |
| **Red-Black** | Relaxed | O(log n) | O(log n) | O(log n) | O(log n) | Frequent insertions |
| **B-Tree** | Yes | O(log n) | O(log n) | O(log n) | O(log n) | Databases |
| **B+ Tree** | Yes | O(log n) | O(log n) | O(log n) | O(log n) | Databases, FS |
| **Heap** | Complete | O(log n) | O(n) | O(log n) | O(log n) | Priority queue |
| **Trie** | N/A | O(m) | O(m) | O(m) | O(m) | String operations |

*h = height of tree, m = length of string*

---

## 6. Data Type Sizes (C/C++)

| Type | Size (bytes) | Range (signed) | Range (unsigned) |
|:-----|:-------------|:---------------|:-----------------|
| **char** | 1 | -128 to 127 | 0 to 255 |
| **short** | 2 | -32,768 to 32,767 | 0 to 65,535 |
| **int** | 4 | -2,147,483,648 to 2,147,483,647 | 0 to 4,294,967,295 |
| **long** | 4/8 | System dependent | System dependent |
| **long long** | 8 | -9,223,372,036,854,775,808 to ... | 0 to 18,446,744,073,709,551,615 |
| **float** | 4 | ±3.4E-38 to ±3.4E+38 | N/A |
| **double** | 8 | ±1.7E-308 to ±1.7E+308 | N/A |
| **long double** | 10/16 | Extended precision | N/A |

---

## 7. Asymptotic Notation Comparison

| Notation | Name | Meaning | Use Case |
|:---------|:-----|:--------|:---------|
| **O** | Big O | Upper bound (≤) | Worst-case analysis |
| **Ω** | Big Omega | Lower bound (≥) | Best-case analysis |
| **Θ** | Big Theta | Tight bound (=) | Average/exact case |
| **o** | Little o | Strict upper (<) | Strictly dominates |
| **ω** | Little omega | Strict lower (>) | Strictly dominated by |

---

## 8. Hash Table Collision Resolution

| Method | Technique | Pros | Cons | Load Factor |
|:-------|:----------|:-----|:-----|:------------|
| **Chaining** | Linked lists | Simple, unlimited entries | Extra memory, cache miss | α can be > 1 |
| **Linear Probing** | Next slot | Good cache, simple | Clustering | α < 1 |
| **Quadratic** | i² offset | Reduces clustering | Secondary clustering | α < 0.5 |
| **Double Hashing** | Second hash | Minimal clustering | More computation | α < 1 |

---

## 9. Stack vs Queue

| Feature | Stack | Queue |
|:--------|:------|:------|
| **Structure** | LIFO (Last In First Out) | FIFO (First In First Out) |
| **Insertion** | Push (top) | Enqueue (rear) |
| **Deletion** | Pop (top) | Dequeue (front) |
| **Access** | Top only | Front only |
| **Implementation** | Array or Linked List | Array or Linked List |
| **Applications** | Recursion, undo, backtracking | Scheduling, BFS, buffers |
| **Operations** | Push, Pop, Peek | Enqueue, Dequeue, Front |

---

## 10. Array vs Linked List

| Feature | Array | Linked List |
|:--------|:------|:------------|
| **Memory** | Contiguous | Non-contiguous |
| **Size** | Fixed (static) | Dynamic |
| **Access** | O(1) random access | O(n) sequential |
| **Insertion (middle)** | O(n) - shifting needed | O(1) - if position known |
| **Deletion (middle)** | O(n) - shifting needed | O(1) - if position known |
| **Memory overhead** | None | Pointer per node |
| **Cache friendly** | Yes | No |
| **Wasted space** | Possible if not full | No |

---

## 11. Tree Traversal Methods

| Traversal | Order | Use Case | Recursive | Iterative |
|:----------|:------|:---------|:----------|:----------|
| **Pre-order** | Root-Left-Right | Copy tree | Easy | Stack |
| **In-order** | Left-Root-Right | BST sorted output | Easy | Stack |
| **Post-order** | Left-Right-Root | Delete tree | Easy | Stack |
| **Level-order** | Level by level | BFS, print levels | Hard | Queue |

---

## 12. Recursion vs Iteration

| Feature | Recursion | Iteration |
|:--------|:----------|:----------|
| **Readability** | High for recursive problems | Lower for complex logic |
| **Space** | O(n) - call stack | O(1) - typically |
| **Time** | Function call overhead | Faster |
| **Termination** | Base case | Loop condition |
| **Use Case** | Trees, divide-conquer | Simple loops |
| **Risk** | Stack overflow | Infinite loop |

---

## 13. Complexity Growth Rates (Slowest to Fastest)

| Complexity | Name | Example |
|:-----------|:-----|:--------|
| **O(1)** | Constant | Array access, hash lookup |
| **O(log log n)** | Double log | Interpolation search |
| **O(log n)** | Logarithmic | Binary search |
| **O(√n)** | Square root | Jump search |
| **O(n)** | Linear | Linear search |
| **O(n log n)** | Linearithmic | Merge sort, heap sort |
| **O(n²)** | Quadratic | Bubble sort, selection sort |
| **O(n³)** | Cubic | Matrix multiplication |
| **O(2ⁿ)** | Exponential | Recursive Fibonacci |
| **O(n!)** | Factorial | Traveling salesman (brute) |

### Exam Traps
- Big-O vs Θ: give tight bounds when asked; avoid loose O only.
- Stable sort requirements: do not pick unstable algorithms for stability-dependent tasks.
- Hash collisions: always specify resolution (chaining/open addressing) and load factor.
- Binary search prerequisites: sorted data; off-by-one errors break correctness.
- BFS/DFS complexities: O(V+E) for adjacency lists; not O(V²) unless matrix.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Quick Revision Notes](Quick_Revision_Notes.md) | [🏠 Table of Contents](../README.md) | [Next: Flowcharts Summary ➡️](Flowcharts_Summary.md)

</div>

---

## 14. Hash Collision Resolution Methods

| Method | Idea | Pros | Cons | Typical Use |
|:-------|:-----|:-----|:-----|:------------|
| Chaining | Each bucket stores a list | Simple, flexible | Extra pointers, cache misses | General-purpose hashing |
| Linear Probing | Next free slot (i+1) | Cache-friendly | Primary clustering | Compact hash tables |
| Quadratic Probing | Jumps by i^2 | Less clustering | Secondary clustering | Moderate load factors |
| Double Hashing | Second hash for step | Best distribution | Two hash costs | High-performance open addressing |

Load factor (α) guidelines: Open addressing works best with α ≤ 0.7.

---

## 15. Trie vs Hash Table vs BST

| Structure | Lookup | Memory | Ordered Ops | Prefix Search | Notes |
|:----------|:-------|:-------|:------------|:--------------|:------|
| Trie | O(L) | High (pointers) | No | Excellent | Suited for dictionaries, autocomplete |
| Hash Table | O(1) avg | Moderate | No | Poor | Key distribution matters |
| Balanced BST | O(log n) | Moderate | Yes | Good (range) | Sorted data and range queries |

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Quick Revision Notes](Quick_Revision_Notes.md) | [🏠 Table of Contents](../README.md) | [Next: Flowcharts Summary ➡️](Flowcharts_Summary.md)

</div>
