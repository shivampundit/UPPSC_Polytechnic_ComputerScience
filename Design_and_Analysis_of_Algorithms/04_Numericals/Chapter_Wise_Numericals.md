# Chapter-Wise Numerical Problems - Design and Analysis of Algorithms

## Module 1: Algorithm Fundamentals

### Problem 1.1: Nested Loop Complexity
**Question:** Find time complexity:
```python
for i in range(n):
    for j in range(i, n):
        for k in range(j, n):
            print(i, j, k)
```
**Solution:**
- Outer loop: n iterations
- Middle loop: (n-i) iterations
- Inner loop: (n-j) iterations
- Total: Σ(i=0 to n-1) Σ(j=i to n-1) (n-j)
- = Σ(i=0 to n-1) [(n-i)(n-i+1)/2]
- ≈ n³/6 = O(n³)

**Answer: O(n³)**

### Problem 1.2: Recurrence with Substitution
**Question:** Solve T(n) = T(n-1) + n, T(1) = 1

**Solution:**
```
T(n) = T(n-1) + n
     = [T(n-2) + (n-1)] + n
     = T(n-2) + (n-1) + n
     = [T(n-3) + (n-2)] + (n-1) + n
     = T(1) + 2 + 3 + ... + n
     = 1 + n(n+1)/2 - 1
     = n(n+1)/2 = O(n²)
```
**Answer: Θ(n²)**

### Problem 1.3: Growth Function Proof
**Question:** Prove f(n) = 5n² + 3n + 2 = O(n²)

**Solution:**
Need to show: f(n) ≤ c·n² for n ≥ n₀
```
5n² + 3n + 2 ≤ 5n² + 3n² + 2n²  (for n ≥ 1)
             = 10n²
```
Choose c = 10, n₀ = 1
Thus f(n) = O(n²) with c=10, n₀=1 ✓

## Module 2: Advanced Data Structures

### Problem 2.1: Red-Black Tree Insertion
**Question:** Insert 10, 20, 30, 40, 50 into empty RB-Tree

**Solution:**
```
Insert 10: [B10]  (root is black)

Insert 20:
  [B10]
      ↘
     [R20]  (new nodes are red)

Insert 30: Violates red-red, rotate left at 10
  [B20]
  ↙   ↘
[R10] [R30]

Recolor: Root remains black, children recolored
  [B20]
  ↙   ↘
[B10] [B30]

Insert 40:
  [B20]
  ↙   ↘
[B10] [B30]
         ↘
        [R40]

Insert 50: Violates, rotate left at 30
     [B20]
    ↙    ↘
 [B10]   [B40]
         ↙   ↘
      [R30] [R50]

Recolor:
     [B20]
    ↙    ↘
 [B10]   [R40]
         ↙   ↘
      [B30] [B50]
```

### Problem 2.2: B-Tree Operations
**Question:** Insert 8,15,3,20,5,12,28,6 into B-Tree of order 3 (t=2)

**Solution:**
```
Order 3: max keys = 2t-1 = 3, min keys = t-1 = 1

Insert 8,15,3: [3|8|15]  (fits in one node)

Insert 20: Split required
      [8]
     ↙   ↘
  [3]    [15|20]

Insert 5,12:
       [8]
      ↙   ↘
  [3|5]  [12|15|20]

Insert 28: Right child splits
       [8|15]
      ↙  |   ↘
  [3|5][12][20|28]

Insert 6: Left child splits
        [8|15]
       ↙  |   ↘
   [5]  [12] [20|28]
   ↙ ↘
 [3] [6]
```

## Module 3: Divide and Conquer

### Problem 3.1: Merge Sort Trace
**Question:** Trace Merge Sort on [7,3,9,1,5]

**Solution:**
```
     [7,3,9,1,5]
       ↙      ↘
   [7,3,9]   [1,5]      Split
    ↙   ↘     ↙  ↘
 [7,3]  [9] [1]  [5]
  ↙ ↘
[7] [3]
  ↓  ↓
 [3,7]            Merge: compare 3<7
    ↓    ↓
  [3,7,9]          Merge: append 9
          ↓  ↓
        [1,5]      Merge: compare 1<5
     ↓         ↓
  [1,3,5,7,9]      Final merge
```
**Comparisons: 8, Time: O(n log n)**

