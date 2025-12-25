# Quick Revision Notes - Design and Analysis of Algorithms

## 📖 Module 1: Algorithm Fundamentals

### Chapter 03: Algorithms and Analysis
- **Five Characteristics:** Input, Output, Definiteness, Finiteness, Effectiveness
- **Case Analysis:** Best (Ω), Average (Θ), Worst (O)
- **A Priori:** Theoretical, language-independent
- **A Posteriori:** Empirical, hardware-dependent
- **Correctness = Partial Correctness + Termination**

### Chapter 04: Complexity of Algorithms
- **Time Complexity:** Count primitive operations
- **Space Complexity:** Fixed + Variable parts
- **Loop Analysis:** Simple O(n), Nested O(n²), Logarithmic O(log n)
- **Recursion Space:** Stack depth (usually O(log n) to O(n))
- **Growth Order:** O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)

### Chapter 05: Growth of Functions
- **Big O (O):** Upper bound, f(n) ≤ c·g(n)
- **Big Omega (Ω):** Lower bound, f(n) ≥ c·g(n)
- **Big Theta (Θ):** Tight bound, c₁·g(n) ≤ f(n) ≤ c₂·g(n)
- **Properties:** Transitivity, Reflexivity, Symmetry (Θ), Transpose Symmetry
- **Rules:** Drop constants, drop lower-order terms

### Chapter 06: Performance Measurements
- **Empirical Analysis:** Profiling, benchmarking, timing
- **Factors:** Hardware (CPU, RAM, cache), Software (compiler, OS)
- **Profiling Tools:** gprof, Valgrind, perf
- **Best Practices:** Multiple runs, average results, control environment

---

## 📊 Module 2: Advanced Data Structures

### Chapter 07: Sorting and Order Statistics
- **Comparison Sorts:** O(n log n) lower bound
- **Selection Algorithm:** Find kth smallest in O(n) average
- **Order Statistics:** Min/Max O(n), Median O(n) using QuickSelect
- **Counting Sort:** O(n+k), stable, O(k) space
- **Radix Sort:** O(d(n+k)) for d-digit numbers

### Chapter 08: Red-Black Trees
- **Properties:** Root black, red children black, black-height same
- **Height:** ≤ 2 log(n+1) guaranteed
- **Operations:** Insert/Delete/Search all O(log n)
- **Rotations:** Left and right to maintain balance
- **Color Changes:** During insertion and deletion

### Chapter 09: B-Trees
- **Properties:** Min degree t, 2t-1 max keys per node
- **Height:** O(log_t n), shallow trees
- **Operations:** Search O(log n), Insert/Delete O(log n)
- **Application:** Database indexes, file systems
- **Variants:** B+ Trees (leaves linked), B* Trees (2/3 full)

### Chapter 10: Binomial Heaps
- **Structure:** Collection of binomial trees
- **Binomial Tree B_k:** 2^k nodes, height k
- **Union:** O(log n) - merge two heaps
- **Insert:** O(log n), Extract-Min: O(log n)
- **Decrease-Key:** O(log n)

### Chapter 11: Fibonacci Heaps
- **Amortized:** Insert O(1), Extract-Min O(log n)
- **Decrease-Key:** O(1) amortized - lazy operations
- **Structure:** Collection of min-heap-ordered trees
- **Lazy Consolidation:** Delay work until necessary
- **Application:** Dijkstra's and Prim's optimization

### Chapter 12: Tries
- **Structure:** Tree of characters, each path = word
- **Search/Insert/Delete:** O(m) where m = word length
- **Space:** O(ALPHABET_SIZE × key_length × N)
- **Applications:** Autocomplete, spell checking, IP routing
- **Compressed Trie:** Space optimization

### Chapter 13: Skip List
- **Structure:** Probabilistic, multiple levels
- **Search/Insert/Delete:** O(log n) expected
- **Space:** O(n) expected
- **Advantage:** Simpler than balanced trees
- **Level:** Determined by coin flips (p = 0.5)

---

## 🔀 Module 3: Divide and Conquer

### Chapter 14: Divide and Conquer Introduction
- **Steps:** Divide, Conquer, Combine
- **Recurrence:** T(n) = aT(n/b) + f(n)
- **Master Theorem:** Three cases based on f(n) vs n^(log_b a)
- **Examples:** Merge Sort, Quick Sort, Binary Search

### Chapter 15: Sorting Algorithms
- **Merge Sort:** T(n) = 2T(n/2) + O(n) = O(n log n), stable
- **Quick Sort:** O(n log n) average, O(n²) worst, in-place
- **Heap Sort:** O(n log n), in-place, not stable
- **Comparison:** Best general: O(n log n)

