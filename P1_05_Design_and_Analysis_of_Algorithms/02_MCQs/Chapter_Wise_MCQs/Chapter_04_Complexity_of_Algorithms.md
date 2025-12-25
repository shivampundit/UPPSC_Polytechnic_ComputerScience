# Chapter 04: Complexity of Algorithms - MCQs

## Level 1: Basic / Conceptual

**Q1. Time complexity of an algorithm is measured by:**

A. Amount of memory used  
B. Number of basic operations executed  
C. Size of input data  
D. Programming language used

**Correct Answer:** B  
**Explanation:**  
Time complexity measures the number of basic (primitive) operations executed as a function of input size. It's independent of actual clock time, hardware, or language. Space complexity measures memory usage.  
**Difficulty Level:** Easy

---

**Q2. Which of the following represents constant time complexity?**

A. O(n)  
B. O(log n)  
C. O(1)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
O(1) represents constant time complexity where execution time doesn't depend on input size. Examples: array access by index, arithmetic operations, comparison.  
**Difficulty Level:** Easy

---

**Q3. The space complexity of an algorithm includes:**

A. Only fixed part  
B. Only variable part  
C. Fixed part + Variable part  
D. Neither fixed nor variable

**Correct Answer:** C  
**Explanation:**  
Space complexity = Fixed part (code, constants) + Variable part (dynamic allocations, recursion stack, temporary variables). Total space depends on both components.  
**Difficulty Level:** Easy

---

**Q4. In Big O notation, we:**

A. Consider all terms  
B. Drop constants and lower-order terms  
C. Keep only constants  
D. Consider only lower-order terms

**Correct Answer:** B  
**Explanation:**  
Big O focuses on growth rate, so we drop constants and lower-order terms. For example, 5n² + 3n + 10 becomes O(n²). This simplifies comparison of algorithms for large inputs.  
**Difficulty Level:** Easy

---

**Q5. A simple loop running n times has complexity:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
A loop executing n iterations performs O(n) operations. Each iteration is O(1), and we have n iterations, giving total O(n).  
**Difficulty Level:** Easy

---

**Q6. Nested loops with outer running n times and inner running n times give complexity:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(2n)

**Correct Answer:** C  
**Explanation:**  
Outer loop: n iterations. For each outer iteration, inner loop: n iterations. Total operations = n × n = n². Thus O(n²).  
**Difficulty Level:** Easy

---

**Q7. Which complexity is most efficient for large n?**

A. O(n²)  
B. O(n log n)  
C. O(2ⁿ)  
D. O(n!)

**Correct Answer:** B  
**Explanation:**  
For large n: O(n log n) < O(n²) < O(2ⁿ) < O(n!). O(n log n) grows slowest among these options, making it most efficient. Examples: Merge Sort, Heap Sort.  
**Difficulty Level:** Easy

---

**Q8. Recursive algorithms primarily consume:**

A. Time  
B. Stack space  
C. Heap space  
D. Cache memory

**Correct Answer:** B  
**Explanation:**  
Recursive calls use stack space for storing return addresses, parameters, and local variables. Stack space consumption equals recursion depth. Tail recursion can be optimized to use O(1) space.  
**Difficulty Level:** Easy

---

**Q9. The complexity of binary search is:**

A. O(n)  
B. O(log n)  
C. O(n log n)  
D. O(n²)

**Correct Answer:** B  
**Explanation:**  
Binary search divides the search space in half each iteration. After k iterations, size = n/2ᵏ. When size = 1: n/2ᵏ = 1, so k = log₂n. Thus O(log n).  
**Difficulty Level:** Easy

---

**Q10. Which statement about space complexity is TRUE?**

A. Always less than time complexity  
B. Independent of input size  
C. Includes auxiliary space used  
D. Never affects performance

**Correct Answer:** C  
**Explanation:**  
Space complexity includes all memory used: input storage, auxiliary space (temporary arrays, recursion stack), and fixed space. It can exceed time complexity (e.g., memoization). It affects performance through memory constraints.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. What is the time complexity of this code?**
```
for i in range(n):
    for j in range(i, n):
        print(i, j)
```

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(2ⁿ)

