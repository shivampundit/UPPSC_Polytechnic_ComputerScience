# Chapter 18: Searching Algorithms - MCQs

## Level 1: Basic / Conceptual

**Q1. Linear search on an unsorted array of n elements has worst-case time:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n^2)

**Correct Answer:** C  
**Explanation:** Must check each element in the worst case.  
**Difficulty Level:** Easy

---

**Q2. Binary search requires the array to be:**

A. Unsorted  
B. Sorted  
C. Linked  
D. Circular

**Correct Answer:** B  
**Explanation:** Binary search relies on order to eliminate half the search space each step.  
**Difficulty Level:** Easy

---

**Q3. The time complexity of binary search is:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n log n)

**Correct Answer:** B  
**Explanation:** Each comparison halves the range; log₂ n steps.  
**Difficulty Level:** Easy

---

**Q4. Interpolation search assumes:**

A. Uniformly distributed sorted data  
B. Linked list  
C. Unsorted data  
D. Circular buffer

**Correct Answer:** A  
**Explanation:** Uses value-based position estimation; best on uniform distributions.  
**Difficulty Level:** Easy

---

**Q5. The average-case time of interpolation search on uniform data is:**

A. O(log n)  
B. O(log log n)  
C. O(n)  
D. O(√n)

**Correct Answer:** B  
**Explanation:** Expected O(log log n) due to faster narrowing via interpolation.  
**Difficulty Level:** Easy

---

**Q6. Jump search divides array into blocks of size:**

A. 1  
B. √n  
C. log n  
D. n/2

**Correct Answer:** B  
**Explanation:** Optimal block size is √n, giving O(√n) search time.  
**Difficulty Level:** Easy

---

**Q7. Exponential search is useful when:**

A. Target is near the beginning of an unbounded/infinite sorted array  
B. Array is unsorted  
C. Array is circular  
D. Target is at the end

**Correct Answer:** A  
**Explanation:** Finds range by doubling indices, then applies binary search; efficient for small positions.  
**Difficulty Level:** Easy

---

**Q8. Ternary search divides the range into:**

A. 2 parts  
B. 3 parts  
C. 4 parts  
D. log n parts

**Correct Answer:** B  
**Explanation:** Uses two midpoints to split into three sections.  
**Difficulty Level:** Easy

---

**Q9. For unimodal functions, ternary search finds:**

A. Maximum or minimum in O(log n)  
B. Median  
C. Mode  
D. Average

**Correct Answer:** A  
**Explanation:** Eliminates one-third of the range per iteration based on function comparisons.  
**Difficulty Level:** Easy

---

**Q10. Fibonacci search uses:**

A. Fibonacci numbers to determine division points  
B. Prime numbers  
C. Random numbers  
D. Factorials

**Correct Answer:** A  
**Explanation:** Similar to binary but uses Fibonacci sequence for splits; avoids division.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. When choosing between binary and interpolation search:**

A. Always use interpolation  
B. Binary is safer; interpolation better on uniform data  
C. Interpolation always faster  
D. No difference

**Correct Answer:** B  
**Explanation:** Interpolation can degrade to O(n) on skewed data; binary guarantees O(log n).  
**Difficulty Level:** Medium

---

**Q12. Jump search vs binary search:**

A. Jump is O(√n), binary O(log n); binary typically faster  
B. Jump always faster  
C. Identical complexity  
D. Jump is O(1)

**Correct Answer:** A  
**Explanation:** Jump is simpler with fewer comparisons but binary has better asymptotic bound.  
**Difficulty Level:** Medium

---

**Q13. Exponential search time complexity is:**

A. O(log i) where i is the position of target  
B. O(n)  
C. O(log n)  
D. O(√n)

**Correct Answer:** A  
**Explanation:** Doubling finds range [2^{k−1}, 2^k] in O(log i), then binary search in O(log i).  
**Difficulty Level:** Medium

---

**Q14. In ternary search, comparing to binary search:**

A. Ternary is always faster  
B. Binary uses fewer comparisons per iteration on average  
C. Ternary uses fewer iterations  
D. They are identical

**Correct Answer:** B  
**Explanation:** Though ternary eliminates 2/3 vs 1/2, it requires two comparisons per step; binary is more efficient overall.  
**Difficulty Level:** Medium

---

**Q15. Fibonacci search advantages include:**

A. No division operations (uses addition/subtraction)  
B. Better than binary on all data  
C. O(1) time  
D. Works on unsorted data

**Correct Answer:** A  
**Explanation:** Useful on CPUs where division is expensive; same O(log n) as binary.  
**Difficulty Level:** Medium

---

**Q16. For searching in a rotated sorted array, optimal approach is:**

A. Linear search  
B. Modified binary search finding pivot first  
C. Interpolation  
D. Jump search

**Correct Answer:** B  
**Explanation:** Find rotation point in O(log n), then binary search the appropriate half.  
**Difficulty Level:** Medium

---

