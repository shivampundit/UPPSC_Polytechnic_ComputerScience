# Chapter 03: Algorithms and Analysis - MCQs

## Level 1: Basic / Conceptual

**Q1. What is an algorithm?**

A. A programming language  
B. A finite sequence of well-defined instructions to solve a problem  
C. A type of data structure  
D. A computer program

**Correct Answer:** B  
**Explanation:**  
An algorithm is a finite, well-defined sequence of instructions designed to solve a specific problem. It is independent of programming languages and is a step-by-step procedure. Option A is incorrect as algorithms exist independent of languages. Option C confuses algorithms with data structures. Option D is incorrect as a program is an implementation of an algorithm.  
**Difficulty Level:** Easy

---

**Q2. Which of the following is NOT a characteristic of an algorithm?**

A. Input  
B. Output  
C. Ambiguity  
D. Finiteness

**Correct Answer:** C  
**Explanation:**  
Algorithms must be definite and unambiguous. The five characteristics are: Input (zero or more), Output (at least one), Definiteness (clear instructions), Finiteness (must terminate), and Effectiveness (feasible operations). Ambiguity contradicts the definiteness requirement.  
**Difficulty Level:** Easy

---

**Q3. The worst-case time complexity is denoted by:**

A. Big Theta (Θ)  
B. Big Omega (Ω)  
C. Big O (O)  
D. Little o (o)

**Correct Answer:** C  
**Explanation:**  
Big O notation represents the upper bound or worst-case complexity. Big Omega (Ω) represents lower bound/best case. Big Theta (Θ) represents tight bound/average case. Little o represents strict upper bound.  
**Difficulty Level:** Easy

---

**Q4. A priori analysis is:**

A. Done after implementation  
B. Independent of hardware and language  
C. Measures actual execution time  
D. Depends on compiler

**Correct Answer:** B  
**Explanation:**  
A priori (theoretical) analysis is performed before implementation using mathematical models, independent of hardware, language, and compiler. A posteriori (empirical) analysis is done after implementation and measures actual performance.  
**Difficulty Level:** Easy

---

**Q5. In best-case analysis, the input is:**

A. Random  
B. Average  
C. Most favorable  
D. Least favorable

**Correct Answer:** C  
**Explanation:**  
Best-case analysis considers the most favorable input that makes the algorithm run fastest. Worst-case considers least favorable input. Average case considers all possible inputs with their probabilities.  
**Difficulty Level:** Easy

---

**Q6. Which notation is used for best-case complexity?**

A. O (Big O)  
B. Ω (Big Omega)  
C. Θ (Big Theta)  
D. o (Little o)

**Correct Answer:** B  
**Explanation:**  
Big Omega (Ω) notation represents the lower bound, which corresponds to best-case performance. Big O represents upper bound (worst case), and Big Theta represents tight bound (average case).  
**Difficulty Level:** Easy

---

**Q7. Linear search has a worst-case time complexity of:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
In worst case, linear search must check every element in the array of size n, making it O(n). Best case is O(1) when element is found at first position.  
**Difficulty Level:** Easy

---

**Q8. The characteristic that ensures an algorithm terminates:**

A. Input  
B. Output  
C. Finiteness  
D. Effectiveness

**Correct Answer:** C  
**Explanation:**  
Finiteness ensures that an algorithm must terminate after a finite number of steps for all valid inputs. Without finiteness, we have an infinite loop or procedure, not an algorithm.  
**Difficulty Level:** Easy

---

**Q9. An algorithm with O(1) complexity is called:**

A. Linear  
B. Constant  
C. Logarithmic  
D. Quadratic

**Correct Answer:** B  
**Explanation:**  
O(1) complexity means constant time - the execution time doesn't depend on input size. Examples include array access by index, checking if a number is even/odd.  
**Difficulty Level:** Easy

---

**Q10. Recursive algorithms use:**

A. Loops  
B. Function calls to itself  
C. Only iteration  
D. No base case

**Correct Answer:** B  
**Explanation:**  
Recursive algorithms solve problems by calling themselves with smaller subproblems. They must have a base case to terminate. Iterative algorithms use loops instead of recursion.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Consider the following code:**
```
for i in range(n):
    for j in range(i):
        print(i, j)
```
**What is the time complexity?**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(2ⁿ)