**Correct Answer:** C  
**Explanation:**  
Inner loop iterations for each i: n-i. Total = n + (n-1) + ... + 1 = n(n+1)/2 = O(n²). Though slightly better than standard nested loops, it's still quadratic.  
**Difficulty Level:** Medium

---

**Q12. A loop where i is doubled each iteration (i = 1, 2, 4, 8, ...) until i ≥ n has complexity:**

A. O(log n)  
B. O(n)  
C. O(n log n)  
D. O(√n)

**Correct Answer:** A  
**Explanation:**  
Starting from i=1, after k iterations: i = 2ᵏ. Loop stops when 2ᵏ ≥ n, so k ≥ log₂n. Thus O(log n) iterations.  
**Difficulty Level:** Medium

---

**Q13. The space complexity of merge sort is:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n log n)

**Correct Answer:** C  
**Explanation:**  
Merge sort requires O(n) auxiliary space for merging arrays. Though recursion depth is O(log n), the auxiliary array at each level of recursion requires O(n) total space.  
**Difficulty Level:** Medium

---

**Q14. Which is FALSE about algorithm complexity?**

A. O(n) is better than O(n²)  
B. O(1) is the best possible  
C. Lower complexity always means faster  
D. Constants can matter for small n

**Correct Answer:** C  
**Explanation:**  
For small n, an O(n²) algorithm with small constant might be faster than O(n log n) with large constant. Hidden constants in Big O can significantly affect actual performance. Lower complexity guarantees better performance only for sufficiently large n.  
**Difficulty Level:** Medium

---

**Q15. Amortized time complexity refers to:**

A. Worst case time  
B. Best case time  
C. Average time per operation over sequence  
D. Time with memory constraints

**Correct Answer:** C  
**Explanation:**  
Amortized analysis gives average time per operation over a sequence of operations. Example: dynamic array append is O(1) amortized even though occasional resize is O(n).  
**Difficulty Level:** Medium

---

**Q16. The Master Theorem is used for:**

A. Iterative algorithms  
B. Divide-and-conquer recurrences  
C. Greedy algorithms  
D. Dynamic programming

**Correct Answer:** B  
**Explanation:**  
Master Theorem solves recurrences of form T(n) = aT(n/b) + f(n), common in divide-and-conquer algorithms like merge sort, binary search, Strassen's matrix multiplication.  
**Difficulty Level:** Medium

---

**Q17. What is the complexity of finding max in unsorted array?**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n log n)

**Correct Answer:** C  
**Explanation:**  
Must examine all n elements to ensure we find the maximum. Cannot do better than O(n) without additional information. If array were sorted, O(1) would suffice.  
**Difficulty Level:** Medium

---

**Q18. Tail recursion optimization can reduce space complexity to:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. Cannot be optimized

**Correct Answer:** A  
**Explanation:**  
Tail recursion (recursive call is last operation) can be optimized to iterative form by compiler, using O(1) stack space instead of O(n) for regular recursion.  
**Difficulty Level:** Medium

---

**Q19. The complexity of accessing ith element in:**
- **Array:** O(?)
- **Linked List:** O(?)

A. O(1), O(1)  
B. O(1), O(n)  
C. O(n), O(1)  
D. O(n), O(n)

**Correct Answer:** B  
**Explanation:**  
Array: direct access via index in O(1). Linked list: must traverse from head, taking O(i) ≈ O(n) in worst case.  
**Difficulty Level:** Medium

---

**Q20. An algorithm with T(n) = 2T(n/2) + O(1) has complexity:**

A. O(log n)  
B. O(n)  
C. O(n log n)  
D. O(n²)

**Correct Answer:** B  
**Explanation:**  
Using Master Theorem: a=2, b=2, f(n)=O(1)=O(n⁰). Since log_b(a) = log₂(2) = 1 > 0, Case 1 applies: T(n) = Θ(n^log₂(2)) = Θ(n).  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Analyze this code's time complexity:**
```
i = 1
while i < n:
    j = 0
    while j < i:
        j += 1
    i *= 2
```

A. O(log n)  
B. O(n)  
C. O(n log n)  
D. O(log² n)

