# Chapter-Wise Numerical Problems - Data Structures

## Module 1: Elementary Data Organization & Complexity

### Chapter 01-02: Arrays and Data Types

**Problem 1.1 (Easy):** An array A stores integers, with base address 2000. Each integer occupies 4 bytes. What is the address of A[10] (0-based indexing)?

**Solution:**
Address = Base + (index × size) = 2000 + (10 × 4) = 2000 + 40 = **2040**

---

**Problem 1.2 (Medium):** A 2D array A[20][30] is stored in row-major order with base address 1000. Each element is 2 bytes. Find the address of A[5][10].

**Solution:**
Row-major: Address = Base + ((i × cols) + j) × size
= 1000 + ((5 × 30) + 10) × 2
= 1000 + (150 + 10) × 2
= 1000 + 320 = **1320**

---

**Problem 1.3 (Hard):** A 3D array A[10][20][30] is stored in row-major order. Base address is 5000, element size is 4 bytes. Find address of A[2][3][4].

**Solution:**
Address = Base + ((i × (n₂ × n₃)) + (j × n₃) + k) × size
= 5000 + ((2 × (20 × 30)) + (3 × 30) + 4) × 4
= 5000 + ((2 × 600) + 90 + 4) × 4
= 5000 + (1200 + 90 + 4) × 4
= 5000 + 1294 × 4
= 5000 + 5176 = **10,176**

---

### Chapter 03-04: Time and Space Complexity

**Problem 2.1 (Easy):** Calculate time complexity of:
```c
for(int i=0; i<n; i++)
    sum += i;
```

**Solution:**
Single loop runs n times, each iteration is O(1).
Time Complexity: **O(n)**

---

**Problem 2.2 (Medium):** Calculate complexity:
```c
for(int i=0; i<n; i++)
    for(int j=0; j<i; j++)
        count++;
```

**Solution:**
Inner loop runs: 0 + 1 + 2 + ... + (n-1) times
Sum = n(n-1)/2 = (n² - n)/2
Time Complexity: **O(n²)**

---

**Problem 2.3 (Hard):** Find complexity:
```c
for(int i=1; i<=n; i=i*2)
    statement;
```

**Solution:**
Loop: i = 1, 2, 4, 8, ..., n
Number of iterations k where 2^k = n
Therefore k = log₂(n)
Time Complexity: **O(log n)**

---

### Chapter 05-06: Asymptotic Analysis

**Problem 3.1 (Medium):** An algorithm has time T(n) = 5n² + 3n + 100. Express in Big O, Big Omega, and Big Theta notation.

**Solution:**
- Drop constants and lower-order terms
- Dominant term: n²
- **O(n²)** - upper bound
- **Ω(n²)** - lower bound
- **Θ(n²)** - tight bound

---

**Problem 3.2 (Hard):** Solve recurrence: T(n) = 2T(n/2) + n using Master Theorem.

**Solution:**
T(n) = aT(n/b) + f(n) where a=2, b=2, f(n)=n
- n^(log_b(a)) = n^(log₂2) = n¹ = n
- f(n) = n = Θ(n^(log_b(a)))
- Case 2 of Master Theorem applies
- **T(n) = Θ(n log n)**

---

## Module 2: Linear Data Structures

### Chapter 07-09: Arrays and Sparse Matrices

**Problem 4.1 (Easy):** A sparse matrix is 100×100 with 50 non-zero elements. Calculate space savings using triplet representation vs. standard array.

**Solution:**
Standard array: 100 × 100 = 10,000 elements
Triplet: (rows, cols, values) for each non-zero = 3 × 50 = 150 + 3 (header) = 153
Space saving: (10,000 - 153) / 10,000 × 100% = **98.47%**

---

**Problem 4.2 (Medium):** Find the result of polynomial addition using arrays:
P(x) = 3x³ + 2x + 1
Q(x) = 5x³ + 4x² + 3

**Solution:**
Align by degree:
```
P: 3x³ + 0x² + 2x + 1
Q: 5x³ + 4x² + 0x + 3
Result: 8x³ + 4x² + 2x + 4
```
**R(x) = 8x³ + 4x² + 2x + 4**

