# Diagram Descriptions Summary - Data Structures

## 1. Array Memory Layout

**Structure:**
- Elements stored in contiguous memory locations
- Each element at address: Base + (index × element_size)
- Direct access using index (O(1) time)

**Visual:**
```
Memory Addresses: 1000  1004  1008  1012  1016
Array Elements:   [10]  [20]  [30]  [40]  [50]
Index:             0     1     2     3     4
```

**Key Points:**
- Fixed size allocation
- Cache-friendly due to spatial locality
- Efficient random access

---

## 2. Singly Linked List Structure

**Components:**
- **Node:** Contains data and next pointer
- **Head:** Points to first node
- **NULL:** Marks end of list

**Visual:**
```
Head → [Data|Next] → [Data|Next] → [Data|Next] → NULL
       Node 1         Node 2         Node 3
```

**Operations:**
- Insert at beginning: O(1)
- Insert at end: O(n) without tail pointer
- Delete: O(n) to find node
- No contiguous memory required

---

## 3. Doubly Linked List Structure

**Components:**
- Node contains: data, prev pointer, next pointer
- Bidirectional traversal possible

**Visual:**
```
NULL ← [Prev|Data|Next] ↔ [Prev|Data|Next] ↔ [Prev|Data|Next] → NULL
              Node 1              Node 2              Node 3
```

**Advantages:**
- Can traverse in both directions
- Easier deletion (no need to track previous)
- More memory overhead (two pointers per node)

---

## 4. Circular Linked List

**Structure:**
- Last node points back to first node (no NULL)
- Can start traversal from any node

**Visual:**
```
    → [Data|Next] → [Data|Next] → [Data|Next] →
   ↑                                            ↓
   └────────────────────────────────────────────┘
```

**Applications:**
- Round-robin scheduling
- Circular buffers
- Multiplayer games (turn rotation)

---

## 5. Stack (Array Implementation)

**Structure:**
```
Top → |  5  | ← Index 4
      |  4  | ← Index 3
      |  3  | ← Index 2
      |  2  | ← Index 1
      |  1  | ← Index 0
      -------
      Bottom
```

**Operations:**
- **Push:** Add to top, top++
- **Pop:** Remove from top, top--
- **Peek:** View top element
- **LIFO:** Last In First Out

---

## 6. Queue (Array Implementation)

**Circular Queue Structure:**
```
       [0] [1] [2] [3] [4]
       [ ] [A] [B] [C] [ ]
            ↑         ↑
          Front      Rear
```

**Operations:**
- **Enqueue:** rear = (rear + 1) % SIZE
- **Dequeue:** front = (front + 1) % SIZE
- **FIFO:** First In First Out
- Circular to reuse space

---

## 7. Binary Tree Structure

**Complete Tree Example:**
```
        A (Root)
       / \
      B   C
     / \ / \
    D  E F  G
```

**Properties:**
- Each node has at most 2 children
- Root: Top node
- Leaf: Node with no children (D, E, F, G)
- Height: Longest path from root to leaf

---

## 8. Binary Search Tree (BST)

**Structure:**
```
        8
       / \
      3   10
     / \    \
    1   6   14
       / \  /
      4  7 13
```

**Property:**
- Left subtree < Node < Right subtree
- Inorder traversal gives sorted sequence
- Search: O(log n) average, O(n) worst

---

## 9. AVL Tree (Balanced BST)

**Balance Factor:** BF = height(left) - height(right)

**Example:**
```
      5 (BF=0)
     / \
    3   7 (BF=0)
   /   / \
  2   6   8
```

**Rotations:**
- **LL Case:** Single right rotation
- **RR Case:** Single left rotation
- **LR Case:** Left-Right rotation
- **RL Case:** Right-Left rotation

**Property:** |BF| ≤ 1 for all nodes

---

## 10. Heap Structure (Min Heap)

**Array Representation:**
```
Index:  0   1   2   3   4   5   6
Array: [1] [3] [2] [7] [5] [4] [6]

Tree View:
        1
       / \
      3   2
     / \ / \
    7  5 4  6
```

**Properties:**
- Complete binary tree
- Parent ≤ Children (min heap)
- Parent index: i, Left child: 2i+1, Right child: 2i+2

---

## 11. Hash Table with Chaining

**Structure:**
```
Table[0] → [key1, val1] → [key7, val7] → NULL
Table[1] → NULL
Table[2] → [key2, val2] → NULL
Table[3] → [key3, val3] → [key10, val10] → NULL
...
```

**Collision Resolution:**
- Each bucket contains a linked list
- Multiple keys with same hash share bucket
- Search time: O(1) average, O(n) worst

---

## 12. Graph Representations

### Adjacency Matrix

```
    0  1  2  3
0 [ 0  1  1  0 ]
1 [ 1  0  0  1 ]
2 [ 1  0  0  1 ]
3 [ 0  1  1  0 ]
```

- Matrix[i][j] = 1 if edge exists
- Space: O(V²)
- Edge check: O(1)

### Adjacency List

```
0 → [1, 2]
1 → [0, 3]
2 → [0, 3]
3 → [1, 2]
```

- Array of lists
- Space: O(V + E)
- Edge check: O(degree)

---

## 13. B-Tree Structure (Order 3)

**Node Structure:**
```
[ key1 | key2 ]
   /     |     \
 ptr0   ptr1   ptr2
```

