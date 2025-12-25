# Chapter 08: Arrays and Applications - MCQs

## Level 1: Basic / Conceptual

**Q1. An array is a collection of:**

A. Different data types  
B. Elements of the same type stored in contiguous memory  
C. Random memory locations  
D. Pointers only

**Correct Answer:** B  
**Explanation:**  
Arrays store elements of the same data type in contiguous (adjacent) memory locations. This allows constant-time O(1) access using index calculation: Address = Base + (index × size).  
**Difficulty Level:** Easy

---

**Q2. The time complexity to access an element in an array by index is:**

A. O(1)  
B. O(n)  
C. O(log n)  
D. O(n²)

**Correct Answer:** A  
**Explanation:**  
Array elements can be accessed directly using their index through address calculation. This is a constant-time O(1) operation regardless of array size.  
**Difficulty Level:** Easy

---

**Q3. The main disadvantage of arrays is:**

A. Slow access time  
B. Fixed size (in static arrays)  
C. Cannot store numbers  
D. Complex implementation

**Correct Answer:** B  
**Explanation:**  
Static arrays have fixed size determined at creation time. Once created, they cannot grow or shrink, potentially wasting memory or running out of space. Dynamic arrays address this limitation.  
**Difficulty Level:** Easy

---

**Q4. In a 0-indexed array of size n, the valid indices are:**

A. 1 to n  
B. 0 to n  
C. 0 to n-1  
D. 1 to n-1

**Correct Answer:** C  
**Explanation:**  
In 0-indexed arrays (used in C, Java, Python), indices start at 0 and go up to n-1, where n is the array size. For example, array of size 5 has valid indices 0, 1, 2, 3, 4.  
**Difficulty Level:** Easy

---

**Q5. Which operation is most efficient in an array?**

A. Inserting at the beginning  
B. Accessing element by index  
C. Inserting in the middle  
D. Searching for an element

**Correct Answer:** B  
**Explanation:**  
Accessing an element by index is O(1) - most efficient. Insertion/deletion requires shifting elements O(n). Searching unsorted array requires O(n) linear scan.  
**Difficulty Level:** Easy

---

**Q6. A two-dimensional array is stored as:**

A. Separate arrays  
B. One-dimensional array in row-major or column-major order  
C. Linked structure  
D. Tree structure

**Correct Answer:** B  
**Explanation:**  
2D arrays are stored as 1D arrays in memory. Row-major order stores rows consecutively; column-major order stores columns consecutively. The 2D structure is a logical view.  
**Difficulty Level:** Easy

---

**Q7. Dynamic arrays (like ArrayList, vector) grow by:**

A. Adding one element at a time  
B. Allocating new larger array and copying elements  
C. Using linked lists  
D. Never growing

**Correct Answer:** B  
**Explanation:**  
When a dynamic array reaches capacity, it allocates a new larger array (typically double the size), copies all elements to the new array, and deallocates the old one. This amortizes to O(1) per insertion.  
**Difficulty Level:** Easy

---

**Q8. The time complexity to insert an element at the END of a dynamic array (with available space) is:**

A. O(1)  
B. O(n)  
C. O(log n)  
D. O(n²)

**Correct Answer:** A  
**Explanation:**  
When space is available, inserting at the end just requires placing the element at the next index and incrementing size - O(1). If resizing is needed, amortized cost is still O(1).  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. For an array A with base address 1000, element size 4 bytes, what is address of A[5]?**

A. 1005  
B. 1020  
C. 1024  
D. 2000

**Correct Answer:** B  
**Explanation:**  
Address(A[5]) = Base + (index × size) = 1000 + (5 × 4) = 1000 + 20 = 1020. This formula works for 0-indexed arrays.  
**Difficulty Level:** Medium

---

**Q10. The time complexity to delete an element from the middle of an array is:**

A. O(1)  
B. O(n)  
C. O(log n)  
D. O(n log n)

**Correct Answer:** B  
**Explanation:**  
Deleting from middle requires shifting all subsequent elements left by one position to fill the gap. This requires O(n) operations in worst case.  
**Difficulty Level:** Medium

---

**Q11. Rotating an array [1,2,3,4,5] by 2 positions to the right gives:**

A. [1,2,3,4,5]  
B. [3,4,5,1,2]  
C. [4,5,1,2,3]  
D. [2,3,4,5,1]