### Chapter 16: Matrix Multiplication
- **Naive:** O(n³) - three nested loops
- **Strassen's:** O(n^2.807) - 7 multiplications instead of 8
- **Practical:** Strassen faster for n > 100-1000
- **Space:** O(n²) for result matrix

### Chapter 17: Convex Hull
- **Problem:** Find smallest convex polygon containing points
- **Graham Scan:** O(n log n) - sort by angle, scan with stack
- **Jarvis March:** O(nh) where h = hull points
- **Divide & Conquer:** O(n log n) - merge hulls
- **Application:** Computer graphics, pattern recognition

### Chapter 18: Searching Algorithms
- **Binary Search:** O(log n), requires sorted array
- **Ternary Search:** O(log₃ n), 3-way split
- **Exponential Search:** O(log n), unbounded search
- **Interpolation Search:** O(log log n) for uniform distribution

---

## 🌿 Module 4: Greedy Algorithms

### Chapter 19: Greedy Method Introduction
- **Principle:** Make locally optimal choice at each step
- **Properties:** Greedy choice property, optimal substructure
- **Correctness:** Must prove greedy gives global optimum
- **Examples:** Activity selection, Huffman coding

### Chapter 20: Optimal Reliability Allocation
- **Problem:** Maximize system reliability with budget
- **Greedy:** Allocate resources to maximize reliability gain
- **Formula:** R_system = Π R_i (series), R_parallel = 1 - Π(1-R_i)
- **Constraint:** Cost ≤ Budget

### Chapter 21: Knapsack Problem (Greedy)
- **Fractional Knapsack:** Greedy optimal, sort by value/weight
- **0/1 Knapsack:** Greedy not optimal, need DP
- **Algorithm:** Sort items, fill knapsack greedily
- **Time:** O(n log n) for sorting

### Chapter 22: Minimum Spanning Trees
- **Prim's Algorithm:** Start from vertex, grow tree, O(E log V) with heap
- **Kruskal's Algorithm:** Sort edges, add if no cycle, O(E log E)
- **Cut Property:** Lightest edge across cut is in MST
- **Cycle Property:** Heaviest edge in cycle not in MST

### Chapter 23: Dijkstra's Algorithm
- **Problem:** Single-source shortest path (non-negative weights)
- **Algorithm:** Greedy, always pick closest unvisited vertex
- **Complexity:** O((V+E) log V) with Fibonacci heap
- **Limitation:** Doesn't work with negative weights

### Chapter 24: Bellman-Ford Algorithm
- **Problem:** SSSP with negative weights allowed
- **Algorithm:** Relax all edges V-1 times
- **Complexity:** O(VE)
- **Advantage:** Detects negative cycles
- **Comparison:** Slower than Dijkstra but more general

---

## 🔄 Module 5: Dynamic Programming

### Chapter 25: Dynamic Programming Introduction
- **Principle:** Solve overlapping subproblems once, store results
- **Properties:** Optimal substructure, overlapping subproblems
- **Approaches:** Memoization (top-down), Tabulation (bottom-up)
- **vs Greedy:** DP considers all options, Greedy makes single choice

### Chapter 26: Knapsack Problem (DP)
- **0/1 Knapsack:** DP[i][w] = max(DP[i-1][w], val[i] + DP[i-1][w-wt[i]])
- **Time:** O(nW), Space: O(nW) or O(W) optimized
- **Unbounded Knapsack:** Can take unlimited items of each type
- **Fractional:** Use greedy instead

### Chapter 27: All Pair Shortest Paths
- **Floyd-Warshall:** dp[k][i][j] = min(dp[k-1][i][j], dp[k-1][i][k] + dp[k-1][k][j])
- **Time:** O(V³), Space: O(V²)
- **Handles:** Negative edges (not cycles)
- **Warshall's Algorithm:** Transitive closure, boolean version

### Chapter 28: Resource Allocation Problem
- **Problem:** Distribute resources to maximize return
- **DP Formulation:** f[i][j] = max return using i resources for first j activities
- **Recurrence:** f[i][j] = max(f[i-k][j-1] + R[j][k]) for all k
- **Applications:** Budget allocation, project scheduling

---

## 🔍 Module 6: Backtracking and Branch & Bound

### Chapter 29: Backtracking Introduction
- **Principle:** Build solution incrementally, backtrack on dead ends
- **State Space Tree:** Each node = partial solution
- **Pruning:** Cut branches that can't lead to solution
- **Time:** Often exponential, but better than brute force