**Example B-Tree:**
```
         [10, 20]
        /    |    \
    [5,7] [15,17] [25,30]
```

**Properties:**
- Balanced multi-way tree
- Used in databases and file systems
- Minimizes disk accesses

---

## 14. Trie (Prefix Tree)

**Structure for words: "cat", "car", "dog"**
```
        root
       /    \
      c      d
      |      |
      a      o
     / \     |
    t   r    g
   ($) ($)  ($)
```

**Properties:**
- Each path represents a word
- Common prefixes share nodes
- Fast prefix search
- Space trade-off for speed

---

## 15. Expression Tree

**For: (a + b) * (c - d)**
```
        *
       / \
      +   -
     / \ / \
    a  b c  d
```

**Traversals:**
- **Inorder:** a + b * c - d (needs parentheses)
- **Preorder:** * + a b - c d (prefix notation)
- **Postorder:** a b + c d - * (postfix notation)

---

## 16. DFS and BFS Traversal

**Graph:**
```
    A --- B
    |     |
    C --- D
```

**DFS (starting from A):** A → B → D → C  
**BFS (starting from A):** A → B → C → D

**Difference:**
- DFS: Goes deep (uses Stack/Recursion)
- BFS: Level by level (uses Queue)

---

## 17. Dijkstra's Algorithm Execution

**Graph with weights:**
```
    A --1-- B
    |       |
    4       2
    |       |
    C --1-- D
```

**Steps:**
1. Start at A: dist[A]=0, others=∞
2. Visit A: Update B=1, C=4
3. Visit B: Update D=3
4. Visit D: Update C=2
5. Visit C

**Result:** Shortest paths from A

---

## 18. Recursion Call Stack

**For Factorial(3):**
```
Call Stack Growth:
─────────────
| Factorial(3) |  Returns 3 * 2 = 6
| Factorial(2) |  Returns 2 * 1 = 2
| Factorial(1) |  Returns 1
─────────────
```

**Memory:**
- Each call creates stack frame
- Space: O(n) for depth n
- Risk: Stack overflow for large n

---

## 19. Quick Sort Partitioning

**Array: [5, 2, 9, 1, 7] (pivot = 7)**

**Steps:**
```
Initial:  [5, 2, 9, 1, 7]
After:    [5, 2, 1] [7] [9]
           ↑         ↑    ↑
        < pivot   pivot  > pivot
```

**Partition:**
- Elements < pivot on left
- Elements > pivot on right
- Recursively sort both parts

---

## 20. Sparse Matrix Representation

**Original Matrix (4×5):**
```
[0  0  3  0  4]
[0  0  5  7  0]
[0  0  0  0  0]
[0  2  6  0  0]
```

**Triplet Representation:**
```
(rows, cols, non-zeros) = (4, 5, 6)
(0, 2, 3)
(0, 4, 4)
(1, 2, 5)
(1, 3, 7)
(3, 1, 2)
(3, 2, 6)
```

**Advantage:**
- Saves space when many zeros
- Only stores non-zero elements
- Efficient for large sparse matrices

---

## 21. Binary Tree Types Comparison

### Complete Binary Tree
```
      A
     / \
    B   C
   / \
  D   E
```
All levels full except possibly last, filled left to right

### Full Binary Tree
```
      A
     / \
    B   C
       / \
      D   E
```
Every node has 0 or 2 children

### Perfect Binary Tree
```
      A
     / \
    B   C
   / \ / \
  D  E F  G
```
All levels completely filled

---

## 22. Priority Queue Using Heap

**Min Heap for Priority Queue:**
```
Insert 5: [5]
Insert 3: [3, 5]
Insert 7: [3, 5, 7]
Insert 1: [1, 3, 7, 5]

ExtractMin: Returns 1
Heap becomes: [3, 5, 7]
```

**Operations:**
- Insert: O(log n)
- ExtractMin: O(log n)
- GetMin: O(1)

---

## 23. Infix to Postfix Conversion

**Infix:** A + B * C

**Stack Operations:**
```
Symbol | Stack  | Postfix
-------|--------|--------
A      | empty  | A
+      | +      | A
B      | +      | AB
*      | +*     | AB
C      | +*     | ABC
End    | empty  | ABC*+
```

**Postfix:** A B C * +

---

## 24. Memory Allocation Strategies

**First Fit:**
```
Memory Blocks: [100K] [500K] [200K] [300K]
Request: 250K → Allocates from 500K block
Result: [100K] [250K|250K] [200K] [300K]
```

**Best Fit:**
- Finds smallest sufficient block
- Minimizes leftover (but creates small fragments)

**Worst Fit:**
- Uses largest available block
- Leaves larger leftover spaces

---

## 25. Two-Way Merge in Merge Sort

**Merge [3, 7] and [2, 5]:**

```
Step 1: Compare 3 and 2 → Output 2
Step 2: Compare 3 and 5 → Output 3
Step 3: Compare 7 and 5 → Output 5
Step 4: Remaining 7 → Output 7

Result: [2, 3, 5, 7]
```

**Process:**
- Compare front elements
- Copy smaller to output
- Advance pointer of copied element
- Repeat until both exhausted

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Flowcharts Summary](Flowcharts_Summary.md) | [🏠 Table of Contents](../README.md) | [Next: Formula Sheet ➡️](../04_Numericals/Formula_Sheet.md)

</div>