**Correct Answer:** C  
**Explanation:**  
Inner loop runs 0, 1, 2, ..., n-1 times for each outer loop iteration. Total iterations = 0+1+2+...+(n-1) = n(n-1)/2 = O(n²). The quadratic term dominates.  
**Difficulty Level:** Medium

---

**Q12. Which is more important for very large inputs?**

A. Constant factors in complexity  
B. Lower order terms  
C. Order of growth  
D. Exact operation count

**Correct Answer:** C  
**Explanation:**  
For large inputs, the order of growth (e.g., n, n², 2ⁿ) dominates performance. Constant factors and lower-order terms become negligible. An O(n) algorithm with constant 1000 is still better than O(n²) with constant 1 for large n.  
**Difficulty Level:** Medium

---

**Q13. A deterministic algorithm:**

A. Uses random numbers  
B. Always produces same output for same input  
C. Has varying time complexity  
D. Cannot be analyzed

**Correct Answer:** B  
**Explanation:**  
Deterministic algorithms always produce the same output for the same input and follow the same execution path. Randomized algorithms use random numbers and may produce different outputs or execution paths.  
**Difficulty Level:** Medium

---

**Q14. To prove algorithm correctness, we need to show:**

A. It runs fast  
B. Partial correctness and termination  
C. It uses less memory  
D. It's easy to implement

**Correct Answer:** B  
**Explanation:**  
Algorithm correctness requires: (1) Partial correctness - if it terminates, output is correct, and (2) Termination - it always terminates. Efficiency and ease of implementation are separate concerns.  
**Difficulty Level:** Medium

---

**Q15. Loop invariant is used for:**

A. Calculating time complexity  
B. Proving correctness  
C. Measuring space  
D. Optimizing code

**Correct Answer:** B  
**Explanation:**  
Loop invariant is a property that remains true before and after each iteration, used to prove algorithm correctness via mathematical induction. It's not directly related to complexity analysis.  
**Difficulty Level:** Medium

---

**Q16. What is the time complexity of the following?**
```
i = n
while i > 1:
    i = i // 2
```

A. O(log n)  
B. O(n)  
C. O(n log n)  
D. O(√n)

**Correct Answer:** A  
**Explanation:**  
In each iteration, i is halved. The loop runs until i becomes 1. Number of iterations = log₂(n), hence O(log n).  
**Difficulty Level:** Medium

---

**Q17. Best case for insertion sort occurs when:**

A. Array is sorted  
B. Array is reverse sorted  
C. Array has duplicate elements  
D. Array is random

**Correct Answer:** A  
**Explanation:**  
When array is already sorted, insertion sort makes only O(n) comparisons with no shifts. This is the best case with O(n) complexity. Worst case (reverse sorted) is O(n²).  
**Difficulty Level:** Medium

---

**Q18. Which statement about algorithms is FALSE?**

A. Algorithms can be represented in pseudocode  
B. Algorithms must have at least one output  
C. Algorithms can run indefinitely  
D. Algorithms must have clear steps

**Correct Answer:** C  
**Explanation:**  
Algorithms must have finiteness - they cannot run indefinitely. All other statements are true: algorithms can be in pseudocode, must have output, and must have clear (definite) steps.  
**Difficulty Level:** Medium

---

**Q19. Empirical analysis of algorithms:**

A. Is platform-independent  
B. Uses asymptotic notation  
C. Measures actual execution time  
D. Ignores constant factors

**Correct Answer:** C  
**Explanation:**  
Empirical (a posteriori) analysis measures actual execution time on real hardware. It is platform-dependent and considers constant factors. Theoretical (a priori) analysis uses asymptotic notation and is platform-independent.  
**Difficulty Level:** Medium

---

**Q20. Average case complexity of an algorithm:**

A. Is always between best and worst case  
B. Is the arithmetic mean of all cases  
C. Depends on input distribution  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Average case complexity is typically between best and worst cases (though not always exactly midway), represents expected performance over all inputs, and depends on the probability distribution of inputs.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Consider two algorithms: A with 5n² operations and B with 100n operations. For what value of n does B become faster?**

A. n > 5  
B. n > 20  
C. n > 50  
D. n > 100

**Correct Answer:** B  
**Explanation:**  
B is faster when 100n < 5n², which simplifies to n > 20. For n=20: A=2000 operations, B=2000 operations (equal). For n>20, B is faster despite larger constant.  
**Difficulty Level:** Hard

