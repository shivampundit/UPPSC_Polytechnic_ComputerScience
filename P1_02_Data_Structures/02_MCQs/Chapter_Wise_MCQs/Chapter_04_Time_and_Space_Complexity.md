# Chapter 04: Time and Space Complexity - MCQs

## Level 1: Basic / Conceptual

**Q1. The time complexity O(1) represents:**

A. Linear time  
B. Constant time  
C. Logarithmic time  
D. Quadratic time

**Correct Answer:** B  
**Explanation:**  
O(1) denotes constant time complexity, meaning the operation takes the same amount of time regardless of input size (e.g., array access by index, push to stack).  
**Difficulty Level:** Easy

---

**Q2. Which of the following time complexities is the most efficient?**

A. O(n²)  
B. O(n log n)  
C. O(n)  
D. O(log n)

**Correct Answer:** D  
**Explanation:**  
Among these, O(log n) is most efficient, followed by O(n), O(n log n), then O(n²). Logarithmic algorithms are very efficient even for large inputs.  
**Difficulty Level:** Easy

---

**Q3. The time complexity of binary search is:**

A. O(n)  
B. O(log n)  
C. O(n log n)  
D. O(n²)

**Correct Answer:** B  
**Explanation:**  
Binary search divides the search space in half with each comparison, resulting in O(log n) time complexity. It requires a sorted array.  
**Difficulty Level:** Easy

---

**Q4. What is the space complexity of an algorithm?**

A. Amount of disk space required  
B. Amount of memory required  
C. Number of operations  
D. Time to execute

**Correct Answer:** B  
**Explanation:**  
Space complexity measures the amount of memory (RAM) required by an algorithm as a function of input size, including both input and auxiliary space.  
**Difficulty Level:** Easy

---

**Q5. The time complexity of a simple loop that runs n times is:**