**Q17. Searching in a 2D sorted matrix (row-wise and column-wise sorted):**

A. O(m+n) staircase search from top-right or bottom-left  
B. O(mn)  
C. O(log(mn))  
D. O(1)

**Correct Answer:** A  
**Explanation:** Start from corner; eliminate row or column per step.  
**Difficulty Level:** Medium

---

**Q18. For a sorted array with duplicates, finding the first occurrence requires:**

A. Standard binary search  
B. Modified binary to continue searching left after finding target  
C. Linear only  
D. Ternary search

**Correct Answer:** B  
**Explanation:** After finding target, continue binary search on left half to find first occurrence.  
**Difficulty Level:** Medium

---

**Q19. Unbounded binary search (exponential search) is also known as:**

A. Galloping search  
B. Jump search  
C. Interpolation search  
D. Fibonacci search

**Correct Answer:** A  
**Explanation:** Galloping finds the range exponentially, then binary searches within it.  
**Difficulty Level:** Medium

---

**Q20. For real-time systems with tight timing, which search is most predictable?**

A. Interpolation search  
B. Binary search  
C. Linear search  
D. Exponential search

**Correct Answer:** B  
**Explanation:** Binary search has guaranteed O(log n) worst-case; others may vary with data distribution.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove binary search correctness using loop invariant:**

A. Invariant: target is in [low, high] or doesn't exist  
B. Invariant: array is sorted  
C. Both A and B  
D. No invariant needed

**Correct Answer:** C  
**Explanation:** Invariant maintains that if target exists, it's within current bounds; sortedness ensures correctness of mid comparison.  
**Difficulty Level:** Hard

---

**Q22. Interpolation search worst-case is O(n) when:**

A. Data is uniformly distributed  
B. Data is skewed (e.g., exponentially increasing)  
C. Array is small  
D. Array is circular

**Correct Answer:** B  
**Explanation:** Poor distribution causes interpolation to approach linear search behavior.  
**Difficulty Level:** Hard

---

**Q23. Optimal block size for jump search minimizes total comparisons:**

A. √n (balance between jumps and linear scan)  
B. n/2  
B. log n  
D. 1

**Correct Answer:** A  
**Explanation:** √n jumps and √n linear checks within block gives O(√n) total.  
**Difficulty Level:** Hard

---

**Q24. For searching in a sorted matrix (Young tableau), optimal algorithm is:**

A. Binary search on flattened array O(log(mn))  
B. Staircase search O(m+n)  
C. Row-by-row binary O(m log n)  
D. 2D ternary O(log m log n)

**Correct Answer:** B  
**Explanation:** Staircase is asymptotically better than binary when m,n are comparable.  
**Difficulty Level:** Hard

---

**Q25. To find k-th smallest in two sorted arrays A,B each of size n:**

A. Merge then index O(n)  
B. Binary search on medians O(log n)  
C. Linear scan O(k)  
D. All of the above with different trade-offs

**Correct Answer:** B  
**Explanation:** Median-of-medians partition approach achieves O(log n) by eliminating halves.  
**Difficulty Level:** Hard

---

**Q26. In exponential search, the range [1, 2^k] containing target has k ≈:**

A. log₂(position)  
B. position  
C. √position  
D. position²

**Correct Answer:** A  
**Explanation:** Doubling gives k such that 2^{k−1} < pos ≤ 2^k, so k=Θ(log pos).  
**Difficulty Level:** Hard

---

**Q27. Ternary search recurrence T(n)=T(n/3)+O(1) yields:**

A. T(n)=O(log₃ n)  
B. T(n)=O(log₂ n)  
C. T(n)=O(n)  
D. T(n)=O(1)

**Correct Answer:** A  
**Explanation:** Logarithmic in base 3; however, constant factor makes it less efficient than binary in practice.  
**Difficulty Level:** Hard

---

**Q28. For fractional cascading, searching in k sorted arrays of total size n is:**

A. O(k log(n/k) + k)  
B. O(k log n)  
C. O(n)  
D. O(log n)

**Correct Answer:** A  
**Explanation:** Preprocessing allows single binary search then O(1) transitions between arrays.  
**Difficulty Level:** Hard

---

**Q29. Searching in a sorted linked list is:**

A. O(log n) with binary search  
B. O(n) due to lack of random access  
C. O(√n) with skip pointers  
D. B or C depending on structure

**Correct Answer:** D  
**Explanation:** Standard linked list requires O(n); skip list can achieve O(log n) expected.  
**Difficulty Level:** Hard

---

**Q30. Lower bound for comparison-based searching in sorted array is:**

A. Ω(1)  
B. Ω(log n)  
C. Ω(n)  
D. Ω(√n)

**Correct Answer:** B  
**Explanation:** Decision tree must distinguish n+1 outcomes (not found or n positions); height is Ω(log n).  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 17 - Convex Hull](Chapter_17_Convex_Hull.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 19 - Greedy Method Introduction](Chapter_19_Greedy_Method_Introduction.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
