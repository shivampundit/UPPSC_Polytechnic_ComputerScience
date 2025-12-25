# Chapter 04: Time and Space Complexity

## 1. Chapter Objective
To understand how to analyze and express algorithm efficiency using time and space complexity, and to learn the mathematical foundations for comparing algorithms.

## 2. Syllabus Coverage
* **Topic:** Time and Space Complexity
* **Module:** 01 (Elementary Data Organization)

## 3. Conceptual Introduction
When we design an algorithm, we need a way to predict its performance—not in seconds or minutes, but in terms of how it scales as input grows. This is where complexity analysis comes in.

* **Why It Matters:** A difference between O(n) and O(n²) might not matter for 10 items, but for 1 million items, it's the difference between instant and overnight processing.
* **The Goal:** Express algorithm efficiency mathematically, independent of hardware or programming language.

## 4. Core Theory Explanation

### A. Time Complexity

**Definition:** Time complexity is a function T(n) that represents the number of basic operations performed by an algorithm as a function of input size n.

**What We Count:**
- Comparisons
- Arithmetic operations (+, -, *, /)
- Assignments
- Array/memory accesses
- Function calls

**What We DON'T Count:**
- Variable declarations
- Comments
- Return statements (usually)

### B. Space Complexity

**Definition:** Space complexity is a function S(n) that represents the total memory space required by an algorithm as a function of input size n.

**Components:**
1. **Fixed Part:** Space for code, simple variables, constants
   - Independent of input size
2. **Variable Part:** Space that depends on input size
   - Input data
   - Temporary variables
   - Recursion stack space

**Formula:**
```
S(n) = Fixed Space + Variable Space
     = c + Space(n)
```

### C. How to Calculate Time Complexity

**Step-by-Step Process:**

1. Identify the basic operations
2. Count how many times each operation executes
3. Sum up all operations
4. Express as function of n
5. Simplify by keeping dominant term

**Example:**
```
Algorithm: Sum of array
for i = 0 to n-1 do        // Runs n times
    sum = sum + A[i]       // 2 operations (access + add)
                           // Runs n times

Total: n × 2 = 2n operations
Time Complexity: T(n) = 2n = O(n)
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Time Complexity** | The computational complexity describing the time taken by an algorithm to run as a function of input size. |
| **Space Complexity** | The amount of memory space required by an algorithm to execute as a function of input size. |
| **Auxiliary Space** | Extra space used by the algorithm beyond the input data. |
| **In-place Algorithm** | Algorithm that requires O(1) extra space (constant space). |
| **Recursive Depth** | Maximum number of recursive calls in the call stack simultaneously. |

## 6. Visual Learning 🎨

### 📊 Diagram 1: Complexity Classes Comparison

```
Time (operations)
    │
10⁹ │                                       ╱ O(2ⁿ)
    │                                    ╱╱╱
10⁶ │                              ╱╱╱╱╱
    │                         ╱╱╱╱╱  O(n³)
10³ │                    ╱╱╱╱╱
    │              ╱╱╱╱╱ O(n²)
100 │        ╱╱╱╱╱
    │   ╱╱╱╱ O(n log n)
 10 │ ╱╱╱ O(n)
    │╱ O(log n)
  1 │─ O(1)
    └──────────────────────────────────────── Input Size (n)
    1   10   100   1000  10000  100000
