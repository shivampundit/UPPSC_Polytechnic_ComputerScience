# Chapter 35: Sum of Subsets - MCQs

## Level 1: Basic / Conceptual

**Q1. What is the Sum of Subsets problem?**

A. Finding the maximum sum of any subset  
B. Finding a subset whose sum equals a target value  
C. Finding all possible subset sums  
D. Summing all elements in a set

**Correct Answer:** B  
**Explanation:**  
Sum of Subsets (Subset Sum) asks: given a set of integers and target T, find a subset that sums exactly to T.  
**Difficulty Level:** Easy

---

**Q2. The Sum of Subsets problem is:**

A. P problem  
B. NP-Complete problem  
C. Solvable in O(n) time  
D. Solvable in O(log n) time

**Correct Answer:** B  
**Explanation:**  
Subset Sum is NP-Complete: verification is polynomial, but finding a solution requires exponential search in worst case.  
**Difficulty Level:** Easy

---

**Q3. The brute force approach for Sum of Subsets has time complexity:**

A. O(n)  
B. O(n²)  
C. O(2^n)  
D. O(n!)

**Correct Answer:** C  
**Explanation:**  
Brute force examines all 2^n possible subsets to check which sum to the target, giving O(2^n) complexity.  
**Difficulty Level:** Easy

---

**Q4. The dynamic programming approach for Subset Sum with n elements and target S has complexity:**

A. O(n)  
B. O(n²)  
C. O(nS)  
D. O(n!)

**Correct Answer:** C  
**Explanation:**  
DP creates a table dp[i][s] for i items and sum s, requiring O(n × S) time and space (pseudo-polynomial).  
**Difficulty Level:** Easy

---

**Q5. Subset Sum DP is called "pseudo-polynomial" because:**

A. It's truly polynomial  
B. Complexity depends on numeric value S, not input size  
C. It's exponential  
D. It's constant time

**Correct Answer:** B  
**Explanation:**  
O(nS) is polynomial in n and S, but S can be exponential in input size (bits to represent S), making it pseudo-polynomial.  
**Difficulty Level:** Easy

---

**Q6. In backtracking for Subset Sum, we prune when:**

A. Current sum exceeds target  
B. Current sum plus all remaining elements < target  
C. Both A and B  
D. Never prune