**Correct Answer:** B  
**Explanation:**  
Outer loop: i = 1, 2, 4, 8, ..., giving O(log n) iterations. Inner loop at iteration k runs 2^k times. Total = 1 + 2 + 4 + ... + 2^(log n) = 2^(log n + 1) - 1 = 2n - 1 = O(n).  
**Difficulty Level:** Hard

---

**Q22. The space complexity of Fibonacci using memoization is:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(2ⁿ)

**Correct Answer:** C  
**Explanation:**  
Memoization stores results for F(0) through F(n), requiring O(n) space. Recursion depth is also O(n). Without memoization, time would be O(2ⁿ) but space is still O(n) for stack.  
**Difficulty Level:** Hard

---

**Q23. Two algorithms have complexities 100n and 2n². For what n is the first faster?**

A. n > 50  
B. n < 50  
C. Always  
D. Never

**Correct Answer:** B  
**Explanation:**  
100n < 2n² when n > 50. For n < 50, first is faster. At n=50, both equal. This shows constants matter for small/moderate n.  
**Difficulty Level:** Hard

---

**Q24. The tightest bound for T(n) = 3T(n/4) + n log n is:**

A. Θ(n log n)  
B. Θ(n)  
C. Θ(n^log₄3)  
D. Θ(n²)

**Correct Answer:** A  
**Explanation:**  
Master Theorem: a=3, b=4, f(n)=n log n. n^(log₄3) ≈ n^0.79. Since f(n) = Ω(n^(log₄3 + ε)) for small ε and af(n/b) ≤ cf(n) for c < 1, Case 3 applies: T(n) = Θ(n log n).  
**Difficulty Level:** Hard

---

**Q25. In-place algorithms have space complexity:**

A. Always O(1)  
B. O(1) auxiliary space  
C. No extra space  
D. Same as input size

**Correct Answer:** B  
**Explanation:**  
In-place means O(1) *auxiliary* space beyond input. Total space includes input (O(n)). Example: in-place quicksort uses O(n) total space but O(log n) stack space for recursion.  
**Difficulty Level:** Hard

---

**Q26. The complexity of this nested structure:**
```
for i in range(n):
    j = i
    while j > 0:
        j //= 2
```

A. O(n)  
B. O(n log n)  
C. O(log n)  
D. O(n²)

**Correct Answer:** B  
**Explanation:**  
Outer loop: n iterations. Inner loop for iteration i: j starts at i, halved each time, giving log(i) iterations. Total = log(1) + log(2) + ... + log(n) = log(n!) = O(n log n).  
**Difficulty Level:** Hard

---

**Q27. Cache-oblivious algorithms:**

A. Ignore cache completely  
B. Optimize for specific cache size  
C. Work optimally regardless of cache parameters  
D. Never use cache

**Correct Answer:** C  
**Explanation:**  
Cache-oblivious algorithms automatically adapt to memory hierarchy without knowing cache parameters. They achieve optimal cache performance across different architectures. Example: cache-oblivious matrix multiplication.  
**Difficulty Level:** Hard

---

**Q28. The space-time tradeoff principle states:**

A. Less space always means more time  
B. Space and time are inversely related  
C. Can trade one for the other  
D. They are independent

**Correct Answer:** C  
**Explanation:**  
Often can reduce time by using more space (memoization, lookup tables) or reduce space by recomputing (time increase). Not always inversely related - some algorithms improve both.  
**Difficulty Level:** Hard

---

**Q29. Auxiliary space complexity excludes:**

A. Input space  
B. Stack space  
C. Temporary variables  
D. Output space

**Correct Answer:** A  
**Explanation:**  
Auxiliary space is extra space used beyond input storage. Total space = Input space + Auxiliary space. Auxiliary includes stack, temporary arrays, output if created.  
**Difficulty Level:** Hard

---

**Q30. For T(n) = T(n-1) + n, the complexity is:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(2ⁿ)

**Correct Answer:** C  
**Explanation:**  
T(n) = n + (n-1) + (n-2) + ... + 1 = n(n+1)/2 = O(n²). This is an arithmetic series. Common in algorithms with decreasing problem size like bubble sort.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 03 MCQs](Chapter_03_Algorithms_and_Analysis.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 05 MCQs](Chapter_05_Growth_of_Functions.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Master complexity analysis for algorithm design success!**