```

### 📊 Table: Common Time Complexities

| Complexity | Name | Example | n=10 | n=100 | n=1000 |
|:-----------|:-----|:--------|:-----|:------|:-------|
| O(1) | Constant | Array access | 1 | 1 | 1 |
| O(log n) | Logarithmic | Binary search | 3 | 7 | 10 |
| O(n) | Linear | Linear search | 10 | 100 | 1,000 |
| O(n log n) | Linearithmic | Merge sort | 30 | 664 | 9,966 |
| O(n²) | Quadratic | Bubble sort | 100 | 10,000 | 1,000,000 |
| O(n³) | Cubic | Matrix mult. | 1,000 | 1,000,000 | 1,000,000,000 |
| O(2ⁿ) | Exponential | Subset generation | 1,024 | 1.27×10³⁰ | ∞ |
| O(n!) | Factorial | Permutations | 3,628,800 | ∞ | ∞ |

### 🔄 Flowchart: Analyzing Time Complexity

```
        ┌──────────────────┐
        │  Start: Code     │
        └────────┬─────────┘
                 │
                 ▼
        ┌──────────────────┐
        │ Simple statement │ ──→ O(1)
        │  (no loop)?      │
        └────────┬─────────┘
                 │ No
                 ▼
        ┌──────────────────┐
        │  Single loop     │ ──→ O(n)
        │  (1 to n)?       │
        └────────┬─────────┘
                 │ No
                 ▼
        ┌──────────────────┐
        │  Nested loops    │ ──→ O(n²), O(n³)
        │  (2 or 3)?       │
        └────────┬─────────┘
                 │ No
                 ▼
        ┌──────────────────┐
        │ Dividing problem │ ──→ O(log n)
        │  (binary)?       │
        └────────┬─────────┘
                 │ No
                 ▼
        ┌──────────────────┐
        │ Recursion with   │ ──→ O(n log n)
        │ divide?          │  or O(2ⁿ)
        └──────────────────┘