---

### Chapter 10: Linked Lists

**Problem 5.1 (Easy):** In a singly linked list with n nodes, what is the time complexity to insert a node at:
a) Beginning
b) End (without tail pointer)
c) After a given node

**Solution:**
- a) Beginning: **O(1)** - just update head
- b) End: **O(n)** - traverse to find last node
- c) After given node: **O(1)** - pointer is already known

---

**Problem 5.2 (Medium):** A linked list has 100 nodes. Each node is 12 bytes (4 bytes data + 8 bytes pointer). What is total memory overhead compared to an array of 100 integers (4 bytes each)?

**Solution:**
Linked list: 100 × 12 = 1200 bytes
Array: 100 × 4 = 400 bytes
Overhead: 1200 - 400 = 800 bytes
Percentage overhead: (800/400) × 100% = **200%** (or 2× more memory)

---

### Chapter 11: Stacks

**Problem 6.1 (Easy):** Evaluate postfix expression: 5 3 + 2 *

**Solution:**
```
Step 1: Push 5, Push 3
Step 2: Pop 3, Pop 5, Calculate 5+3=8, Push 8
Step 3: Push 2
Step 4: Pop 2, Pop 8, Calculate 8*2=16, Push 16
Result: 16
```
**Answer: 16**

---

**Problem 6.2 (Medium):** Convert infix to postfix: A + B * C - D

**Solution:**
```
Symbol | Stack  | Postfix
-------|--------|--------
A      | empty  | A
+      | +      | A
B      | +      | AB
*      | +*     | AB
C      | +*     | ABC
-      | -      | ABC*+
D      | -      | ABC*+D
End    | empty  | ABC*+D-
```
**Postfix: ABC*+D-**

---

### Chapter 12: Queues

**Problem 7.1 (Easy):** A circular queue has size 5. Front=2, Rear=4. After one enqueue operation, what is the new Rear position?

**Solution:**
Rear = (Rear + 1) % SIZE = (4 + 1) % 5 = **0**

---

**Problem 7.2 (Medium):** In a circular queue of size 10, Front=7, Rear=9. How many elements can still be inserted?

**Solution:**
Circular queue keeps one space empty to distinguish full from empty.
Current elements: (Rear - Front + SIZE) % SIZE = (9 - 7 + 10) % 10 = 2
Maximum capacity: SIZE - 1 = 10 - 1 = 9
Available spaces: 9 - 2 = **7**

---

## Module 3: Searching and Sorting

### Chapter 13: Searching and Sorting

**Problem 8.1 (Easy):** Binary search on sorted array [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]. Find 23.

**Solution:**
```
Step 1: left=0, right=9, mid=4, arr[4]=16 < 23, left=5
Step 2: left=5, right=9, mid=7, arr[7]=56 > 23, right=6
Step 3: left=5, right=6, mid=5, arr[5]=23 → Found!
```
**Found at index 5 in 3 comparisons**

---

**Problem 8.2 (Medium):** Compare number of comparisons for sorting array [5, 2, 8, 1, 9] using:
a) Bubble sort (worst case)
b) Selection sort

**Solution:**
n = 5

a) **Bubble Sort:**
- Pass 1: 4 comparisons
- Pass 2: 3 comparisons
- Pass 3: 2 comparisons
- Pass 4: 1 comparison
- Total: 4+3+2+1 = **10 comparisons**

b) **Selection Sort:**
- Always n(n-1)/2 = 5×4/2 = **10 comparisons**

---

**Problem 8.3 (Hard):** An array has 1 million elements. Compare time for:
a) Linear search: O(n)
b) Binary search: O(log n)
Assume 1 comparison = 1 microsecond.

**Solution:**
n = 1,000,000

a) Linear search worst case: 1,000,000 comparisons = **1 second**
b) Binary search: log₂(1,000,000) ≈ 20 comparisons = **20 microseconds**

Binary search is **50,000× faster**

---

## Module 4: Trees and Graphs

### Chapter 14: Graphs

**Problem 9.1 (Easy):** A graph has 10 vertices. What is the maximum number of edges if it's:
a) Undirected graph
b) Directed graph

