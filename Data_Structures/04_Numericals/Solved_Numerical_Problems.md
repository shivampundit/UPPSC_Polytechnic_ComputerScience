# Solved Numerical Problems - Data Structures

## Problem 1: Array Address Calculation (Column-Major Order)

**Question:** A 2D array A[1:5, 1:6] is stored in column-major order with base address 1000. Each element occupies 4 bytes. Calculate the address of A[3][4].

**Solution:**

**Step 1:** Identify the parameters
- Base address (B) = 1000
- Row bounds: L₁ = 1, U₁ = 5
- Column bounds: L₂ = 1, U₂ = 6
- Element size (W) = 4 bytes
- Target: i = 3, j = 4

**Step 2:** Apply column-major formula
```
Address = B + ((j - L₂) × (U₁ - L₁ + 1) + (i - L₁)) × W
```

**Step 3:** Substitute values
```
Address = 1000 + ((4 - 1) × (5 - 1 + 1) + (3 - 1)) × 4
        = 1000 + ((3 × 5) + 2) × 4
        = 1000 + (15 + 2) × 4
        = 1000 + 17 × 4
        = 1000 + 68
        = 1068
```

**Answer: 1068**

**Key Concept:** In column-major order, elements of the same column are stored contiguously.

---

## Problem 2: Time Complexity of Nested Loops

**Question:** Determine the time complexity of the following code:
```c
int sum = 0;
for(int i = 1; i <= n; i++) {
    for(int j = 1; j <= i*i; j++) {
        sum++;
    }
}
```

**Solution:**

**Step 1:** Analyze outer loop
- Runs from i=1 to i=n
- Total iterations: n

**Step 2:** Analyze inner loop for each i
- When i=1: inner runs 1² = 1 time
- When i=2: inner runs 2² = 4 times
- When i=3: inner runs 3² = 9 times
- When i=k: inner runs k² times

**Step 3:** Calculate total operations
```
Total = 1² + 2² + 3² + ... + n²
```

Using the formula for sum of squares:
```
Σ(k²) from k=1 to n = n(n+1)(2n+1)/6
                     ≈ 2n³/6
                     = n³/3
```

**Step 4:** Determine Big O
Dropping constants: O(n³)

**Answer: O(n³)**

---

## Problem 3: Sparse Matrix Space Calculation

**Question:** A 500×500 matrix has only 200 non-zero elements. Calculate:
a) Space required for normal array representation
b) Space required for triplet representation
c) Percentage space saved

Assume each element is 4 bytes.

**Solution:**

**Part a) Normal array space:**
```
Space = Total elements × Size per element
      = 500 × 500 × 4
      = 250,000 × 4
      = 1,000,000 bytes
      = 1 MB
```

**Part b) Triplet representation space:**
```
Each triplet stores: (row, col, value) = 3 elements
Non-zero triplets: 200
Header triplet: 1 (stores dimensions and count)

Total elements = (200 + 1) × 3 = 603
Space = 603 × 4 = 2,412 bytes ≈ 2.4 KB
```

**Part c) Space saved:**
```
Space saved = 1,000,000 - 2,412 = 997,588 bytes
Percentage = (997,588 / 1,000,000) × 100%
          = 99.76%
```

**Answers:**
- a) 1 MB
- b) 2.4 KB
- c) 99.76% space saved

---

## Problem 4: Postfix Expression Evaluation

**Question:** Evaluate the postfix expression: 6 2 3 + - 3 8 2 / + * 2 $ 3 +

**Solution:**

**Step-by-step evaluation:**

| Step | Token | Stack (bottom → top) | Operation |
|:-----|:------|:---------------------|:----------|
| 1 | 6 | 6 | Push 6 |
| 2 | 2 | 6, 2 | Push 2 |
| 3 | 3 | 6, 2, 3 | Push 3 |
| 4 | + | 6, 5 | Pop 3,2; Push 2+3=5 |
| 5 | - | 1 | Pop 5,6; Push 6-5=1 |
| 6 | 3 | 1, 3 | Push 3 |
| 7 | 8 | 1, 3, 8 | Push 8 |
| 8 | 2 | 1, 3, 8, 2 | Push 2 |
| 9 | / | 1, 3, 4 | Pop 2,8; Push 8/2=4 |
| 10 | + | 1, 7 | Pop 4,3; Push 3+4=7 |
| 11 | * | 7 | Pop 7,1; Push 1*7=7 |
| 12 | 2 | 7, 2 | Push 2 |
| 13 | $ | 49 | Pop 2,7; Push 7²=49 |
| 14 | 3 | 49, 3 | Push 3 |
| 15 | + | 52 | Pop 3,49; Push 49+3=52 |