### Problem 3.2: Master Theorem Applications
**Question:** Solve using Master Theorem:
a) T(n) = 4T(n/2) + n
b) T(n) = 4T(n/2) + n²
c) T(n) = 4T(n/2) + n³

**Solution:**
```
a) a=4, b=2, f(n)=n
   n^(log_b a) = n^(log_2 4) = n²
   f(n)=n = O(n²⁻ᵋ) for ε=1
   Case 1: T(n) = Θ(n²)

b) a=4, b=2, f(n)=n²
   n^(log_b a) = n²
   f(n)=n² = Θ(n²)
   Case 2: T(n) = Θ(n² log n)

c) a=4, b=2, f(n)=n³
   n^(log_b a) = n²
   f(n)=n³ = Ω(n²⁺ᵋ) for ε=1
   Check regularity: 4(n/2)³ = n³/2 ≤ cn³ for c=1/2<1 ✓
   Case 3: T(n) = Θ(n³)
```

### Problem 3.3: Strassen vs Naive Matrix Multiplication
**Question:** Calculate multiplications for 8×8 matrices

**Solution:**
```
Naive: n³ = 8³ = 512 multiplications

Strassen: T(n) = 7T(n/2) + O(n²)
         T(8) = 7T(4) + 64
         T(4) = 7T(2) + 16
         T(2) = 7T(1) + 4
         T(1) = 1

T(2) = 7(1) + 4 = 11
T(4) = 7(11) + 16 = 93
T(8) = 7(93) + 64 = 715

Wait, this is worse! Strassen beats naive at larger n (typically n>128)
For n=8: Naive is better
```

## Module 4: Greedy Algorithms

### Problem 4.1: Fractional Knapsack Detailed
**Question:** Capacity W=50
Items: (value, weight) = {(60,10), (100,20), (120,30)}

**Solution:**
```
Step 1: Calculate value/weight ratios
Item 1: 60/10 = 6.0
Item 2: 100/20 = 5.0
Item 3: 120/30 = 4.0

Step 2: Sort by ratio (descending)
Item 1 (6.0), Item 2 (5.0), Item 3 (4.0)

Step 3: Greedy selection
Take Item 1: weight=10, value=60, remaining=40
Take Item 2: weight=20, value=100, remaining=20
Take Item 3 (partial): weight=20/30 × 30 = 20, value=20/30 × 120 = 80

Total value = 60 + 100 + 80 = 240
Total weight = 10 + 20 + 20 = 50 ✓
```
**Answer: 240**

### Problem 4.2: Prim's MST Algorithm
**Question:** Find MST using Prim's
```
     A --2-- B
     | \     |
     6  3    5
     |    \  |
     C --4-- D
```

**Solution:**
```
Start from A:
Step 1: Add A to MST, edges: {(A,B,2), (A,C,6), (A,D,3)}
        Pick min: (A,B,2)
        MST = {A,B}, cost = 2

Step 2: Edges: {(A,C,6), (A,D,3), (B,D,5)}
        Pick min: (A,D,3)
        MST = {A,B,D}, cost = 5

Step 3: Edges: {(A,C,6), (D,C,4)}
        Pick min: (D,C,4)
        MST = {A,B,D,C}, cost = 9

MST edges: (A,B), (A,D), (D,C)
Total weight: 9
```

### Problem 4.3: Dijkstra's Algorithm
**Question:** Shortest paths from A
```
    A --4-- B --2-- C
    |       |       |
    3       1       5
    |       |       |
    D --2-- E --1-- F
```