### Chapter 30: Branch and Bound Introduction
- **Principle:** Like backtracking but with bounding function
- **Bounding:** Lower bound (minimization) or upper bound (maximization)
- **Strategies:** BFS, DFS, Best-First Search
- **Pruning:** If bound worse than current best, prune

### Chapter 31: Travelling Salesman Problem
- **Problem:** Find shortest tour visiting all cities once
- **Complexity:** NP-Hard, O(n!) brute force
- **Backtracking:** Prune paths longer than current best
- **Branch & Bound:** Use lower bound from MST + special edges

### Chapter 32: Graph Coloring
- **Problem:** Color vertices so adjacent vertices have different colors
- **Chromatic Number:** Minimum colors needed
- **Backtracking:** Try colors 1 to k, backtrack if conflict
- **Application:** Register allocation, scheduling

### Chapter 33: n-Queen Problem
- **Problem:** Place n queens on n×n board, no attacks
- **Backtracking:** Place queen, move to next row, backtrack if needed
- **Pruning:** Check column, diagonal constraints
- **Solutions:** 1 for n=1, 0 for n=2,3, 2 for n=4

### Chapter 34: Hamiltonian Cycles
- **Problem:** Find cycle visiting each vertex exactly once
- **NP-Complete:** No polynomial algorithm known
- **Backtracking:** Build path, check if forms cycle
- **vs Euler:** Euler visits edges, Hamiltonian visits vertices

### Chapter 35: Sum of Subsets
- **Problem:** Find subset with given sum
- **Backtracking:** Include/exclude each element
- **Pruning:** If current sum + remaining < target, prune
- **Applications:** Partition problem, subset sum

---

## 🚀 Module 7: Advanced Topics

### Chapter 36: Algebraic Computation
- **Polynomial Evaluation:** Horner's method O(n)
- **Polynomial Multiplication:** Naive O(n²), FFT O(n log n)
- **GCD:** Euclidean algorithm O(log n)
- **Modular Exponentiation:** Fast power O(log n)

### Chapter 37: Fast Fourier Transform
- **DFT:** Transform time → frequency domain, O(n²) naive
- **FFT:** Divide and conquer, O(n log n)
- **Applications:** Signal processing, polynomial multiplication
- **Algorithm:** Cooley-Tukey, divide by even/odd indices

### Chapter 38: String Matching
- **Naive:** O(nm), check all positions
- **KMP:** O(n+m), use partial match table
- **Rabin-Karp:** O(n+m) average, rolling hash
- **Boyer-Moore:** O(n/m) best case, bad character rule

### Chapter 39: NP-Completeness Theory
- **P:** Problems solvable in polynomial time
- **NP:** Problems verifiable in polynomial time
- **NP-Complete:** Hardest problems in NP
- **NP-Hard:** At least as hard as NP-Complete
- **P vs NP:** Unsolved, $1M Clay Prize

### Chapter 40: Approximation Algorithms
- **Approximation Ratio:** ALG/OPT or OPT/ALG
- **Vertex Cover:** 2-approximation, greedy
- **TSP:** No constant approximation unless P=NP
- **Metric TSP:** 2-approximation using MST
- **PTAS:** Polynomial-time approximation scheme

### Chapter 41: Randomized Algorithms
- **Las Vegas:** Always correct, random running time
- **Monte Carlo:** Random answer, may be incorrect
- **Examples:** Randomized QuickSort, Miller-Rabin primality
- **Advantage:** Often simpler and faster than deterministic
- **Analysis:** Expected time complexity

---

## 🎯 Key Formulas Quick Reference

**Summations:**
- Σ(i=1 to n) i = n(n+1)/2
- Σ(i=1 to n) i² = n(n+1)(2n+1)/6
- Σ(i=0 to n) 2^i = 2^(n+1) - 1

**Logarithms:**
- log(ab) = log a + log b
- log(a^b) = b log a
- log_a(b) = log b / log a

**Master Theorem:**
T(n) = aT(n/b) + f(n)
- Case 1: f(n) = O(n^c), c < log_b a → T(n) = Θ(n^(log_b a))
- Case 2: f(n) = Θ(n^c), c = log_b a → T(n) = Θ(n^c log n)
- Case 3: f(n) = Ω(n^c), c > log_b a → T(n) = Θ(f(n))

---

## 📑 Navigation

🏠 [Home](../README.md) | 📖 [Theory](../01_Theory/) | 📝 [MCQs](../02_MCQs/) | 🔢 [Numericals](../04_Numericals/)

---

**Use these notes for last-minute revision before exams!**