```

## 7. Examples with Detailed Analysis

### Example 1: Constant Time - O(1)
```cpp
int getFirst(int arr[], int n) {
    return arr[0];  // Single operation
}
// Time: O(1) - independent of n
// Space: O(1) - no extra space
```

### Example 2: Linear Time - O(n)
```cpp
int sum(int arr[], int n) {
    int total = 0;           // 1 operation
    for(int i=0; i<n; i++) { // n iterations
        total += arr[i];     // 2 operations per iteration
    }
    return total;            // 1 operation
}
// Time: T(n) = 1 + n×2 + 1 = 2n + 2 = O(n)
// Space: O(1) - fixed variables only
```

### Example 3: Quadratic Time - O(n²)
```cpp
void bubbleSort(int arr[], int n) {
    for(int i=0; i<n; i++) {        // n iterations
        for(int j=0; j<n-1; j++) {  // n-1 iterations
            if(arr[j] > arr[j+1]) {
                swap(arr[j], arr[j+1]);
            }
        }
    }
}
// Time: T(n) = n × (n-1) × c = O(n²)
// Space: O(1) - in-place sorting
```

### Example 4: Logarithmic Time - O(log n)
```cpp
int binarySearch(int arr[], int n, int x) {
    int left = 0, right = n-1;
    while(left <= right) {           // Runs log₂(n) times
        int mid = (left + right) / 2;
        if(arr[mid] == x) return mid;
        else if(arr[mid] < x) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
// Time: O(log n) - halves search space each time
// Space: O(1) - few variables
```

### Example 5: Linearithmic Time - O(n log n)
```cpp
void mergeSort(int arr[], int left, int right) {
    if(left < right) {
        int mid = (left + right) / 2;
        mergeSort(arr, left, mid);      // T(n/2)
        mergeSort(arr, mid+1, right);   // T(n/2)
        merge(arr, left, mid, right);   // O(n)
    }
}
// Time: T(n) = 2T(n/2) + O(n) = O(n log n)
// Space: O(n) - for merge array
```

## 8. Space Complexity Analysis

### Example 1: Constant Space - O(1)
```cpp
int factorial(int n) {
    int result = 1;
    for(int i=1; i<=n; i++)
        result *= i;
    return result;
}
// Space: O(1) - only result and i variables
```

### Example 2: Linear Space - O(n)
```cpp
int fibonacci(int n, int memo[]) {
    memo[0] = 0;
    memo[1] = 1;
    for(int i=2; i<=n; i++)
        memo[i] = memo[i-1] + memo[i-2];
    return memo[n];
}
// Space: O(n) - memo array of size n
```

### Example 3: Recursive Space - O(n)
```cpp
int factorialRecursive(int n) {
    if(n <= 1) return 1;
    return n * factorialRecursive(n-1);
}
// Space: O(n) - recursion stack depth n
```

## 9. Analyzing Complex Code

### Example: Nested Loops with Different Ranges
```cpp
for(int i=0; i<n; i++) {        // n times
    for(int j=0; j<i; j++) {    // 0,1,2,...,n-1 times
        // some operation
    }
}

Total operations: 0 + 1 + 2 + ... + (n-1)
                = n(n-1)/2
                = (n² - n)/2
Time Complexity: O(n²)
```

### Example: Multiple Loops
```cpp
for(int i=0; i<n; i++)      // O(n)
    arr[i] = i;

for(int i=0; i<n; i++)      // O(n)
    for(int j=0; j<n; j++)  // O(n)
        matrix[i][j] = 0;

// Total: O(n) + O(n²) = O(n²) - keep dominant term
```

## 10. Lecturer Notes

* **Analogy:** Think of complexity like reading a book:
  - **O(1):** Reading title on cover (instant)
  - **O(log n):** Using index to find page (very fast)
  - **O(n):** Reading every page once (linear)
  - **O(n²):** Reading every page for each page (very slow)
  - **O(2ⁿ):** Reading every possible combination (impossible for large books)

* **Teaching Tip:** Use visual graphs to show how different complexities grow with input size.

* **Common Mistake:** Students often forget to consider recursion stack space in space complexity.

## 11. Exam-Oriented Highlights

* **V. Imp:** Know how to derive time complexity from code by counting operations.
* **V. Imp:** Understand that we keep only the dominant (fastest-growing) term.
* **Q:** What's the difference between O(n) and O(2n)?
  **A:** Both are O(n) - constants are dropped in complexity analysis.
* **Q:** Which is better: O(n log n) or O(n²)?
  **A:** O(n log n) is better - grows much slower for large n.

## 12. Rules for Complexity Calculation

1. **Drop Constants:** O(2n) = O(n), O(n/2) = O(n)
2. **Keep Dominant Term:** O(n² + n) = O(n²)
3. **Separate Terms:** O(n + m) stays as O(n + m) if both vary
4. **Nested = Multiply:** Nested loops multiply complexities
5. **Sequential = Add:** Sequential operations add complexities
6. **Logarithm Base:** O(log₂ n) = O(log₁₀ n) - base doesn't matter

## 13. Best, Average, and Worst Case

```
Example: Linear Search

Best Case: Element at first position → O(1)
Average Case: Element in middle → O(n/2) = O(n)
Worst Case: Element at end or not present → O(n)

We usually analyze Worst Case because:
- Provides guarantee
- Often most important for safety-critical systems
- Easier to analyze mathematically
```

## 14. Key Takeaways

1. ✅ Time complexity measures operations count as function of input size
2. ✅ Space complexity measures memory usage as function of input size
3. ✅ Drop constants and lower-order terms in analysis
4. ✅ Nested structures multiply complexities
5. ✅ Sequential structures add complexities
6. ✅ Consider recursion stack in space complexity
7. ✅ O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)

## 15. Summary

Time and space complexity provide a mathematical framework for analyzing algorithm efficiency. Time complexity measures how execution time grows with input size, while space complexity measures memory usage growth. By analyzing these complexities, we can predict algorithm performance and choose the most efficient solution. Understanding complexity is essential for writing scalable software that performs well even with large datasets.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 03: Algorithms and Efficiency](Chapter_03_Algorithms_and_Efficiency.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 05: Asymptotic Notations ➡️](../Module_02_Asymptotic_Analysis/Chapter_05_Asymptotic_Notations.md)

</div>
