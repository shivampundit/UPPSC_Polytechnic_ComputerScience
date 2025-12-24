# Chapter 04: Complexity of Algorithms

## 1. Chapter Objective
To understand how to measure and express the efficiency of algorithms in terms of time and space complexity.

## 2. Syllabus Coverage
* **Topic:** Complexity of Algorithms  
* **Module:** 01 (Algorithm Fundamentals)

## 3. Conceptual Introduction
Not all algorithms are created equal. Two algorithms might solve the same problem, but one could be dramatically faster or use significantly less memory. Algorithm complexity provides a mathematical framework to compare and predict algorithm performance.

* **The Big Picture:** Complexity analysis helps us choose the right algorithm before writing a single line of code, saving countless hours of debugging and optimization.
* **Why It Matters:** A poorly chosen algorithm can make the difference between an app that responds instantly and one that crashes or takes hours to complete.

## 4. Core Theory Explanation

### A. What is Algorithm Complexity?

**Definition:**
Algorithm complexity is a measure of the amount of resources (time or space) required by an algorithm as a function of the input size.

**Two Main Types:**
1. **Time Complexity:** Amount of time taken to execute
2. **Space Complexity:** Amount of memory required

### B. Time Complexity

**Definition:** Time complexity measures the number of primitive operations (or steps) an algorithm performs as a function of input size n.

**Primitive Operations (counted as 1 unit):**
- Assignment: `x = 5`
- Arithmetic: `a + b`, `a * b`
- Comparison: `if (a < b)`
- Array access: `A[i]`
- Function call (excluding time inside function)

**Example 1 - Simple Loop:**
```python
sum = 0                    # 1 operation
for i in range(n):        # n iterations
    sum = sum + A[i]      # 2 operations per iteration (access + add)
return sum                # 1 operation
```
**Time Complexity Calculation:**
- Initialization: 1
- Loop executes n times: n × 2 = 2n
- Return: 1
- **Total: 2n + 2 operations**
- **Simplified: O(n)** (we'll learn notation in next chapter)

**Example 2 - Nested Loops:**
```python
count = 0                         # 1
for i in range(n):               # n iterations
    for j in range(n):           # n iterations (for each i)
        count = count + 1        # 1 operation
return count                     # 1
```
**Time Complexity Calculation:**
- Outer loop: n times
- Inner loop: n times for each outer iteration
- Total iterations: n × n = n²
- **Total: n² + 2 operations**
- **Simplified: O(n²)**

### C. Space Complexity

**Definition:** Space complexity measures the amount of memory used by an algorithm as a function of input size.

**Two Components:**
1. **Fixed Part:** Space for constants, program code, simple variables
2. **Variable Part:** Space that depends on input size (arrays, dynamic allocation, recursion stack)

**Example 1 - Iterative Sum:**
```python
def sum_array(A, n):
    sum = 0           # O(1) space - one variable
    for i in range(n):
        sum += A[i]
    return sum
```
**Space Complexity: O(1)** - constant extra space (only `sum` and `i`)

**Example 2 - Creating New Array:**
```python
def copy_array(A, n):
    B = [0] * n       # O(n) space - array of size n
    for i in range(n):
        B[i] = A[i]
    return B
```
**Space Complexity: O(n)** - array B of size n

**Example 3 - Recursive Factorial:**
```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n-1)
```
**Space Complexity: O(n)** - recursion stack depth is n

### D. Analyzing Different Code Constructs

**1. Sequential Statements:**
```python
x = 5              # O(1)
y = 10             # O(1)
z = x + y          # O(1)
```
**Total: O(1)** - constant time

**2. Conditional Statements:**
```python
if condition:      # O(1)
    # block A      # T1 time
else:
    # block B      # T2 time
```
**Total: O(1) + max(T1, T2)** - worst case between branches

**3. Simple Loops:**
```python
for i in range(n):
    print(i)       # O(1) operation
```
**Total: O(n)** - loop runs n times

**4. Nested Loops:**
```python
for i in range(n):        # outer: n times
    for j in range(n):    # inner: n times
        print(i, j)       # O(1) operation
```
**Total: O(n²)** - n × n iterations

**5. Logarithmic Loops:**
```python
i = 1
while i < n:
    print(i)
    i = i * 2     # i doubles each time
```
**Analysis:**
- i takes values: 1, 2, 4, 8, 16, ..., until i ≥ n
- Number of iterations: log₂(n)
- **Total: O(log n)**

**6. Dependent Nested Loops:**
```python
for i in range(n):           # outer: n times
    for j in range(i):       # inner: 0, 1, 2, ..., n-1 times
        print(i, j)
```
**Analysis:**
- Inner loop runs: 0 + 1 + 2 + ... + (n-1) = n(n-1)/2
- **Total: O(n²)**

### E. Common Time Complexities (from best to worst)

| Complexity | Name | Example | Operations for n=100 |
|:---|:---|:---|:---|
| O(1) | Constant | Array access | 1 |
| O(log n) | Logarithmic | Binary search | ~7 |
| O(n) | Linear | Linear search | 100 |
| O(n log n) | Linearithmic | Merge sort | ~700 |
| O(n²) | Quadratic | Bubble sort | 10,000 |
| O(n³) | Cubic | Matrix multiplication | 1,000,000 |
| O(2ⁿ) | Exponential | Subset generation | 1.27 × 10³⁰ |
| O(n!) | Factorial | Permutation generation | 9.3 × 10¹⁵⁷ |

**Growth Comparison:**
For n = 20:
- O(log n) ≈ 4
- O(n) = 20
- O(n log n) ≈ 86
- O(n²) = 400
- O(2ⁿ) = 1,048,576
- O(n!) = 2.4 × 10¹⁸

## 5. Definitions & Key Terminology

| Term | Definition |
|:---|:---|
| **Time Complexity** | Number of operations as function of input size |
| **Space Complexity** | Memory required as function of input size |
| **Auxiliary Space** | Extra space used excluding input size |
| **Best Case** | Minimum time/space for most favorable input |
| **Average Case** | Expected time/space over all inputs |
| **Worst Case** | Maximum time/space for least favorable input |
| **Amortized Complexity** | Average performance over sequence of operations |

## 6. Visual Learning

**TABLE: Time Complexity of Common Operations**
| Data Structure | Access | Search | Insertion | Deletion |
|:---|:---:|:---:|:---:|:---:|
| Array | O(1) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1) | O(1) |
| Stack | O(n) | O(n) | O(1) | O(1) |
| Queue | O(n) | O(n) | O(1) | O(1) |
| Hash Table | - | O(1) avg | O(1) avg | O(1) avg |
| Binary Search Tree | O(log n) | O(log n) | O(log n) | O(log n) |