**Solution:**
```
Initialize: dist[A]=0, others=∞
           visited={}

Iteration 1: Pick A (dist=0)
  Update: dist[B]=4, dist[D]=3
  visited={A}

Iteration 2: Pick D (dist=3)
  Update: dist[E]=min(∞, 3+2)=5
  visited={A,D}

Iteration 3: Pick B (dist=4)
  Update: dist[C]=min(∞, 4+2)=6
          dist[E]=min(5, 4+1)=5 (no change)
  visited={A,D,B}

Iteration 4: Pick E (dist=5)
  Update: dist[F]=min(∞, 5+1)=6
  visited={A,D,B,E}

Iteration 5: Pick C (dist=6)
  Update: dist[F]=min(6, 6+5)=6 (no change)
  visited={A,D,B,E,C}

Iteration 6: Pick F (dist=6)
  visited={A,D,B,E,C,F} - Done

Shortest distances from A:
A→B: 4, A→C: 6, A→D: 3, A→E: 5, A→F: 6
```

## Module 5: Dynamic Programming

### Problem 5.1: 0/1 Knapsack Complete
**Question:** Capacity W=7
Items: {(value, weight)} = {(1,1), (4,3), (5,4), (7,5)}

**Solution:**
```
DP table dp[i][w]:
    w: 0  1  2  3  4  5  6  7
i=0:   0  0  0  0  0  0  0  0  (no items)
i=1:   0  1  1  1  1  1  1  1  (item 1: v=1,w=1)
i=2:   0  1  1  4  5  5  5  5  (item 2: v=4,w=3)
i=3:   0  1  1  4  5  6  6  9  (item 3: v=5,w=4)
i=4:   0  1  1  4  5  7  8  9  (item 4: v=7,w=5)

Recurrence:
dp[i][w] = max(dp[i-1][w],              // don't take
               v[i] + dp[i-1][w-wt[i]])  // take if w≥wt[i]

Example: dp[2][4] = max(dp[1][4]=1, v[2]+dp[1][1]=4+1=5) = 5

Backtrack to find items:
Start at dp[4][7]=9
Check dp[3][7]=9, same → skip item 4
Check dp[2][7]=5≠9 → took item 3, go to dp[2][7-4]=dp[2][3]
Check dp[1][3]=1≠4 → took item 2, go to dp[1][3-3]=dp[1][0]

Selected: Items 2 and 3
Total: v=4+5=9, w=3+4=7 ✓
```
**Answer: Maximum value = 9 with items {2,3}**

### Problem 5.2: Longest Common Subsequence
**Question:** Find LCS of "AGGTAB" and "GXTXAYB"

**Solution:**
```
DP table:
       "" G X T X A Y B
    "" 0  0 0 0 0 0 0 0
    A  0  0 0 0 0 1 1 1
    G  0  1 1 1 1 1 1 1
    G  0  1 1 1 1 1 1 1
    T  0  1 1 2 2 2 2 2
    A  0  1 1 2 2 3 3 3
    B  0  1 1 2 2 3 3 4

Recurrence:
if s1[i]=s2[j]: lcs[i][j] = 1 + lcs[i-1][j-1]
else: lcs[i][j] = max(lcs[i-1][j], lcs[i][j-1])

Backtrack from lcs[6][7]=4:
B=B → include 'B', go to [5][6]
A=A → include 'A', go to [4][5]
T=T → include 'T', go to [3][3]
G=G → include 'G', go to [1][0]

LCS = "GTAB" (length 4)
```

### Problem 5.3: Floyd-Warshall APSP
**Question:** Find all-pair shortest paths
```
Graph adjacency matrix (∞ = no edge):
     A   B   C   D
A [  0   3   ∞   7 ]
B [  8   0   2   ∞ ]
C [  5   ∞   0   1 ]
D [  2   ∞   ∞   0 ]
```

**Solution:**
```
Initial dist = adjacency matrix

k=A: Check if path via A is shorter
dist[B][C] = min(∞, dist[B][A]+dist[A][C]) = min(∞, 8+∞) = ∞
dist[C][B] = min(∞, dist[C][A]+dist[A][B]) = min(∞, 5+3) = 8
dist[D][B] = min(∞, dist[D][A]+dist[A][B]) = min(∞, 2+3) = 5
dist[D][C] = min(∞, dist[D][A]+dist[A][C]) = min(∞, 2+∞) = ∞
... (update all pairs)

k=B: Check paths via B...
k=C: Check paths via C...
k=D: Check paths via D...

Final shortest distance matrix:
     A   B   C   D
A [  0   3   5   6 ]
B [  5   0   2   3 ]
C [  3   6   0   1 ]
D [  2   5   7   0 ]
```