**Correct Answer:** C  
**Explanation:**  
Pruning occurs when current sum > target (overshoot) or current sum + remaining sum < target (can't reach target).  
**Difficulty Level:** Easy

---

**Q7. For Subset Sum with set {1, 2, 3} and target 4, valid solutions are:**

A. {1, 2}  
B. {1, 3}  
C. {1, 3} only  
D. Both {1, 3} and {4} if 4 were in set

**Correct Answer:** B  
**Explanation:**  
From {1, 2, 3}, only subset {1, 3} sums to 4. Note {1, 2} sums to 3, not 4.  
**Difficulty Level:** Easy

---

**Q8. The "meet-in-the-middle" algorithm for Subset Sum has complexity:**

A. O(n)  
B. O(2^(n/2))  
C. O(2^n)  
D. O(n²)

**Correct Answer:** B  
**Explanation:**  
Meet-in-the-middle splits set into two halves, generates all 2^(n/2) sums for each, then searches for complementary pairs, giving O(2^(n/2)) time.  
**Difficulty Level:** Easy

---

**Q9. If all elements in the set are positive and target is negative, the answer is:**

A. Always exists  
B. Never exists (no solution)  
C. Depends on specific values  
D. Multiple solutions exist

**Correct Answer:** B  
**Explanation:**  
With all positive elements, any subset sum is non-negative, so a negative target is impossible to achieve.  
**Difficulty Level:** Easy

---

**Q10. The space complexity of standard DP for Subset Sum is:**

A. O(n)  
B. O(S)  
C. O(nS)  
D. O(2^n)

**Correct Answer:** C  
**Explanation:**  
Standard DP maintains a 2D table dp[n+1][S+1], requiring O(nS) space. Space-optimized version uses O(S).  
**Difficulty Level:** Easy

## Level 2: Intermediate / Application

**Q11. In DP for Subset Sum, dp[i][s] represents:**

A. Number of ways to sum to s using first i items  
B. Whether it's possible to sum to s using first i items  
C. Maximum sum using first i items  
D. Minimum sum using first i items

**Correct Answer:** B  
**Explanation:**  
dp[i][s] is boolean: true if we can achieve sum s using elements from first i items, false otherwise.  
**Difficulty Level:** Medium

---

**Q12. The recurrence for Subset Sum DP is:**

A. dp[i][s] = dp[i-1][s] OR dp[i-1][s-arr[i]]  
B. dp[i][s] = dp[i-1][s] + dp[i-1][s-arr[i]]  
C. dp[i][s] = max(dp[i-1][s], dp[i-1][s-arr[i]])  
D. dp[i][s] = dp[i-1][s] * dp[i-1][s-arr[i]]

**Correct Answer:** A  
**Explanation:**  
dp[i][s] = true if we can achieve s without arr[i] (dp[i-1][s]) OR by including arr[i] (dp[i-1][s-arr[i]]).  
**Difficulty Level:** Medium

---

**Q13. Space-optimized DP for Subset Sum uses:**

A. Two 1D arrays of size S  
B. One 1D array of size S, processed right-to-left  
C. No extra space  
D. O(2^n) space

**Correct Answer:** B  
**Explanation:**  
Processing the DP array from right to left (s = S down to arr[i]) allows reusing single array, reducing space to O(S).  
**Difficulty Level:** Medium

---

**Q14. For set {3, 5, 7, 10} and target 15, backtracking first explores (starting with element 3):**

A. {3}, then {3,5}, then {3,5,7}  
B. {3,5,7} immediately  
C. Random order  
D. Always {10} first

**Correct Answer:** A  
**Explanation:**  
Backtracking incrementally builds subsets: tries {3}, then adds 5 to get {3,5}, then tries adding 7, backtracking when needed.  
**Difficulty Level:** Medium

---

**Q15. If elements can be used multiple times (unbounded), the problem becomes:**

A. Easier (polynomial)  
B. Unbounded Subset Sum / Coin Change  
C. Impossible  
D. Same difficulty

**Correct Answer:** B  
**Explanation:**  
Allowing repetition creates the Unbounded Subset Sum or Coin Change problem, solvable in O(nS) time with modified DP.  
**Difficulty Level:** Medium

---

**Q16. Meet-in-the-middle splits {1,2,3,4,5,6} into:**

A. {1,2,3} and {4,5,6}  
B. Random splits  
C. {1,6} and {2,3,4,5}  
D. Cannot be split

**Correct Answer:** A  
**Explanation:**  
Meet-in-the-middle divides the set into two equal (or nearly equal) halves for balanced computation.  
**Difficulty Level:** Medium

---

**Q17. After generating sums for one half in meet-in-the-middle, we:**

A. Discard them  
B. Sort and search for target - sum_from_half1 in half2's sums  
C. Add all sums  
D. Randomly combine

**Correct Answer:** B  
**Explanation:**  
Generate all sums S1 from half1, sort them. For each sum s2 in half2, binary search for (target - s2) in S1.  
**Difficulty Level:** Medium

---

**Q18. The Partition Problem (split set into two equal-sum subsets) reduces to:**

A. Subset Sum with target = total_sum / 2  
B. TSP  
C. Graph coloring  
D. Sorting

**Correct Answer:** A  
**Explanation:**  
Partition asks if we can achieve sum = total/2. If yes, remaining elements also sum to total/2, creating equal partition.  
**Difficulty Level:** Medium

---

**Q19. For Subset Sum with negative numbers, we:**

A. Cannot use DP  
B. Shift all values by adding abs(min_element) to make non-negative  
C. Use only backtracking  
D. Problem becomes trivial

**Correct Answer:** B  
**Explanation:**  
Shift all elements by adding |minimum element| to make them non-negative, adjust target accordingly, then apply standard DP.  
**Difficulty Level:** Medium

---

**Q20. To count the NUMBER of subsets summing to target (not just existence), DP becomes:**

A. Impossible  
B. dp[i][s] stores count instead of boolean  
C. Same as before  
D. Requires exponential time

**Correct Answer:** B  
**Explanation:**  
Change dp[i][s] to store count: dp[i][s] = dp[i-1][s] + dp[i-1][s-arr[i]], summing ways instead of OR-ing booleans.  
**Difficulty Level:** Medium

## Level 3: Advanced / Analytical

**Q21. To prove Subset Sum is NP-Complete, we reduce from:**

A. 3-SAT or Vertex Cover  
B. Sorting  
C. Matrix multiplication  
D. Graph connectivity

**Correct Answer:** A  
**Explanation:**  
Subset Sum NP-completeness proof typically reduces from 3-SAT or shows it's equivalent to other known NP-Complete problems like Vertex Cover.  
**Difficulty Level:** Hard

---

**Q22. The Subset Sum problem with target T and maximum element M can be solved in time:**

A. O(2^n) always  
B. O(nT) if T is small, O(2^(n/2)) if T is large  
C. O(n) always  
D. O(n log n)

**Correct Answer:** B  
**Explanation:**  
Choose between DP O(nT) for small T or meet-in-the-middle O(2^(n/2)) for large T, selecting the better complexity.  
**Difficulty Level:** Hard

---

**Q23. For Subset Sum with sorted positive integers and target T, if arr[0] > T, then:**

A. No solution exists  
B. Solution always exists  
C. Continue checking  
D. Multiple solutions guaranteed

**Correct Answer:** A  
**Explanation:**  
If the smallest element exceeds target (all positive, sorted), no subset can sum to T, allowing immediate termination.  
**Difficulty Level:** Hard

---

**Q24. The approximation version of Subset Sum (find subset sum closest to T) is:**

A. NP-Complete  
B. Has FPTAS (Fully Polynomial Time Approximation Scheme)  
C. Polynomial-time solvable exactly  
D. Undecidable

**Correct Answer:** B  
**Explanation:**  
Subset Sum has an FPTAS: for any ε > 0, find solution within (1+ε) factor of optimal in time polynomial in n and 1/ε.  
**Difficulty Level:** Hard

---

**Q25. In the "difference" variant (minimize |S1_sum - S2_sum| partitioning set), we:**

A. Use standard Subset Sum DP with target = total/2  
B. Try all possible sums up to total/2 and find closest achievable  
C. Use greedy approach  
D. Cannot solve

**Correct Answer:** B  
**Explanation:**  
Run DP to find all achievable sums up to total_sum/2, select the largest achievable sum ≤ total/2, minimizing difference.  
**Difficulty Level:** Hard

---

**Q26. The "Equal Sum Partition" problem (partition into k equal-sum subsets) is:**

A. Polynomial for k=2  
B. NP-Complete for k≥3  
C. NP-Complete for all k≥2  
D. Always polynomial

**Correct Answer:** C  
**Explanation:**  
Even for k=2, Equal Sum Partition (Partition Problem) is NP-Complete. For k≥3, it remains or becomes harder.  
**Difficulty Level:** Hard

---

**Q27. Subset Sum on a quantum computer using Grover's algorithm achieves:**

A. O(n) time  
B. O(2^(n/2)) time  
C. Polynomial time  
D. No improvement

**Correct Answer:** B  
**Explanation:**  
Grover's algorithm provides quadratic speedup for unstructured search, reducing brute force from O(2^n) to O(2^(n/2)), matching meet-in-the-middle classical.  
**Difficulty Level:** Hard

---

**Q28. The "subset sum ratio" problem (find subset with sum closest to α × total_sum) for irrational α is:**

A. Easier than standard Subset Sum  
B. Same difficulty  
C. Harder, potentially undecidable for some α  
D. Polynomial-time solvable

**Correct Answer:** B  
**Explanation:**  
Ratio variant is essentially equivalent to Subset Sum in complexity; specifying target as α × total doesn't fundamentally change NP-completeness.  
**Difficulty Level:** Hard

---

**Q29. In DP Subset Sum, to reconstruct the actual subset (not just existence), we:**

A. Cannot reconstruct  
B. Backtrack through DP table checking which choices led to solution  
C. Need separate O(2^n) search  
D. Guess randomly

**Correct Answer:** B  
**Explanation:**  
Starting from dp[n][T], backtrack: if dp[i][s] came from dp[i-1][s-arr[i]], include arr[i]; otherwise, exclude. Reconstruct in O(n) time.  
**Difficulty Level:** Hard

---

**Q30. The density of a Subset Sum instance, d = n / log₂(max element), affects hardness:**

A. Low density (d<1) is easier (LLL algorithm)  
B. High density is easier  
C. Density doesn't matter  
D. All densities are equivalent

**Correct Answer:** A  
**Explanation:**  
Low-density Subset Sum (d < 1) can be solved in polynomial time using lattice basis reduction (LLL algorithm); high-density remains hard.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 34](Chapter_34_Hamiltonian_Cycles.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 36](Chapter_36_Branch_and_Bound.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