**Solution:**
a) Undirected: Each pair of vertices can have at most 1 edge
   Maximum = C(n,2) = n(n-1)/2 = 10×9/2 = **45 edges**

b) Directed: Each ordered pair can have an edge
   Maximum = n(n-1) = 10×9 = **90 edges**

---

**Problem 9.2 (Medium):** A connected graph has 8 vertices and 10 edges. Is it a tree? If not, how many edges should be removed?

**Solution:**
A tree with n vertices has exactly (n-1) edges.
Required edges: 8 - 1 = 7
Current edges: 10
Extra edges (cycles): 10 - 7 = **3 edges must be removed**
**Not a tree** (has 3 cycles)

---

### Chapter 15-16: Trees and Binary Trees

**Problem 10.1 (Easy):** A complete binary tree has 15 nodes. What is its height?

**Solution:**
Complete binary tree height h satisfies: 2^h ≤ n < 2^(h+1)
2^h ≤ 15 < 2^(h+1)
2^3 ≤ 15 < 2^4
8 ≤ 15 < 16
Height h = **3** (0-indexed) or **4 levels** (1-indexed)

---

**Problem 10.2 (Medium):** A binary tree has 20 nodes. What are the minimum and maximum possible heights?

**Solution:**
- **Minimum height** (complete tree): ⌊log₂ 20⌋ = ⌊4.32⌋ = **4**
- **Maximum height** (skewed tree): n - 1 = 20 - 1 = **19**

---

**Problem 10.3 (Hard):** A full binary tree has 100 leaf nodes. How many internal nodes does it have?

**Solution:**
In a full binary tree:
- Each internal node has exactly 2 children
- If L = leaf nodes, I = internal nodes
- Total nodes: L + I = 2I + 1 (property of full binary tree)
- Therefore: I = L - 1

Internal nodes: 100 - 1 = **99**
Total nodes: 100 + 99 = **199**

---

### Chapter 17: Hashing and B+ Trees

**Problem 11.1 (Easy):** Hash function h(k) = k % 10. Where do keys 23, 45, 67 map?

**Solution:**
- 23 % 10 = **3**
- 45 % 10 = **5**
- 67 % 10 = **7**

---

**Problem 11.2 (Medium):** A hash table of size 13 uses h(k) = k % 13. Insert keys: 26, 39, 52 using:
a) Linear probing
b) Quadratic probing

**Solution:**
a) **Linear probing:**
- 26 % 13 = 0 → Insert at 0
- 39 % 13 = 0 → Collision → Try 1 → Insert at 1
- 52 % 13 = 0 → Collision → Try 1 (occupied) → Try 2 → Insert at 2

b) **Quadratic probing:**
- 26 % 13 = 0 → Insert at 0
- 39 % 13 = 0 → Collision → Try (0+1²)%13 = 1 → Insert at 1
- 52 % 13 = 0 → Collision → Try (0+1²)%13 = 1 (occupied) → Try (0+2²)%13 = 4 → Insert at 4

---

**Problem 11.3 (Hard):** A B+ tree of order 4 (max 3 keys per node) stores keys: 10, 20, 30, 40, 50. Draw the tree structure.

**Solution:**
```
Order 4 means: 2 ≤ keys ≤ 3 per node

          [30]
         /    \
    [10,20]  [30,40,50]
```

After inserting 60 (would exceed 3 keys):
```
          [30, 50]
         /    |    \
    [10,20] [30,40] [50,60]
```

---

## Practice Tips

1. **Array Address Calculation:** Memorize the formula for different storage orders
2. **Complexity Analysis:** Practice counting loop iterations for nested structures
3. **Stack/Queue:** Work through step-by-step execution of operations
4. **Tree Problems:** Draw diagrams to visualize structure
5. **Graph Problems:** Use adjacency lists/matrices for calculations
6. **Hashing:** Practice collision resolution techniques

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Formula Sheet](Formula_Sheet.md) | [🏠 Table of Contents](../README.md) | [Next: Solved Numerical Problems ➡️](Solved_Numerical_Problems.md)

</div>
