# Diagram Descriptions Summary - Design and Analysis of Algorithms

## 1. Algorithm Design Paradigm Hierarchy
**Description:** Tree structure with "Algorithm Design" at root, branching into:
- Brute Force → Try all possibilities
- Divide & Conquer → Split, solve, merge (Merge Sort, Binary Search)
- Greedy → Local optimal choices (MST, Huffman)
- Dynamic Programming → Store subproblems (Knapsack, LCS)
- Backtracking → Try and backtrack (N-Queens, Sudoku)
- Branch & Bound → Backtrack with bounds (TSP)
- Randomized → Use randomness (QuickSort, Miller-Rabin)

## 2. Complexity Growth Curves
**X-axis:** Input size (n), **Y-axis:** Operations
- **O(1):** Horizontal line (constant)
- **O(log n):** Slow rise, flattens quickly
- **O(n):** Diagonal straight line
- **O(n log n):** Slightly curved upward
- **O(n²):** Steep parabolic curve
- **O(2ⁿ):** Vertical explosion
**Crossover points:** Show where O(n log n) beats O(n²)

## 3. Data Structure Relationships
**Hierarchy:**
```
Data Structures
├─ Linear
│  ├─ Array (static)
│  ├─ Linked List (dynamic)
│  ├─ Stack (LIFO)
│  └─ Queue (FIFO)
├─ Hierarchical
│  ├─ Binary Tree
│  ├─ BST → AVL → Red-Black
│  ├─ B-Tree (multi-way)
│  └─ Heap (Binary, Binomial, Fibonacci)
├─ Graph
│  ├─ Adjacency Matrix O(V²)
│  └─ Adjacency List O(V+E)
└─ String
   ├─ Trie (prefix tree)
   └─ Suffix Tree/Array
```

## 4. Graph Algorithm Visualization

### BFS Traversal
```
Graph:     Queue:         Visited:
  A       [A]            {}
 ↙ ↘      [B,C]          {A}
 B   C    [C,D,E]        {A,B}
↓   ↓    [D,E,F]        {A,B,C}
D   E    ...
```
**Pattern:** Level by level, uses queue

### DFS Traversal
```
Graph:     Stack:         Path:
  A       [A]            A
 ↙ ↘      [C,B]          A→B
 B   C    [C,D]          A→B→D (backtrack)
↓   ↓    [C,E]          A→B→E (backtrack)
D   E    [C]            A→C...
```
**Pattern:** Go deep, backtrack, uses stack/recursion

### Dijkstra's Shortest Path
```
Step-by-step:
  [0]A --4-- B[4]
   |         |
   3         1
   |         |
   D[3] --2--E[5]

Processed order: A(0) → D(3) → B(4) → E(5)
```

## 5. Tree Structures

### Red-Black Tree Properties
```
      [B10]              B=Black, R=Red
     ↙    ↘
  [R5]    [B20]          Rules:
  ↙  ↘    ↙   ↘          1. Root is Black
[B2][B7][B15][B25]       2. Red → Black children
                         3. Same black-height
```

### B-Tree (order 3)
```
       [10|20]
      ↙   |    ↘
  [3|7] [13|17] [25|30]

Properties:
- Min degree t=2
- Max keys: 2t-1=3
- Min keys: t-1=1 (non-root)
```

### Heap Structure
```
       [2]           Min-Heap
      ↙   ↘          Parent ≤ Children
    [5]   [3]        Complete Binary Tree
   ↙  ↘   ↙
 [8]  [7][4]
```

## 6. Algorithm State Transitions

### Dynamic Programming State
```
Knapsack DP Table:
     w: 0  1  2  3  4  5
i=0:    0  0  0  0  0  0  (no items)
i=1:    0  0  v₁ v₁ v₁ v₁ (item 1)
i=2:    0  0  v₁ v₁ v₂ max(v₁,v₂)
...
Arrows show dependencies: dp[i][w] ← dp[i-1][w], dp[i-1][w-wt]
```

### Backtracking State Tree
```
N-Queens (4x4):
              [ ]
      ↙  ↓  ↓  ↘
   [Q...]  [.Q..] ...
     ↓       ↓
   [Q..]  [.Q..]  ← Valid partial
   [...Q] [...Q]  
     X      [....Q] ← Solution!
```

## 7. Divide and Conquer Illustration

### Merge Sort Recursion Tree
```
      [5,2,8,1,9,3,7,6]         n
         ↙        ↘
  [5,2,8,1]      [9,3,7,6]      n/2
    ↙    ↘        ↙    ↘
 [5,2] [8,1]   [9,3] [7,6]      n/4
  ↙ ↘   ↙ ↘     ↙ ↘   ↙ ↘
[5][2][8][1] [9][3][7][6]       1
  ↓ ↓   ↓ ↓     ↓ ↓   ↓ ↓
 [2,5] [1,8]   [3,9] [6,7]      Merge
    ↓      ↓       ↓      ↓
   [1,2,5,8]    [3,6,7,9]
         ↓          ↓
    [1,2,3,5,6,7,8,9]

Height: log n, Work per level: n → O(n log n)
```

## 8. Greedy vs DP Decision
```
Problem
   ↓
[Has Optimal Substructure?]
   ↓ Yes
[Has Greedy Choice Property?]
   ↙ Yes         ↘ No
GREEDY         DP
O(n log n)    O(n²) or higher
Example:       Example:
- MST          - 0/1 Knapsack
- Huffman      - LCS
- Activity     - Edit Distance
```

## 9. Graph Representations Comparison
```
Adjacency Matrix (V×V):
  A B C D
A[0 1 0 1]  Space: O(V²)
B[1 0 1 0]  Edge check: O(1)
C[0 1 0 1]  Iterate neighbors: O(V)
D[1 0 1 0]

Adjacency List:
A → B → D    Space: O(V+E)
B → A → C    Edge check: O(degree)
C → B → D    Iterate neighbors: O(degree)
D → A → C

Best for dense: Matrix
Best for sparse: List
```

## 10. Master Theorem Decision Tree
```
T(n) = aT(n/b) + f(n)
        ↓
Compare f(n) with n^(log_b a)
   ↙         ↓         ↘
f(n)=O(...)  f(n)=Θ(...)  f(n)=Ω(...)
c<log_b a    c=log_b a    c>log_b a
   ↓            ↓            ↓
CASE 1       CASE 2       CASE 3
Θ(n^log_b a) Θ(n^c log n) Θ(f(n))
```

---

**Use these diagrams to visualize and understand algorithm behavior!**

---

## 📑 Navigation

🏠 [Home](../README.md) | 📖 [Theory](../01_Theory/) | 📝 [MCQs](../02_MCQs/) | 🔢 [Numericals](../04_Numericals/)
