# Chapter 26: Knapsack Problem (Dynamic Programming)

## 1. Chapter Objective
To master the 0/1 Knapsack problem using dynamic programming, understand its DP formulation, analyze complexity, implement optimized solutions, and apply it to resource allocation and optimization problems.

## 2. Syllabus Coverage
* **Topic:** Knapsack Problem (Dynamic Programming)
* **Module:** 05 (Dynamic Programming)

## 3. Conceptual Introduction
The 0/1 Knapsack problem is one of the most fundamental optimization problems in computer science, demonstrating the power of dynamic programming for solving NP-hard problems optimally for small to medium inputs.

* **The Big Picture:** Classic DP problem that appears in resource allocation, budgeting, cutting stock, and cargo loading problems.
* **Why It Matters:** Teaches core DP principles (optimal substructure, overlapping subproblems) and has direct real-world applications.

## 4. Core Theory Explanation

### A. Problem Definition

**0/1 Knapsack Problem:**
- **Input:** 
  - n items, each with weight w[i] and value v[i]
  - Knapsack capacity W
- **Output:** Maximum value achievable by selecting items without exceeding capacity
- **Constraint:** Each item can be taken 0 or 1 times (cannot fractionate)

**Example:**
\`\`\`
Items: (weight, value)
Item 1: (2, 12)
Item 2: (1, 10)
Item 3: (3, 20)
Item 4: (2, 15)
Capacity W = 5

Question: Which items to pick to maximize value?
\`\`\`

### B. Why Not Greedy?

**Greedy approaches fail** for 0/1 Knapsack because local optimal choices don't guarantee global optimum.

**Counterexample:**
\`\`\`
Items: (weight, value, ratio=v/w)
Item 1: (10, 60, 6.0)
Item 2: (20, 100, 5.0)  
Item 3: (30, 120, 4.0)
Capacity W = 50

Greedy by ratio: Item 1 (w=10), then Item 2 (w=20), total w=30 < 50
Can add more? No item fits! Value = 160

Greedy by value: Item 3 (w=30), then Item 2? No, w=50. Value = 120  
Or Items 2,3? w=50, value = 220

Optimal: Items 2 + 3 (w=20+30=50, v=100+120=220) ✓
\`\`\`

Bottom line: Need to explore multiple combinations → Dynamic Programming!

### C. Recursive Solution (Brute Force)

**Recursive formulation:**
For each item, we have 2 choices:
1. Include it (if weight allows)
2. Exclude it

\`\`\`
Algorithm Knapsack_Recursive(i, W)
// Returns max value achievable with items 0..i-1 and capacity W

if i == 0 or W == 0:
    return 0

if w[i-1] > W:
    // Item doesn't fit, skip it
    return Knapsack_Recursive(i-1, W)
else:
    // Max of including or excluding item i-1
    include = v[i-1] + Knapsack_Recursive(i-1, W - w[i-1])
    exclude = Knapsack_Recursive(i-1, W)
    return max(include, exclude)
\`\`\`

**Complexity:**
- **Time:** O(2^n) - exponential, explores all subsets
- **Space:** O(n) - recursion depth

**Problem:** Recomputes same subproblems multiple times!

### D. Dynamic Programming Solution

**DP Formulation:**
Let \`dp[i][w]\` = maximum value achievable using items 0..i-1 with capacity w

**Recurrence Relation:**
\`\`\`
dp[0][w] = 0  for all w (no items → value = 0)
dp[i][0] = 0  for all i (no capacity → value = 0)

For i = 1 to n, w = 1 to W:
    if w[i-1] > w:
        dp[i][w] = dp[i-1][w]  // Item doesn't fit
    else:
        dp[i][w] = max(
            dp[i-1][w],                 // Exclude item i-1
            v[i-1] + dp[i-1][w-w[i-1]]  // Include item i-1
        )
\`\`\`

**Algorithm:**
\`\`\`
Algorithm Knapsack_DP(n, W, weights[], values[])
Input: n items with weights and values, capacity W
Output: Maximum value achievable

1. Create table dp[n+1][W+1]

2. Initialize:
   for i = 0 to n:
       dp[i][0] = 0
   for w = 0 to W:
       dp[0][w] = 0

3. Fill table:
   for i = 1 to n:
       for w = 1 to W:
           if weights[i-1] > w:
               dp[i][w] = dp[i-1][w]
           else:
               include = values[i-1] + dp[i-1][w - weights[i-1]]
               exclude = dp[i-1][w]
               dp[i][w] = max(include, exclude)

4. Return dp[n][W]
\`\`\`

**Complexity:**
- **Time:** O(nW) - pseudo-polynomial (depends on W, not just n)
- **Space:** O(nW) - DP table

### E. Example Trace

**Input:**
\`\`\`
n = 4 items
weights = [2, 1, 3, 2]
values  = [12, 10, 20, 15]
W = 5
\`\`\`

**DP Table Construction:**
\`\`\`
      w=0  w=1  w=2  w=3  w=4  w=5
i=0    0    0    0    0    0    0
i=1    0    0   12   12   12   12   (item 1: w=2, v=12)
i=2    0   10   12   22   22   22   (item 2: w=1, v=10)
i=3    0   10   12   22   30   32   (item 3: w=3, v=20)
i=4    0   10   15   22   27   37   (item 4: w=2, v=15)
\`\`\`

**Key transitions:**
- \`dp[2][3]\`: max(dp[1][3]=12, v[2]+dp[1][2]=10+12=22) = 22
- \`dp[3][5]\`: max(dp[2][5]=22, v[3]+dp[2][2]=20+12=32) = 32
- \`dp[4][5]\`: max(dp[3][5]=32, v[4]+dp[3][3]=15+22=37) = 37

**Answer:** Maximum value = 37

### F. Reconstructing Solution (Which Items?)

**Traceback algorithm:**
\`\`\`
Algorithm Find_Items(dp[][], n, W, weights[])
items_selected = []
i = n
w = W

while i > 0 and w > 0:
    if dp[i][w] != dp[i-1][w]:
        // Item i-1 was included
        items_selected.append(i-1)
        w = w - weights[i-1]
    i = i - 1

return items_selected
\`\`\`

**For our example:**
- \`dp[4][5]=37 ≠ dp[3][5]=32\` → Item 4 included, w=5-2=3
- \`dp[3][3]=22 = dp[2][3]=22\` → Item 3 not included
- \`dp[2][3]=22 ≠ dp[1][3]=12\` → Item 2 included, w=3-1=2
- \`dp[1][2]=12 ≠ dp[0][2]=0\` → Item 1 included, w=2-2=0

**Selected items:** 1, 2, 4 (values: 12+10+15=37) ✓

### G. Space Optimization

**Observation:** Only need previous row to compute current row!

**Optimized to O(W) space:**
\`\`\`
Algorithm Knapsack_Space_Optimized(n, W, weights[], values[])
dp = array of size [W+1], initialized to 0

for i = 1 to n:
    // Traverse backwards to avoid overwriting values we need
    for w = W down to weights[i-1]:
        dp[w] = max(dp[w], values[i-1] + dp[w - weights[i-1]])

return dp[W]
\`\`\`

**Why backward?**
- Forward: \`dp[w]\` might use already-updated \`dp[w-weight]\` (wrong!)
- Backward: Always uses previous iteration's values (correct!)

## 5. Definitions & Key Terminology

| Term | Definition |
|:---|:---|
| **0/1 Knapsack** | Optimization problem where each item is taken entirely or not at all |
| **Fractional Knapsack** | Variant where items can be fractioned (solvable by greedy) |
| **Pseudo-Polynomial** | Algorithm whose complexity depends on numeric value (W), not input size |
| **Optimal Substructure** | Optimal solution contains optimal solutions to subproblems |
| **Overlapping Subproblems** | Same subproblems computed multiple times in recursion |

## 6. Visual Learning

**TABLE: Knapsack Variants**
| Variant | Each Item | Method | Complexity |
|:---|:---|:---|:---|
| **0/1 Knapsack** | Take 0 or 1 times | Dynamic Programming | O(nW) |
| **Fractional Knapsack** | Can take fractions | Greedy (by value/weight) | O(n log n) |
| **Unbounded Knapsack** | Unlimited copies | DP (different recurrence) | O(nW) |
| **Bounded Knapsack** | Limited copies | DP with quantities | O(nWk) |

## 7. Important Properties

1. **NP-Hard:** No known polynomial-time exact algorithm in n
2. **Pseudo-Polynomial:** DP runs in O(nW), polynomial in n and W
3. **FPTAS Exists:** Fully polynomial-time approximation scheme available
4. **Greedy Fails:** Local optimal choices don't guarantee global optimum
5. **Memoization Works:** Top-down DP is equally efficient

## 8. Solved Examples

**Example 1: Small Instance**

**Input:**
\`\`\`
weights = [1, 2, 3]
values  = [10, 15, 40]
W = 6
\`\`\`

**Solution:**
\`\`\`
DP table:
      0  1  2  3  4  5  6
  0   0  0  0  0  0  0  0
  1   0 10 10 10 10 10 10
  2   0 10 15 25 25 25 25
  3   0 10 15 40 50 55 65
\`\`\`

**Answer:** 65 (all items: 1+2+3=6, value=10+15+40=65)

**Example 2: Not All Items**

**Input:**
\`\`\`
weights = [5, 4, 3, 2]
values  = [10, 40, 30, 20]
W = 7
\`\`\`

**Optimal:** Items 2,3 (w=4+3=7, v=40+30=70)

## 9. Lecturer Notes

* **Analogy:** Packing a suitcase for vacation - maximize value of items within weight limit
* **Common Mistakes:**
  - Thinking greedy works (it doesn't!)
  - Wrong loop direction in space-optimized version
  - Off-by-one errors in array indexing (dp[i] refers to first i items)
* **Teaching Tip:** Show DP table filling live to demonstrate how subproblems combine

## 10. Exam-Oriented Highlights

* **V. Imp:** Complete DP formulation and recurrence relation
* **V. Imp:** Time and space complexity analysis
* **V. Imp:** Algorithm pseudocode with explanation
* **V. Imp:** Why greedy fails for 0/1 knapsack
* **Imp:** Traceback for finding which items are selected
* **Imp:** Space optimization to O(W)

## 11. Practice Problems

**Problem 1:** Subset Sum (special case where v[i] = w[i])
**Problem 2:** Target Sum (assign +/- to numbers to reach target)
**Problem 3:** Partition Equal Subset Sum
**Problem 4:** Knapsack with duplicate items (unbounded)

## 12. Real-World Applications

1. **Resource Allocation:** Limited budget across projects
2. **Cargo Loading:** Maximize value in aircraft/ship
3. **Portfolio Optimization:** Select investments with capital constraint
4. **Cutting Stock Problem:** Minimize waste when cutting materials
5. **Memory Management:** Loading programs into limited RAM

## 13. Summary

- **0/1 Knapsack:** Classic optimization problem, NP-hard
- **DP Solution:** O(nW) time and space, pseudo-polynomial
- **Key Insight:** Greedy fails; need to consider all possibilities via DP
- **Optimal Substructure:** dp[i][w] depends on dp[i-1][w'] for w' ≤ w
- **Practical:** Space can be optimized to O(W)
- **Extensions:** Fractional, unbounded, bounded variants

---

## 📑 Navigation

⬅️ [Previous: Chapter 25 - Dynamic Programming Introduction](Chapter_25_Dynamic_Programming_Introduction.md) | 🏠 [Home](../../README.md) | ➡️ [Next: Chapter 27 - All Pair Shortest Paths](Chapter_27_All_Pair_Shortest_Paths.md)

---

**Master 0/1 Knapsack - the quintessential DP problem!**
