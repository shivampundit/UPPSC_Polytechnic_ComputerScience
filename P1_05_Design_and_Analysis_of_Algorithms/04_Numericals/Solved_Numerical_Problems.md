# Solved Numerical Problems - Design and Analysis of Algorithms

## Problem 1: Time Complexity Analysis

**Question:** Find time complexity of:
```
for i = 1 to n:
    for j = i to n:
        print(i, j)
```

**Solution:**
- Outer loop: n iterations (i = 1, 2, ..., n)
- Inner loop: (n-i+1) iterations for each i
- Total: (n-1+1) + (n-2+1) + ... + (n-n+1) = n + (n-1) + ... + 1
- Sum = n(n+1)/2 = O(n²)

**Answer: O(n²)**

---

## Problem 2: Master Theorem Application

**Question:** Solve T(n) = 3T(n/4) + n log n

**Solution:**
- a = 3, b = 4, f(n) = n log n
- n^(log_b a) = n^(log_4 3) ≈ n^0.793
- Compare f(n) with n^0.793
- n log n = Ω(n^0.793) for any ε > 0
- Check regularity: 3(n/4 log(n/4)) ≤ k(n log n) for some k < 1
- 3(n/4)(log n - log 4) = (3/4)n log n - (3/4)n log 4 ≤ (3/4)n log n
- Regularity satisfied with k = 3/4

**Answer: T(n) = Θ(n log n) by Master Theorem Case 3**

---

## Problem 3: Dijkstra's Algorithm

**Question:** Find shortest paths from A in graph:
```
    A --4-- B --2-- C
    |       |       |
    3       1       5
    |       |       |
    D --2-- E --1-- F
```

**Solution:**
Initialize: dist[A]=0, others=∞
1. Process A: dist[B]=4, dist[D]=3
2. Process D: dist[E]=5
3. Process B: dist[E]=min(5,4+1)=5
4. Process E: dist[C]=min(∞,5+5)=10, dist[F]=6
5. Process C: dist[F]=min(6,10+1)=6
6. Process F: done

**Answer:**
- A→B: 4, A→C: 10, A→D: 3
- A→E: 5, A→F: 6

---

## Problem 4: 0/1 Knapsack DP

**Question:** Capacity W=5, Items: {(2,3), (3,4), (4,5), (5,6)}

**Solution:**
Build DP table dp[i][w]:
```
    w:  0  1  2  3  4  5
i=0:    0  0  0  0  0  0
i=1:    0  0  3  3  3  3
i=2:    0  0  3  4  4  7
i=3:    0  0  3  4  5  7
i=4:    0  0  3  4  5  7
```

**Answer: Maximum value = 7 (items 1 and 2)**

---

## Problem 5: N-Queens (4×4)

**Question:** Place 4 queens on 4×4 board

**Solution:**
Backtracking approach:
- Place Q1 at (0,0): Try Q2...
- Place Q1 at (0,1): Try Q2 at (1,3), Q3 at (2,0), Q4 at (3,2) ✓

**Answer: Solutions exist, e.g., (1,3,0,2) for columns**

---

**More problems available in practice sets!**
