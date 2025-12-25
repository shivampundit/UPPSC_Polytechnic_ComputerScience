# Tables Summary - Design and Analysis of Algorithms

### Contents
- Time Complexity Comparison Tables
- Data Structure Operations
- Asymptotic Notation Comparison
- Module-wise Coverage Snapshot

## Time Complexity Comparison Tables

### Table 1: Common Algorithm Time Complexities

| Algorithm | Best Case | Average Case | Worst Case | Space | Stable |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes |
| **Selection Sort** | O(n²) | O(n²) | O(n²) | O(1) | No |
| **Insertion Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| **Quick Sort** | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| **Counting Sort** | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes |
| **Radix Sort** | O(d(n+k)) | O(d(n+k)) | O(d(n+k)) | O(n+k) | Yes |

### Table 2: Data Structure Operations

| Data Structure | Access | Search | Insertion | Deletion | Space |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Array** | O(1) | O(n) | O(n) | O(n) | O(n) |
| **Sorted Array** | O(1) | O(log n) | O(n) | O(n) | O(n) |
| **Linked List** | O(n) | O(n) | O(1)* | O(1)* | O(n) |
| **Stack** | O(n) | O(n) | O(1) | O(1) | O(n) |
| **Queue** | O(n) | O(n) | O(1) | O(1) | O(n) |
| **Hash Table** | - | O(1)† | O(1)† | O(1)† | O(n) |
| **BST** | O(log n)† | O(log n)† | O(log n)† | O(log n)† | O(n) |
| **Red-Black Tree** | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| **B-Tree** | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| **Binary Heap** | - | O(n) | O(log n) | O(log n) | O(n) |
| **Fibonacci Heap** | - | O(n) | O(1)† | O(log n)† | O(n) |

*With pointer to position  
†Average case / Amortized

### Table 3: Asymptotic Notation Comparison

| Notation | Name | Meaning | Math Definition | Used For |
|:---|:---|:---|:---|:---|
| O | Big O | Upper bound | f(n) ≤ c·g(n) | Worst case |
| Ω | Big Omega | Lower bound | f(n) ≥ c·g(n) | Best case |
| Θ | Big Theta | Tight bound | c₁·g(n) ≤ f(n) ≤ c₂·g(n) | Average case |
| o | Little o | Strict upper | f(n) < c·g(n) ∀c | Strictly slower |
| ω | Little omega | Strict lower | f(n) > c·g(n) ∀c | Strictly faster |

### Table 4: Growth Rate Hierarchy

| Complexity | Name | Example | n=10 | n=100 | n=1000 |
|:---|:---|:---|---:|---:|---:|
| O(1) | Constant | Array access | 1 | 1 | 1 |
| O(log log n) | Double log | - | 1.5 | 2.3 | 3 |
| O(log n) | Logarithmic | Binary search | 3 | 7 | 10 |
| O(√n) | Square root | Prime check | 3 | 10 | 32 |
| O(n) | Linear | Linear search | 10 | 100 | 1000 |
| O(n log n) | Linearithmic | Merge sort | 30 | 664 | 9966 |
| O(n²) | Quadratic | Bubble sort | 100 | 10K | 1M |
| O(n³) | Cubic | Matrix mult. | 1K | 1M | 1B |
| O(2ⁿ) | Exponential | Subsets | 1K | 1.27×10³⁰ | - |
| O(n!) | Factorial | Permutations | 3.6M | 9.3×10¹⁵⁷ | - |

### Table 5: Graph Algorithms

| Algorithm | Purpose | Time Complexity | Space | Notes |
|:---|:---|:---:|:---:|:---|
| **BFS** | Traversal | O(V+E) | O(V) | Shortest path (unweighted) |
| **DFS** | Traversal | O(V+E) | O(V) | Topological sort, cycles |
| **Dijkstra** | SSSP | O((V+E) log V) | O(V) | Non-negative weights |
| **Bellman-Ford** | SSSP | O(VE) | O(V) | Negative weights OK |
| **Floyd-Warshall** | APSP | O(V³) | O(V²) | All pairs shortest path |
| **Prim's MST** | MST | O(E log V) | O(V) | Dense graphs |
| **Kruskal's MST** | MST | O(E log E) | O(V) | Sparse graphs |

### Table 6: Algorithm Design Paradigms Comparison