## Module 6: Backtracking

### Problem 6.1: 4-Queens Complete Solution
**Question:** Place 4 queens on 4×4 board

**Solution:**
```
State space tree:
Row 0: Try col 0
  [Q . . .]
  Row 1: col 0 blocked, try col 1 blocked, try col 2
    [Q . . .]
    [. . Q .]
    Row 2: all blocked → BACKTRACK

Row 0: Try col 1
  [. Q . .]
  Row 1: col 0 blocked, col 1 blocked, col 2 blocked, try col 3
    [. Q . .]
    [. . . Q]
    Row 2: try col 0
      [. Q . .]
      [. . . Q]
      [Q . . .]
      Row 3: try col 2
        [. Q . .]
        [. . . Q]
        [Q . . .]
        [. . Q .] ✓ SOLUTION FOUND!

Solution 1: Queen positions (row, col):
(0,1), (1,3), (2,0), (3,2)

Board:
. Q . .
. . . Q
Q . . .
. . Q .

Solution 2 (mirror): (0,2), (1,0), (2,3), (3,1)
Total 2 distinct solutions for 4-Queens
```

### Problem 6.2: Subset Sum
**Question:** Find all subsets of {3,5,7,2} that sum to 10

**Solution:**
```
Backtracking tree:
             { }
      ↙    ↙     ↘      ↘
   {3}   {5}    {7}    {2}
   ↙ ↘    ↙ ↘    ↓      ↓
{3,5}{3,7}{5,7}{5,2} {7,2} {2}
  ↓    ↓    X    X     X    ...
{3,5,2} ✓
  8     10   12   7    9

Pruning: If current_sum > target, prune

Exploration:
Include 3: sum=3
  Include 5: sum=8
    Include 7: sum=15 > 10 → prune
    Include 2: sum=10 ✓ → {3,5,2}
  Include 7: sum=10 ✓ → {3,7}
  Include 2: sum=5
    (no more elements)
Include 5: sum=5
  Include 7: sum=12 > 10 → prune
  Include 2: sum=7
    (no more)
...

Solutions: {3,5,2}, {3,7}
```

## Module 7: Advanced Topics

### Problem 7.1: Fast Exponentiation
**Question:** Calculate 3^10 mod 1000 using fast exponentiation

**Solution:**
```
Algorithm: Binary exponentiation
10 in binary = 1010

3^1 mod 1000 = 3
3^2 mod 1000 = 9
3^4 mod 1000 = 81
3^8 mod 1000 = 6561 mod 1000 = 561

3^10 = 3^8 × 3^2  (10 = 1010₂ = 8+2)
     = 561 × 9 mod 1000
     = 5049 mod 1000
     = 49

Steps: Only 4 multiplications vs 9 for naive!
```

### Problem 7.2: String Matching - KMP
**Question:** Find pattern "ABABC" in text "ABABDABACDABABCABAB"

**Solution:**
```
Step 1: Build failure function π
Pattern: A B A B C
π:       0 0 1 2 0

π[i] = length of longest proper prefix that is also suffix
A: 0 (no proper prefix)
AB: 0 (A ≠ B)
ABA: 1 (A = A)
ABAB: 2 (AB = AB)
ABABC: 0 (ABAB ≠ C, ABA ≠ BC, ...)

Step 2: Search
Text:    A B A B D A B A C D A B A B C A B A B
Pattern: A B A B C
         ✓ ✓ ✓ ✓ X (mismatch at D)
         Shift by π[3]=2
           Pattern:   A B A B C
                      ✓ X (mismatch)
              ...
         Found at position 10!

Comparisons: ~12 vs ~20 for naive
```

---

**Practice these detailed solutions to master algorithmic problem-solving!**

---

## 📑 Navigation

🏠 [Home](../README.md) | 📖 [Theory](../01_Theory/) | 📝 [MCQs](../02_MCQs/) | 📋 [Revision](../03_Revision/)