---

**Q22. Which proof technique is most suitable for recursive algorithms?**

A. Direct proof  
B. Mathematical induction  
C. Proof by contradiction  
D. Constructive proof

**Correct Answer:** B  
**Explanation:**  
Mathematical induction naturally maps to recursive structure: prove base case, then prove if true for n-1, it's true for n. This mirrors how recursion breaks problems into smaller subproblems.  
**Difficulty Level:** Hard

---

**Q23. An algorithm has time complexity T(n) = 2T(n/2) + n. What is its complexity?**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
Using Master Theorem: a=2, b=2, f(n)=n. Since f(n)=Θ(n^(log₂2))=Θ(n), this is Case 2, giving T(n)=Θ(n log n). Example: Merge Sort.  
**Difficulty Level:** Hard

---

**Q24. Which is FALSE about algorithm analysis?**

A. Space complexity can be traded for time complexity  
B. Best case is Ω notation  
C. Big O always gives exact complexity  
D. Amortized analysis gives average cost per operation

**Correct Answer:** C  
**Explanation:**  
Big O gives upper bound, not exact complexity. It can be loose (e.g., O(n²) for an O(n) algorithm is technically correct but not tight). Big Theta (Θ) gives exact/tight bound.  
**Difficulty Level:** Hard

---

**Q25. For an algorithm with f(n) = 3n² + 2n + 1, which is TRUE?**

A. f(n) = O(n)  
B. f(n) = Ω(n³)  
C. f(n) = Θ(n²)  
D. f(n) = o(n²)

**Correct Answer:** C  
**Explanation:**  
The dominant term is 3n². f(n) grows as n², so f(n) = Θ(n²). Option A is wrong (grows faster than n), B is wrong (grows slower than n³), D is wrong (not strictly slower than n²).  
**Difficulty Level:** Hard

---

**Q26. In worst-case analysis of algorithms, we:**

A. Find the maximum time for any input  
B. Consider only largest inputs  
C. Ignore best case scenarios  
D. Use average of all cases

**Correct Answer:** A  
**Explanation:**  
Worst-case analysis finds the maximum time the algorithm takes over all possible inputs of size n. This provides a guarantee - the algorithm will never take longer than this.  
**Difficulty Level:** Hard

---

**Q27. An algorithm has space complexity O(n) and can be optimized to O(log n) by:**

A. Using iterative instead of recursive approach  
B. Using tail recursion  
C. Using dynamic programming  
D. Cannot be determined from given information

**Correct Answer:** D  
**Explanation:**  
Space complexity reduction depends on the specific algorithm. Iteration vs recursion, tail recursion, or DP might help in specific cases, but we cannot generalize without knowing the algorithm.  
**Difficulty Level:** Hard

---

**Q28. Which statement about algorithm correctness is TRUE?**

A. Correct algorithm always terminates  
B. Terminating algorithm is always correct  
C. Fast algorithm is always correct  
D. Correct algorithm may not be optimal

**Correct Answer:** D  
**Explanation:**  
A correct algorithm produces right output and terminates, but may not be optimal (fastest/least space). Option B is wrong - termination doesn't guarantee correctness. Option C is wrong - speed doesn't imply correctness.  
**Difficulty Level:** Hard

---

**Q29. The statement "Algorithm A is better than Algorithm B" is incomplete without specifying:**

A. Programming language  
B. Input characteristics and size  
C. Hardware specifications  
D. Programmer skill

**Correct Answer:** B  
**Explanation:**  
"Better" depends on input size and characteristics. For small n, a simple O(n²) algorithm might be faster than complex O(n log n) due to constants. Input distribution also matters for average case.  
**Difficulty Level:** Hard

---

**Q30. In algorithm design, the principle of "divide and conquer" is most similar to which mathematical concept?**

A. Recursion and induction  
B. Iteration and loops  
C. Substitution and elimination  
D. Integration and differentiation

**Correct Answer:** A  
**Explanation:**  
Divide and conquer breaks problems into smaller subproblems (recursion) and combines solutions. This mirrors mathematical induction: solve base case, then show solution for n follows from solution for smaller cases.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous](../README.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 04 MCQs](Chapter_04_Complexity_of_Algorithms.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice these MCQs multiple times for mastery!**