**Correct Answer:** C  
**Explanation:**  
Right rotation by 2 moves last 2 elements to front: [1,2,3,4,5] → [4,5,1,2,3]. Can be done efficiently using reversal algorithm in O(n) time, O(1) space.  
**Difficulty Level:** Medium

---

**Q12. Finding the maximum element in an unsorted array requires:**

A. O(1) time  
B. O(log n) time  
C. O(n) time  
D. O(n²) time

**Correct Answer:** C  
**Explanation:**  
To find maximum in unsorted array, you must examine all n elements at least once. Best algorithm: single pass tracking maximum seen so far - O(n) time, O(1) space.  
**Difficulty Level:** Medium

---

**Q13. The two-pointer technique is commonly used for:**

A. Sorting only  
B. Finding pairs with given sum, reversing array  
C. Matrix operations  
D. Tree traversal

**Correct Answer:** B  
**Explanation:**  
Two-pointer technique uses two indices moving toward each other or in same direction. Common for: finding pairs summing to target, removing duplicates, reversing array, merging sorted arrays.  
**Difficulty Level:** Medium

---

**Q14. Kadane's algorithm is used to find:**

A. Maximum element  
B. Maximum subarray sum  
C. Minimum element  
D. Array median

**Correct Answer:** B  
**Explanation:**  
Kadane's algorithm finds the contiguous subarray with maximum sum in O(n) time. It maintains running sum, resetting to 0 when sum becomes negative.  
**Difficulty Level:** Medium

---

**Q15. In a circular array implementation of queue:**

A. Front and rear can wrap around  
B. Only front wraps  
C. Only rear wraps  
D. No wrapping occurs

**Correct Answer:** A  
**Explanation:**  
Circular array uses modulo arithmetic: rear = (rear + 1) % size and front = (front + 1) % size. Both indices wrap around to beginning when reaching end, maximizing space utilization.  
**Difficulty Level:** Medium

---

**Q16. The Boyer-Moore majority vote algorithm finds:**

A. Maximum element  
B. Element appearing more than n/2 times  
C. Minimum element  
D. Median

**Correct Answer:** B  
**Explanation:**  
Boyer-Moore majority vote algorithm finds the majority element (appearing > n/2 times) in O(n) time, O(1) space. Uses candidate selection with counter.  
**Difficulty Level:** Medium

---

**Q17. Array partitioning in QuickSort:**

A. Sorts entire array  
B. Places pivot in correct position with smaller elements left, larger right  
C. Finds median  
D. Reverses array

**Correct Answer:** B  
**Explanation:**  
Partitioning rearranges array so all elements ≤ pivot are on left, all elements > pivot are on right, with pivot in its final sorted position. This is done in O(n) time.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. The time complexity of the Dutch National Flag problem (sorting 0s, 1s, 2s) using optimal algorithm is:**

A. O(n²)  
B. O(n log n)  
C. O(n)  
D. O(1)

**Correct Answer:** C  
**Explanation:**  
Dutch National Flag algorithm uses three pointers (low, mid, high) to sort 0s, 1s, 2s in a single pass - O(n) time, O(1) space. No need for comparison-based sorting.  
**Difficulty Level:** Hard

---

**Q19. For a 2D array A[m][n] in row-major order, address of A[i][j] is:**

A. Base + (i + j) × size  
B. Base + (i × n + j) × size  
C. Base + (j × m + i) × size  
D. Base + (i × j) × size

**Correct Answer:** B  
**Explanation:**  
Row-major: elements of each row stored consecutively. Linear index = i × n + j (row i has n elements before row start, then j more). Address = Base + linear_index × size.  
**Difficulty Level:** Hard

---

**Q20. The sliding window technique reduces complexity from O(nk) to:**

A. O(n²)  
B. O(n)  
C. O(k)  
D. O(n log k)

**Correct Answer:** B  
**Explanation:**  
Sliding window maintains a window of size k, sliding one element at a time. Instead of recalculating from scratch (O(k) per position, total O(nk)), it updates incrementally - O(n) total.  
**Difficulty Level:** Hard

---

**Q21. In-place array rotation by d positions (reversal algorithm) has:**

A. O(n) time, O(n) space  
B. O(n) time, O(1) space  
C. O(n²) time, O(1) space  
D. O(log n) time, O(1) space