**Answer: 52**

---

## Problem 5: Binary Search Tree Operations

**Question:** Starting with an empty BST, insert the following keys in order: 50, 30, 70, 20, 40, 60, 80. Then:
a) Draw the resulting tree
b) Calculate the height
c) Find the number of leaf nodes
d) Write the inorder traversal

**Solution:**

**Part a) Tree structure:**
```
          50
         /  \
       30    70
      / \   /  \
    20  40 60  80
```

**Part b) Height:**
- Longest path from root to leaf: 50→30→20 (or 50→30→40, or 50→70→60, or 50→70→80)
- Number of edges in longest path = 2
- **Height = 2** (or 3 levels if counting nodes)

**Part c) Leaf nodes:**
- Nodes with no children: 20, 40, 60, 80
- **Count = 4 leaf nodes**

**Part d) Inorder traversal (Left-Root-Right):**
- 20 → 30 → 40 → 50 → 60 → 70 → 80
- **Inorder: 20, 30, 40, 50, 60, 70, 80** (sorted order)

---

## Problem 6: Circular Queue Operations

**Question:** A circular queue has capacity 6. Perform the following operations and show the queue state:
1. Enqueue: 10, 20, 30, 40, 50
2. Dequeue: 2 elements
3. Enqueue: 60, 70, 80
4. What happens on the next Enqueue?

**Solution:**

**Initial:** Front = -1, Rear = -1, SIZE = 6

**Step 1: Enqueue 10, 20, 30, 40, 50**
```
Index:  0   1   2   3   4   5
Queue: [10][20][30][40][50][ ]
        ↑               ↑
      Front           Rear
```
Front = 0, Rear = 4

**Step 2: Dequeue 2 elements**
```
Index:  0   1   2   3   4   5
Queue: [ ][ ][30][40][50][ ]
                ↑       ↑
              Front   Rear
```
Front = 2, Rear = 4
Dequeued: 10, 20

**Step 3: Enqueue 60, 70, 80**
```
Enqueue 60: Rear = (4+1)%6 = 5
Enqueue 70: Rear = (5+1)%6 = 0
Enqueue 80: Rear = (0+1)%6 = 1

Index:  0   1   2   3   4   5
Queue: [70][80][30][40][50][60]
                ↑           ↑
              Front       Rear
```
Front = 2, Rear = 1

**Step 4: Next Enqueue?**
- Check if full: (Rear+1) % SIZE == Front?
- (1+1) % 6 = 2 == Front (2)
- **Queue is FULL - Overflow!**

**Answer:** Next enqueue will cause overflow as queue is full.

---

## Problem 7: Graph Traversal Comparison

**Question:** Given the following graph:
```
    A --- B
    |  \  |
    |   \ |
    C --- D
```

Perform BFS and DFS starting from vertex A. Show the order of vertex visitation.

**Solution:**

**BFS (Breadth-First Search):**
Uses Queue

```
Step 1: Start at A, mark visited, enqueue neighbors
        Queue: [B, C, D]
        Visited: A

Step 2: Dequeue B, enqueue unvisited neighbors (none new)
        Queue: [C, D]
        Visited: A, B

Step 3: Dequeue C, enqueue unvisited neighbors (none new)
        Queue: [D]
        Visited: A, B, C

Step 4: Dequeue D
        Queue: []
        Visited: A, B, C, D
```

**BFS Order: A → B → C → D**

**DFS (Depth-First Search):**
Uses Stack (or recursion)

```
Assuming alphabetical neighbor order:

Step 1: Visit A, go to first neighbor B
        Stack: [A, B]
        Visited: A, B

Step 2: From B, go to first unvisited neighbor D
        Stack: [A, B, D]
        Visited: A, B, D

Step 3: From D, go to first unvisited neighbor C
        Stack: [A, B, D, C]
        Visited: A, B, D, C

Step 4: C has no unvisited neighbors, backtrack
        Done
```

**DFS Order: A → B → D → C**

**Note:** DFS order can vary based on neighbor ordering.

---

## Problem 8: Hash Table Collision Resolution

**Question:** A hash table of size 10 uses h(k) = k % 10. Insert keys 15, 25, 35, 45 using:
a) Separate chaining
b) Linear probing
c) Quadratic probing

