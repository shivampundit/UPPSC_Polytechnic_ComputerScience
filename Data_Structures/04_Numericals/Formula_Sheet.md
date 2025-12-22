# Formula Sheet - Data Structures

## 📐 Array Formulas

### 1D Array
```
Address(A[i]) = Base_Address + (i × Size_of_Element)

where:
- i = index (0-based or 1-based)
- Size_of_Element = size in bytes
```

### 2D Array (Row-Major Order)
```
Address(A[i][j]) = Base + ((i × Cols) + j) × Size

where:
- i = row index
- j = column index  
- Cols = number of columns
```

### 2D Array (Column-Major Order)
```
Address(A[i][j]) = Base + ((j × Rows) + i) × Size

where:
- Rows = number of rows
```

## 🌳 Tree Formulas

### Binary Tree Properties
```
1. Maximum nodes at level L = 2^L
2. Maximum nodes in tree of height h = 2^(h+1) - 1
3. Minimum height with n nodes = log₂(n+1) - 1
4. For complete binary tree with n nodes:
   - Height = ⌊log₂ n⌋
   - Leaf nodes = ⌈n/2⌉
5. If tree has L leaves: Internal nodes = L - 1
```

### Binary Search Tree
```
Average case operations: O(log n)
Worst case operations: O(n) - skewed tree
```

## #️⃣ Hash Table Formulas

### Load Factor
```
α = n / m

where:
- n = number of elements
- m = size of hash table
```

### Expected Probe Length (Chaining)
```
Successful search: 1 + α/2
Unsuccessful search: α
```

### Expected Probe Length (Open Addressing)
```
Successful search: (1/α) × ln(1/(1-α))
Unsuccessful search: 1/(1-α)
```

## ⏱️ Time Complexity Formulas

### Loop Analysis
```
Single loop (1 to n): O(n)
Nested loops (n × n): O(n²)
Halving loop: O(log n)
```

### Recurrence Relations
```
T(n) = T(n-1) + c  →  O(n)
T(n) = 2T(n/2) + O(n)  →  O(n log n)
T(n) = T(n-1) + O(n)  →  O(n²)
T(n) = 2T(n-1) + c  →  O(2ⁿ)
```

## 🔢 Sorting Algorithm Comparison

| Algorithm | Best | Average | Worst | Space | Stable |
|:----------|:-----|:--------|:------|:------|:-------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |

## 📊 Graph Formulas

### Graph Properties
```
For graph with V vertices and E edges:
- Maximum edges (undirected): V(V-1)/2
- Maximum edges (directed): V(V-1)
- Minimum edges for connected graph: V-1
```

### Adjacency Matrix Space
```
Space = O(V²)
```

### Adjacency List Space
```
Undirected: O(V + 2E)
Directed: O(V + E)
```

### DFS/BFS Time Complexity
```
Adjacency Matrix: O(V²)
Adjacency List: O(V + E)
```

## 🔗 Linked List

### Number of Pointers
```
Singly Linked List: n pointers (n nodes)
Doubly Linked List: 2n pointers (n nodes)
Circular Linked List: n pointers (n nodes)
```

## 💾 Space Complexity

### Recursion Stack Space
```
Linear recursion: O(n)
Binary recursion: O(n)
Tree recursion: O(h) where h is height
```

### Auxiliary Space Examples
```
In-place algorithm: O(1)
Creating copy of array: O(n)
Creating matrix: O(n²)
```

## 📈 Asymptotic Analysis

### Master Theorem
```
For recurrence: T(n) = aT(n/b) + f(n)

If f(n) = O(n^c) where c < log_b(a):
    T(n) = Θ(n^(log_b(a)))

If f(n) = Θ(n^c × log^k(n)) where c = log_b(a):
    T(n) = Θ(n^c × log^(k+1)(n))

If f(n) = Ω(n^c) where c > log_b(a):
    T(n) = Θ(f(n))
```

## 🎯 Quick Reference

### Common Time Complexities (n = 1000)
- O(1): 1 operation
- O(log n): ~10 operations
- O(n): 1,000 operations
- O(n log n): ~10,000 operations  
- O(n²): 1,000,000 operations
- O(2ⁿ): Way too many!

### When to Use What

**Array:** Random access, fixed size
**Linked List:** Dynamic size, frequent insertions
**Stack:** LIFO operations, recursion, backtracking
**Queue:** FIFO operations, scheduling, BFS
**Hash Table:** Fast lookups, unique keys
**BST:** Ordered data, range queries
**Heap:** Priority queue, top-k elements
**Graph:** Network/relationship problems

---

**Remember:** These formulas are for quick reference. Always understand the derivation!