| Paradigm | Strategy | Guarantee | Examples | Complexity |
|:---|:---|:---|:---|:---|
| **Brute Force** | Try all | Optimal | Permutations | Often exponential |
| **Divide & Conquer** | Split & combine | Optimal | Merge sort | Often O(n log n) |
| **Greedy** | Local optimal | Sometimes optimal | MST, Huffman | Often O(n log n) |
| **Dynamic Programming** | Store subproblems | Optimal | Knapsack, LCS | Often O(n²) |
| **Backtracking** | Try & backtrack | Optimal | N-Queens, Sudoku | Often exponential |
| **Branch & Bound** | Backtrack + bound | Optimal | TSP, Knapsack | Better than brute |

### Table 7: String Matching Algorithms

| Algorithm | Preprocessing | Matching | Space | Notes |
|:---|:---:|:---:|:---:|:---|
| **Naive** | O(1) | O(nm) | O(1) | Simple, slow |
| **Rabin-Karp** | O(m) | O(n+m)† | O(1) | Rolling hash |
| **KMP** | O(m) | O(n) | O(m) | Failure function |
| **Boyer-Moore** | O(m+σ) | O(n/m)‡ | O(σ) | Best practical |
| **Z-Algorithm** | - | O(n+m) | O(n+m) | Simple linear |

†Average case  
‡Best case, σ = alphabet size

### Table 8: NP-Completeness Classes

| Class | Definition | Verification | Solution | Examples |
|:---|:---|:---:|:---:|:---|
| **P** | Poly-time solvable | Poly | Poly | Sorting, MST |
| **NP** | Poly-time verifiable | Poly | Unknown | SAT, TSP |
| **NP-Complete** | Hardest in NP | Poly | Unknown | SAT, Clique |
| **NP-Hard** | ≥ NP-Complete | - | Unknown | Halting Problem |

### Table 9: Master Theorem Cases

| Case | Condition | Result | Example |
|:---|:---|:---|:---|
| **Case 1** | f(n) = O(n^c), c < log_b a | Θ(n^(log_b a)) | T(n) = 2T(n/2) + O(1) → Θ(n) |
| **Case 2** | f(n) = Θ(n^c), c = log_b a | Θ(n^c log n) | T(n) = 2T(n/2) + O(n) → Θ(n log n) |
| **Case 3** | f(n) = Ω(n^c), c > log_b a | Θ(f(n)) | T(n) = 2T(n/2) + O(n²) → Θ(n²) |

### Table 10: Heap Comparison

| Heap Type | Find-Min | Insert | Delete-Min | Decrease-Key | Merge |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Binary Heap** | O(1) | O(log n) | O(log n) | O(log n) | O(n) |
| **Binomial Heap** | O(log n) | O(log n)† | O(log n) | O(log n) | O(log n) |
| **Fibonacci Heap** | O(1) | O(1)† | O(log n)† | O(1)† | O(1) |

†Amortized

---

## Summary Statistics Tables

### Table 11: Module-wise Content Distribution

| Module | Chapters | Theory Pages | MCQs | Numericals | Key Algorithms |
|:---|:---:|:---:|:---:|:---:|:---:|
| Module 1 | 4 | ~120 | 120 | 30 | Analysis, Complexity |
| Module 2 | 7 | ~210 | 210 | 40 | RB-Trees, B-Trees, Heaps |
| Module 3 | 5 | ~150 | 150 | 35 | Merge/Quick Sort, Binary Search |
| Module 4 | 6 | ~180 | 180 | 50 | MST, Dijkstra, Bellman-Ford |
| Module 5 | 4 | ~120 | 120 | 45 | Knapsack, Floyd-Warshall |
| Module 6 | 7 | ~210 | 210 | 40 | TSP, N-Queens, Graph Coloring |
| Module 7 | 6 | ~180 | 180 | 30 | FFT, KMP, NP-Complete |
| **Total** | **39** | **~1170** | **1170** | **270** | **30+** |

---

## 📑 Navigation

⬅️ [Quick Revision](Quick_Revision_Notes.md) | 🏠 [Home](../README.md) | ➡️ [Flowcharts](Flowcharts_Summary.md)

---

### Exam Traps
- Master theorem case selection: verify regularity and compare f(n) properly.
- Greedy vs DP: ensure greedy-choice property before choosing greedy.
- Hashing amortized costs: worst-case O(n) exists; specify assumptions.
- Stability and space trade-offs: choose algorithms appropriate to constraints.
- Tight bounds: prefer Θ where possible; avoid only O upper bounds in proofs.

**Use these tables for quick reference during problem-solving!**