A. O(1)  
B. O(n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
A single loop executing n times has linear time complexity O(n). Each iteration performs constant work.  
**Difficulty Level:** Easy

---

**Q6. Which notation describes the worst-case time complexity?**

A. Big O (O)  
B. Big Omega (Ω)  
C. Big Theta (Θ)  
D. Small o

**Correct Answer:** A  
**Explanation:**  
Big O notation represents the upper bound (worst-case). Big Omega represents lower bound (best-case), and Big Theta represents tight bound (average/exact).  
**Difficulty Level:** Easy

---

**Q7. The time complexity of nested loops (both running n times) is:**

A. O(n)  
B. O(2n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** C  
**Explanation:**  
When two loops are nested and each runs n times, total operations = n × n = n². This gives O(n²) quadratic time complexity.  
**Difficulty Level:** Easy

---

**Q8. Auxiliary space complexity refers to:**

A. Total space used  
B. Space for input only  
C. Extra space used besides input  
D. Space for output

**Correct Answer:** C  
**Explanation:**  
Auxiliary space is the extra/temporary space used by an algorithm, excluding the space required for inputs. Total space = input space + auxiliary space.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. What is the time complexity of the following code?**
```
for(i=0; i<n; i++)
    for(j=0; j<i; j++)
        statement;
```

A. O(n)  
B. O(n²)  
C. O(n log n)  
D. O(2ⁿ)

**Correct Answer:** B  
**Explanation:**  
Inner loop runs 0, 1, 2, ..., n-1 times. Total = 0+1+2+...+(n-1) = n(n-1)/2 = O(n²).  
**Difficulty Level:** Medium

---

**Q10. Which algorithm has O(n log n) average time complexity?**

A. Bubble sort  
B. Selection sort  
C. Merge sort  
D. Linear search

**Correct Answer:** C  
**Explanation:**  
Merge sort has O(n log n) time complexity in all cases (best, average, worst). It's a divide-and-conquer algorithm that divides input in half repeatedly.  
**Difficulty Level:** Medium

---

**Q11. If an algorithm's running time is 3n² + 2n + 5, its time complexity is:**

A. O(3n²)  
B. O(n² + n)  
C. O(n²)  
D. O(n)

**Correct Answer:** C  
**Explanation:**  
In Big O notation, we drop constants and lower-order terms, keeping only the dominant term. Thus, 3n² + 2n + 5 = O(n²).  
**Difficulty Level:** Medium

---

**Q12. The space complexity of recursive factorial function is:**

A. O(1)  
B. O(n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
Recursive factorial creates n recursive calls on the call stack (for factorial(n) down to factorial(1)), resulting in O(n) space complexity.  
**Difficulty Level:** Medium

---

**Q13. Which operation has O(1) time complexity in an array?**

A. Searching for an element  
B. Inserting at the end (when space available)  
C. Deleting from middle  
D. Finding maximum

**Correct Answer:** B  
**Explanation:**  
Inserting at the end of an array (when space is available) just requires updating the element at the next index - O(1). Other operations require traversal or shifting.  
**Difficulty Level:** Medium

---

**Q14. The time complexity of checking if a number is prime (naive approach) is:**

A. O(1)  
B. O(log n)  
C. O(√n)  
D. O(n)

**Correct Answer:** C  
**Explanation:**  
To check if n is prime, we only need to check divisibility up to √n (if n has a factor greater than √n, it must also have one less than √n). This gives O(√n).  
**Difficulty Level:** Medium

---

**Q15. What is the time complexity of accessing the kth element in a linked list?**

A. O(1)  
B. O(k)  
C. O(n)  
D. O(log k)

**Correct Answer:** B  
**Explanation:**  
In a linked list, to access the kth element, we must traverse k nodes from the head. This takes O(k) time. In worst case (k=n), it's O(n).  
**Difficulty Level:** Medium

---

**Q16. An algorithm that runs in O(2ⁿ) time is considered:**

A. Very efficient  
B. Efficient for large inputs  
C. Inefficient (exponential)  
D. Average efficiency

**Correct Answer:** C  
**Explanation:**  
O(2ⁿ) is exponential time complexity and is considered inefficient. The running time doubles with each additional input element, becoming impractical for even moderate n.  
**Difficulty Level:** Medium

---

**Q17. Which statement about space-time tradeoff is TRUE?**

A. More space never helps reduce time  
B. Using more space can often reduce time complexity  
C. Space and time always increase together  
D. Space complexity is always more important

**Correct Answer:** B  
**Explanation:**  
Space-time tradeoff: we can often reduce time complexity by using additional space (e.g., memoization, hash tables, lookup tables). Conversely, saving space may increase time.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. What is the time complexity of the following code?**
```
for(i=1; i<=n; i=i*2)
    statement;
```

A. O(n)  
B. O(log n)  
C. O(n log n)  
D. O(2ⁿ)

**Correct Answer:** B  
**Explanation:**  
The loop variable doubles each time: 1, 2, 4, 8, ..., n. Number of iterations k where 2^k = n, so k = log₂ n. Time complexity is O(log n).  
**Difficulty Level:** Hard

---

**Q19. Consider three nested loops: outer runs n times, middle runs n² times, inner runs n times. What is the complexity?**

A. O(n³)  
B. O(n⁴)  
C. O(n⁵)  
D. O(n⁶)

**Correct Answer:** B  
**Explanation:**  
Total operations = n × n² × n = n⁴. The complexities multiply when loops are nested.  
**Difficulty Level:** Hard

---

**Q20. The Master Theorem is used for:**

A. Finding space complexity  
B. Analyzing recursive algorithms  
C. Analyzing iterative algorithms  
D. Calculating constants

**Correct Answer:** B  
**Explanation:**  
Master Theorem provides a way to analyze time complexity of divide-and-conquer recursive algorithms given a recurrence relation of the form T(n) = aT(n/b) + f(n).  
**Difficulty Level:** Hard

---

**Q21. What is the time complexity of building a binary heap from an unsorted array?**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** A  
**Explanation:**  
Building a heap from an unsorted array using the heapify-down approach takes O(n) time (not O(n log n) as might be expected). This is because most elements are near leaves.  
**Difficulty Level:** Hard

---

**Q22. An algorithm with time complexity T(n) = T(n-1) + O(1) has overall complexity:**

A. O(1)  
B. O(n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
This recurrence represents n recursive calls, each doing constant work: T(n) = T(n-1) + c = c(n) = O(n). Example: linear recursion.  
**Difficulty Level:** Hard

---

**Q23. The amortized time complexity of dynamic array insertion is:**

A. O(1)  
B. O(n)  
C. O(log n)  
D. O(n²)

**Correct Answer:** A  
**Explanation:**  
While occasional resize operations take O(n), the amortized cost per insertion is O(1) because resizes are infrequent (typically doubling strategy).  
**Difficulty Level:** Hard

---

**Q24. What is the space complexity of merge sort?**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
Merge sort requires O(n) auxiliary space for the temporary arrays used during merging. The recursion stack adds O(log n), but overall auxiliary space is O(n).  
**Difficulty Level:** Hard

---

**Q25. In the worst case, what is the time complexity of QuickSort?**

A. O(n log n)  
B. O(n²)  
C. O(n)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
QuickSort's worst case occurs when pivot selection is poor (e.g., already sorted array with first element as pivot), leading to unbalanced partitions and O(n²) complexity.  
**Difficulty Level:** Hard

---

**Q26. The time complexity of finding the height of a binary tree is:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
Finding height requires visiting all nodes to find the deepest path, which is O(n) where n is the number of nodes. Even in balanced trees, you need to check all paths.  
**Difficulty Level:** Hard

---

**Q27. An algorithm that makes 2ⁿ recursive calls has what time complexity?**

A. O(n)  
B. O(n²)  
C. O(2ⁿ)  
D. O(log n)

**Correct Answer:** C  
**Explanation:**  
If the algorithm makes 2ⁿ calls, each doing constant work, the time complexity is O(2ⁿ) - exponential. Example: naive recursive Fibonacci.  
**Difficulty Level:** Hard

---

**Q28. The best-case time complexity of insertion sort is:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(1)

**Correct Answer:** A  
**Explanation:**  
When the array is already sorted, insertion sort only needs to compare each element once with its predecessor, resulting in O(n) time complexity in the best case.  
**Difficulty Level:** Hard

---

**Q29. What is the time complexity of the following?**
```
for(i=0; i<n; i++)
    for(j=i; j<n; j++)
        for(k=j; k<n; k++)
            statement;
```

A. O(n²)  
B. O(n³)  
C. O(n⁴)  
D. O(n log n)

**Correct Answer:** B  
**Explanation:**  
This is three nested loops with dependencies. The total operations form a sum: Σᵢ₌₀ⁿ Σⱼ₌ᵢⁿ Σₖ₌ⱼⁿ 1 = O(n³). The tight bound is actually n(n+1)(n+2)/6 ≈ n³/6.  
**Difficulty Level:** Hard

---

**Q30. The space complexity of an iterative algorithm that uses a single loop and a few variables is:**

A. O(n)  
B. O(log n)  
C. O(1)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
If only a constant number of variables are used (regardless of loop iterations), the auxiliary space complexity is O(1) - constant space.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 03 MCQs](Chapter_03_Algorithms_and_Efficiency.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 05 MCQs ➡️](Chapter_05_Asymptotic_Notations.md)

</div>
