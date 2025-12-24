# Formula Sheet - Design and Analysis of Algorithms

## Time Complexity Formulas

### Summation Formulas
```
Σ(i=1 to n) 1 = n
Σ(i=1 to n) i = n(n+1)/2 = O(n²)
Σ(i=1 to n) i² = n(n+1)(2n+1)/6 = O(n³)
Σ(i=1 to n) i³ = [n(n+1)/2]² = O(n⁴)
Σ(i=0 to n) 2^i = 2^(n+1) - 1 = O(2ⁿ)
Σ(i=0 to n) x^i = (x^(n+1) - 1)/(x-1)
```

### Logarithm Formulas
```
log(ab) = log a + log b
log(a/b) = log a - log b
log(a^b) = b log a
log_a(b) = log b / log a = log_c(b) / log_c(a)
log_a(a) = 1
log_a(1) = 0
a^(log_b(c)) = c^(log_b(a))
```

### Master Theorem
For recurrence T(n) = aT(n/b) + f(n):
- **Case 1:** If f(n) = O(n^c) where c < log_b(a), then T(n) = Θ(n^(log_b a))
- **Case 2:** If f(n) = Θ(n^c) where c = log_b(a), then T(n) = Θ(n^c log n)
- **Case 3:** If f(n) = Ω(n^c) where c > log_b(a) and af(n/b) ≤ kf(n) for k<1, then T(n) = Θ(f(n))

### Common Recurrences
```
T(n) = T(n-1) + O(1) → O(n)
T(n) = T(n-1) + O(n) → O(n²)
T(n) = 2T(n/2) + O(1) → O(n)
T(n) = 2T(n/2) + O(n) → O(n log n)
T(n) = T(n/2) + O(1) → O(log n)
T(n) = T(n/2) + O(n) → O(n)
T(n) = 2T(n/2) + O(n²) → O(n²)
```

---

## Graph Algorithm Formulas

### Shortest Path
**Dijkstra's Algorithm:**
```
dist[v] = min(dist[v], dist[u] + weight(u,v))
Time: O((V+E) log V) with binary heap
```

**Bellman-Ford Algorithm:**
```
Relax all edges V-1 times
dist[v] = min(dist[v], dist[u] + weight(u,v))
Time: O(VE)
```

**Floyd-Warshall Algorithm:**
```
dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])
Time: O(V³)
```

### Minimum Spanning Tree
**Kruskal's MST Weight:**
```
MST_weight = Σ(weight of selected edges)
Time: O(E log E) for sorting
```

**Prim's MST:**
```
Time: O(E log V) with binary heap
      O(E + V log V) with Fibonacci heap
```

---

## Dynamic Programming Formulas

### 0/1 Knapsack
```
dp[i][w] = max(dp[i-1][w], value[i] + dp[i-1][w-weight[i]])
Time: O(nW), Space: O(nW) or O(W)
```

### Longest Common Subsequence
```
LCS[i][j] = LCS[i-1][j-1] + 1                if s1[i] = s2[j]
          = max(LCS[i-1][j], LCS[i][j-1])    otherwise
Time: O(mn)
```

### Matrix Chain Multiplication
```
m[i][j] = min(m[i][k] + m[k+1][j] + p[i-1] × p[k] × p[j])
Time: O(n³)
```

### Edit Distance
```
edit[i][j] = edit[i-1][j-1]                           if s1[i] = s2[j]
           = 1 + min(edit[i-1][j],                    (delete)
                     edit[i][j-1],                    (insert)
                     edit[i-1][j-1])                  (replace)
Time: O(mn)
```

---

## Sorting Algorithm Complexities

| Algorithm | Best | Average | Worst | Space |
|:---|:---:|:---:|:---:|:---:|
| Bubble Sort | Ω(n) | Θ(n²) | O(n²) | O(1) |
| Selection Sort | Ω(n²) | Θ(n²) | O(n²) | O(1) |
| Insertion Sort | Ω(n) | Θ(n²) | O(n²) | O(1) |
| Merge Sort | Ω(n log n) | Θ(n log n) | O(n log n) | O(n) |
| Quick Sort | Ω(n log n) | Θ(n log n) | O(n²) | O(log n) |
| Heap Sort | Ω(n log n) | Θ(n log n) | O(n log n) | O(1) |
| Counting Sort | Ω(n+k) | Θ(n+k) | O(n+k) | O(k) |
| Radix Sort | Ω(d(n+k)) | Θ(d(n+k)) | O(d(n+k)) | O(n+k) |

---

## Tree Height Formulas

### Binary Tree
```
Minimum height = ⌈log₂(n+1)⌉ (complete tree)
Maximum height = n (skewed tree)
```

### Red-Black Tree
```
Height ≤ 2 log₂(n+1)
Black-height ≥ height/2
```

### B-Tree
```
Height ≤ log_t((n+1)/2) where t = minimum degree
Maximum keys per node = 2t-1
Minimum keys per node = t-1 (except root)
```

---

## Probability & Randomization

### Expected Value
```
E[X] = Σ x_i × P(X = x_i)
```

### Linearity of Expectation
```
E[X + Y] = E[X] + E[Y] (even if not independent)
```

### QuickSort Average Case
```
E[comparisons] = 2n ln n ≈ 1.39n log₂ n
```

---

## String Matching

### Rabin-Karp Hash Function
```
hash(s) = (s[0] × p^(m-1) + s[1] × p^(m-2) + ... + s[m-1]) mod q
Rolling hash: hash_new = ((hash_old - s[i] × p^(m-1)) × p + s[i+m]) mod q
```

### KMP Failure Function
```
π[i] = length of longest proper prefix of pattern[0..i] that is also suffix
Time to compute: O(m)
```

---

## Amortized Analysis

### Aggregate Method
```
Amortized cost = Total cost of n operations / n
```

### Accounting Method
```
Amortized cost = Actual cost + Credit stored - Credit used
```

### Potential Method
```
Amortized cost = Actual cost + Φ(D_i) - Φ(D_{i-1})
where Φ is potential function
```

---

## NP-Completeness

### Polynomial Reduction
```
Problem A ≤_p Problem B means:
If B is polynomial, then A is polynomial
If A is NP-hard, then B is NP-hard
```

### Approximation Ratio
```
For minimization: ρ = ALG(I) / OPT(I) ≥ 1
For maximization: ρ = OPT(I) / ALG(I) ≥ 1
```

---

## Quick Reference Constants

```
e ≈ 2.71828
ln 2 ≈ 0.693
log₂ 10 ≈ 3.322
φ (golden ratio) ≈ 1.618
```

---

## 📑 Navigation

🏠 [Home](../README.md) | 📖 [Theory](../01_Theory/) | 📝 [MCQs](../02_MCQs/) | 📋 [Revision](../03_Revision/)

---

**Keep this formula sheet handy during problem-solving and exams!**