**Correct Answer:** B  
**Explanation:**  
Reversal algorithm: reverse first d elements, reverse remaining n-d elements, reverse entire array. Three reversals, each O(n/2), total O(n) time with O(1) extra space.  
**Difficulty Level:** Hard

---

**Q22. The median of medians algorithm finds kth smallest element in:**

A. O(n²) worst case  
B. O(n log n) worst case  
C. O(n) worst case  
D. O(n) average, O(n²) worst case

**Correct Answer:** C  
**Explanation:**  
Median of medians guarantees O(n) worst-case time for selection by carefully choosing pivot. Unlike quickselect (O(n) average, O(n²) worst), it ensures good pivots.  
**Difficulty Level:** Hard

---

**Q23. Matrix multiplication C = A × B where A is m×n and B is n×p has complexity:**

A. O(mnp)  
B. O(mn + np)  
C. O(max(m,n,p))  
D. O(m + n + p)

**Correct Answer:** A  
**Explanation:**  
Standard matrix multiplication has three nested loops: for each of m rows of A, for each of p columns of B, sum over n elements. Total: O(m × n × p) operations.  
**Difficulty Level:** Hard

---

**Q24. Moore's voting algorithm for majority element has:**

A. O(n²) time  
B. O(n log n) time  
C. O(n) time, O(n) space  
D. O(n) time, O(1) space

**Correct Answer:** D  
**Explanation:**  
Boyer-Moore voting uses one candidate variable and one counter, making single pass through array. O(n) time, O(1) space. Note: requires verification pass if majority might not exist.  
**Difficulty Level:** Hard

---

**Q25. For sparse arrays (mostly zeros), which representation saves space?**

A. Standard 2D array  
B. Triplet form (row, column, value)  
C. Jagged array  
D. Linked array

**Correct Answer:** B  
**Explanation:**  
Sparse matrix represented as list of triplets (row, col, value) for non-zero elements only. If array has n² elements but only k non-zeros, space reduces from O(n²) to O(k).  
**Difficulty Level:** Hard

---

**Q26. The prefix sum (cumulative sum) array technique reduces range sum query from O(n) to:**

A. O(1)  
B. O(log n)  
C. O(√n)  
D. O(n)

**Correct Answer:** A  
**Explanation:**  
After O(n) preprocessing to build prefix sum array, any range sum [i,j] can be computed as prefix[j] - prefix[i-1] in O(1) time. Trades O(n) space for O(1) queries.  
**Difficulty Level:** Hard

---

**Q27. In column-major order, A[i][j] address formula for m×n array is:**

A. Base + (i × n + j) × size  
B. Base + (j × m + i) × size  
C. Base + (i + j) × size  
D. Base + (i × j) × size

**Correct Answer:** B  
**Explanation:**  
Column-major: elements of each column stored consecutively. Linear index = j × m + i (column j has m elements before column start, then i more). Used in Fortran, MATLAB.  
**Difficulty Level:** Hard

---

**Q28. The time complexity to merge k sorted arrays of total n elements is:**

A. O(n)  
B. O(n log k)  
C. O(n log n)  
D. O(nk)

**Correct Answer:** B  
**Explanation:**  
Using min-heap of size k: extract min takes O(log k), done n times total. Total: O(n log k). Without heap, naive approach would be O(nk).  
**Difficulty Level:** Hard

---

**Q29. Trapping rainwater problem in array represents:**

A. Sorting problem  
B. Finding trapped water between bars  
C. Matrix problem  
D. String matching

**Correct Answer:** B  
**Explanation:**  
Given array representing bar heights, find total water trapped between bars. Optimal solution uses two pointers or precomputed max arrays - O(n) time, O(1) or O(n) space depending on approach.  
**Difficulty Level:** Hard

---

**Q30. Stock buy-sell problem (one transaction) can be solved in:**

A. O(n²) brute force only  
B. O(n) single pass  
C. O(n log n) sorting  
D. O(2ⁿ) trying all combinations

**Correct Answer:** B  
**Explanation:**  
Track minimum price seen so far and maximum profit. Single pass through array: O(n) time, O(1) space. At each price, calculate profit if selling today after buying at minimum.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 07 MCQs](Chapter_07_Abstract_Data_Types.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 09 MCQs ➡️](Chapter_09_Sparse_Matrices.md)

</div>