**DIAGRAM: Growth Rate Comparison**
```
Time (operations)
↑
│                                    O(n!)
│                                   /
│                              O(2ⁿ)/
│                               /  /
│                          O(n³) /
│                           /   /
│                      O(n²)  /
│                       /    /
│                O(n log n)/
│                  /     /
│             O(n)    /
│              /    /
│        O(log n) /
│          /    /
│    O(1)_____/___________________→ Input size (n)
```

## 7. Important Formulas

**Sum of First n Natural Numbers:**
```
1 + 2 + 3 + ... + n = n(n+1)/2 = O(n²)
```

**Sum of Geometric Series:**
```
1 + 2 + 4 + 8 + ... + 2ⁿ = 2ⁿ⁺¹ - 1 = O(2ⁿ)
```

**Logarithm Properties:**
```
log(ab) = log(a) + log(b)
log(aᵇ) = b × log(a)
log_a(b) = log(b) / log(a)
```

## 8. Solved Examples

**Example 1:** Analyze the following code:
```python
def function1(n):
    for i in range(n):        # n times
        for j in range(i, n): # (n-i) times
            print(i, j)       # O(1)
```

**Solution:**
- Outer loop: i = 0, 1, 2, ..., n-1
- Inner loop iterations: n, n-1, n-2, ..., 1
- Total: n + (n-1) + (n-2) + ... + 1 = n(n+1)/2
- **Time Complexity: O(n²)**

**Example 2:** Analyze the following code:
```python
def function2(n):
    i = 1
    while i < n:
        j = 1
        while j < n:
            print(i, j)
            j = j * 2
        i = i + 1
```

**Solution:**
- Outer loop: i goes from 1 to n-1 → n iterations
- Inner loop: j doubles (1, 2, 4, 8, ...) → log n iterations
- Total: n × log n
- **Time Complexity: O(n log n)**

**Example 3:** Analyze space complexity:
```python
def function3(n):
    A = [0] * n           # O(n) space
    B = [0] * n           # O(n) space
    for i in range(n):
        A[i] = B[i] + 1   # O(1) space
    return A
```

**Solution:**
- Array A: O(n)
- Array B: O(n)
- Variables i, etc.: O(1)
- **Total Space Complexity: O(n) + O(n) + O(1) = O(n)**

## 9. Lecturer Notes

* **Analogy:** Compare complexity to fuel efficiency:
  - O(1): Electric scooter - constant energy per trip
  - O(n): Bicycle - energy proportional to distance
  - O(n²): Old truck - energy increases quadratically
  - O(2ⁿ): Rocket - exponential fuel consumption

* **Common Mistakes:**
  - Counting every single operation instead of focusing on dominant term
  - Forgetting to analyze space complexity
  - Confusing worst case with average case

* **Teaching Tip:** Use visual demonstrations showing how execution time grows with input size

## 10. Exam-Oriented Highlights

* **V. Imp:** Time complexity analysis of loops (single, nested, logarithmic)
* **V. Imp:** Space complexity including recursion stack
* **V. Imp:** Comparing complexities: O(1) < O(log n) < O(n) < O(n log n) < O(n²)
* **Imp:** Sum formulas: arithmetic series, geometric series
* **Imp:** Analyzing conditional statements and their impact

## 11. Practice Problems

**Problem 1:** What is the time complexity?
```python
for i in range(n):
    for j in range(i * i):
        print(j)
```
**Answer:** O(n³) - inner loop runs 0, 1, 4, 9, ..., (n-1)² times

**Problem 2:** What is the space complexity of merge sort?
**Answer:** O(n) - auxiliary array for merging + O(log n) recursion stack = O(n)

## 12. Summary

- Time complexity measures operations count; space complexity measures memory usage
- Common complexities: O(1), O(log n), O(n), O(n log n), O(n²), O(2ⁿ), O(n!)
- Analyze loops by counting iterations
- Recursive algorithms have stack space overhead
- Always consider worst-case complexity for guarantees

---

## 📑 Navigation

⬅️ [Previous: Chapter 03 - Algorithms and Analysis](Chapter_03_Algorithms_and_Analysis.md) | 🏠 [Home](../../README.md) | ➡️ [Next: Chapter 05 - Growth of Functions](Chapter_05_Growth_of_Functions.md)

---

**Master complexity analysis - it's the foundation of algorithm design!**