**Solution:**

**Part a) Separate Chaining:**
```
Index | Chain
------|------------
0     | []
1     | []
2     | []
3     | []
4     | []
5     | [15] → [25] → [35] → [45]
6     | []
7     | []
8     | []
9     | []
```
All keys hash to index 5, form a linked list.

**Part b) Linear Probing:**
```
15: 15 % 10 = 5 → Insert at index 5
25: 25 % 10 = 5 → Collision → Try 6 → Insert at 6
35: 35 % 10 = 5 → Collision → Try 6 (occupied) → Try 7 → Insert at 7
45: 45 % 10 = 5 → Collision → Try 6, 7 (occupied) → Try 8 → Insert at 8

Index:  0  1  2  3  4  5   6   7   8   9
Table: [ ][ ][ ][ ][ ][15][25][35][45][ ]
```

**Part c) Quadratic Probing:**
```
15: h(15) = 5 → Insert at 5
25: h(25) = 5 → Collision → Try (5+1²)%10 = 6 → Insert at 6
35: h(35) = 5 → Collision → Try (5+1²)%10 = 6 (occupied)
                         → Try (5+2²)%10 = 9 → Insert at 9
45: h(45) = 5 → Collision → Try (5+1²)%10 = 6 (occupied)
                         → Try (5+2²)%10 = 9 (occupied)
                         → Try (5+3²)%10 = 4 → Insert at 4

Index:  0  1  2  3  4   5   6   7  8  9
Table: [ ][ ][ ][ ][45][15][25][ ][ ][35]
```

---

## Problem 9: Heap Operations

**Question:** Start with an empty min-heap. Insert: 5, 3, 8, 1, 9, 4 in that order. Show the heap after each insertion and the final array representation.

**Solution:**

**Insert 5:**
```
    5
Array: [5]
```

**Insert 3:**
```
    3
   /
  5
Array: [3, 5]
```
3 < 5, swap to maintain min-heap property

**Insert 8:**
```
    3
   / \
  5   8
Array: [3, 5, 8]
```

**Insert 1:**
```
    1           (after bubbling up)
   / \
  3   8
 /
5
Array: [1, 3, 8, 5]
```

**Insert 9:**
```
    1
   / \
  3   8
 / \
5   9
Array: [1, 3, 8, 5, 9]
```

**Insert 4:**
```
    1
   / \
  3   4        (4 and 8 swapped after insertion)
 / \ /
5  9 8
Array: [1, 3, 4, 5, 9, 8]
```

**Final Min-Heap:**
- **Array representation: [1, 3, 4, 5, 9, 8]**
- Root (minimum): 1
- Height: 2 (3 levels)

---

## Problem 10: Master Theorem Application

**Question:** Solve the following recurrences using Master Theorem:
a) T(n) = 4T(n/2) + n
b) T(n) = 2T(n/2) + n²
c) T(n) = T(n/2) + 1

**Solution:**

**Master Theorem form:** T(n) = aT(n/b) + f(n)

Compare f(n) with n^(log_b(a))

**Part a) T(n) = 4T(n/2) + n**
- a = 4, b = 2, f(n) = n
- n^(log₂4) = n² 
- f(n) = n = O(n^(2-ε)) where ε > 0
- **Case 1:** f(n) is polynomially smaller
- **T(n) = Θ(n²)**

**Part b) T(n) = 2T(n/2) + n²**
- a = 2, b = 2, f(n) = n²
- n^(log₂2) = n¹ = n
- f(n) = n² = Ω(n^(1+ε)) where ε = 1
- Check regularity: af(n/b) ≤ cf(n) → 2(n/2)² ≤ cn² → n²/2 ≤ cn² ✓ for c ≥ 1/2
- **Case 3:** f(n) is polynomially larger
- **T(n) = Θ(n²)**

**Part c) T(n) = T(n/2) + 1**
- a = 1, b = 2, f(n) = 1
- n^(log₂1) = n⁰ = 1
- f(n) = 1 = Θ(n⁰)
- **Case 2:** f(n) = Θ(n^(log_b(a)))
- **T(n) = Θ(log n)**

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter-Wise Numericals](Chapter_Wise_Numericals.md) | [🏠 Table of Contents](../README.md) | [Next: Tricks & Tips ➡️](Tricks_Tips_and_Common_Mistakes.md)

</div>
