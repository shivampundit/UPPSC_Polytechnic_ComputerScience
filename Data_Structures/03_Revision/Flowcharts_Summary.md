# Flowcharts Summary - Data Structures

## 📚 Navigation

<div align="center">

[⬅️ Previous: Tables Summary](Tables_Summary.md) | [🏠 Table of Contents](../README.md) | [Next: Diagram Descriptions Summary ➡️](Diagram_Descriptions_Summary.md)

</div>

### Contents
- 1. Linear Search
- 2. Binary Search
- 3. Insertion Sort
- 4. Stack/Queue operations
- 5. Expression evaluation (stack-based)

## 1. Linear Search Flowchart

```
START
    ↓
Input: Array A[], key to search
    ↓
Initialize: i = 0
    ↓
Is i < n? ───No──→ Return "Not Found"
    ↓Yes
Is A[i] == key? ───Yes──→ Return "Found at index i"
    ↓No
i = i + 1
    ↓
(Loop back to "Is i < n?")
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

## 2. Binary Search Flowchart

```
START
    ↓
Input: Sorted Array A[], key
    ↓
Initialize: left = 0, right = n-1
    ↓
Is left ≤ right? ───No──→ Return "Not Found"
    ↓Yes
mid = (left + right) / 2
    ↓
Is A[mid] == key? ───Yes──→ Return "Found at mid"
    ↓No
Is key < A[mid]? ───Yes──→ right = mid - 1 ──┐
    ↓No                                       │
left = mid + 1                                │
    ↓                                         │
└───────────←──────────────────────────────┘
(Loop back to "Is left ≤ right?")
```

**Time Complexity:** O(log n)  
**Space Complexity:** O(1)  
**Prerequisite:** Array must be sorted

---

## 3. Insertion Sort Flowchart

```
START
    ↓
Input: Array A[n]
    ↓
For i = 1 to n-1
    ↓
    key = A[i]
    j = i - 1
    ↓
    While j ≥ 0 AND A[j] > key
        ↓
        A[j+1] = A[j]
        j = j - 1
    ↓
    A[j+1] = key
    ↓
(Next iteration)
    ↓
END
```

**Time Complexity:** Best O(n), Worst O(n²)  
**Space Complexity:** O(1)  
**Stable:** Yes

---

## 4. Stack Push Operation

```
START
    ↓
Input: Stack, element
    ↓
Is Stack Full? ───Yes──→ Display "Overflow"
    ↓No                       ↓
top = top + 1              END
    ↓
Stack[top] = element
    ↓
END
```

---

## 5. Stack Pop Operation

```
START
    ↓
Is Stack Empty? ───Yes──→ Display "Underflow"
    ↓No                       ↓
element = Stack[top]       END
    ↓
top = top - 1
    ↓
Return element
    ↓
END
```

---

## 6. Queue Enqueue (Circular)

```
START
    ↓
Input: Queue, element
    ↓
Is (rear+1) % SIZE == front? ───Yes──→ Display "Queue Full"
    ↓No                                     ↓
rear = (rear + 1) % SIZE                 END
    ↓
Queue[rear] = element
    ↓
Is front == -1? ───Yes──→ front = 0
    ↓No
END
```

---

## 7. Queue Dequeue (Circular)

```
START
    ↓
Is front == -1? ───Yes──→ Display "Queue Empty"
    ↓No                       ↓
element = Queue[front]     END
    ↓
Is front == rear? ───Yes──→ front = rear = -1 ──→ END
    ↓No
front = (front + 1) % SIZE
    ↓
Return element
    ↓
END
```

---

## 8. Linked List Insertion at Beginning

```
START
    ↓
Input: Head pointer, data
    ↓
Create newNode
    ↓
newNode->data = data
    ↓
newNode->next = Head
    ↓
Head = newNode
    ↓
END
```

**Time Complexity:** O(1)

---

## 9. Linked List Deletion by Value

```
START
    ↓
Input: Head, value to delete
    ↓
Is Head NULL? ───Yes──→ Return "List Empty"
    ↓No
Is Head->data == value? ───Yes──→ temp = Head
    ↓No                           Head = Head->next
    |                             Free temp
    |                             END
    ↓
current = Head
    ↓
While current->next != NULL
    ↓
    Is current->next->data == value? ───Yes──→ temp = current->next
        ↓No                                    current->next = temp->next
        current = current->next                Free temp
        ↓                                      Return
(Loop back)
    ↓
Return "Not Found"
    ↓
END
```

---

## 10. Binary Search Tree Insertion

```
START
    ↓
Input: Root, key
    ↓
Is Root NULL? ───Yes──→ Create newNode with key
    ↓No                 Return newNode as Root
    |
    ↓
Is key < Root->data? ───Yes──→ Root->left = Insert(Root->left, key)
    ↓No
Is key > Root->data? ───Yes──→ Root->right = Insert(Root->right, key)
    ↓No
(Key already exists)
    ↓
Return Root
    ↓
END
```

---

## 11. BFS (Breadth-First Search)

```
START
    ↓
Input: Graph G, Start vertex s
    ↓
Create Queue Q
Mark s as visited
Enqueue s
    ↓
While Q is not empty
    ↓
    v = Dequeue(Q)
    Process v
    ↓
    For each neighbor w of v
        ↓
        Is w visited? ───No──→ Mark w as visited
            ↓Yes              Enqueue w
        (Continue)
    ↓
(Loop back to "While")
    ↓
END
```

**Time:** O(V + E)  
**Space:** O(V)

---

## 12. DFS (Depth-First Search) - Recursive

```
DFS(vertex v)
    ↓
Mark v as visited
Process v
    ↓
For each neighbor w of v
    ↓
    Is w visited? ───No──→ DFS(w)
        ↓Yes
    (Continue to next neighbor)
    ↓
Return
```

**Time:** O(V + E)  
**Space:** O(V) for recursion stack

---

## 13. Quick Sort Partition Logic

```
Partition(A, low, high)
    ↓
pivot = A[high]
i = low - 1
    ↓
For j = low to high-1
    ↓
    Is A[j] < pivot? ───Yes──→ i = i + 1
        ↓No                    Swap A[i] and A[j]
    (Continue)
    ↓
Swap A[i+1] and A[high]
Return i+1
```

---

## 14. Heap Insert Operation

```
START
    ↓
Input: Heap, element
    ↓
Is Heap Full? ───Yes──→ Return "Heap Full"
    ↓No
Add element at end (size++)
index = size - 1
    ↓
While index > 0 AND parent(index) < element
    ↓
    Swap element with parent
    index = parent_index
    ↓
(Loop until heap property satisfied)
    ↓
END
```

---

## 15. Recursive Fibonacci

```
Fibonacci(n)
    ↓
Is n ≤ 1? ───Yes──→ Return n
    ↓No
Return Fibonacci(n-1) + Fibonacci(n-2)
```

**Time:** O(2ⁿ) - exponential without memoization  
**Space:** O(n) for recursion stack

---

## 16. Merge Sort Process

```
MergeSort(A, left, right)
    ↓
Is left < right? ───No──→ Return
    ↓Yes
mid = (left + right) / 2
    ↓
MergeSort(A, left, mid)      [Sort left half]
    ↓
MergeSort(A, mid+1, right)   [Sort right half]
    ↓
Merge(A, left, mid, right)   [Merge sorted halves]
    ↓
Return
```

**Time:** O(n log n) in all cases  
**Space:** O(n) auxiliary

---

## 17. Hash Table Insert with Chaining

```
START
    ↓
Input: Hash Table, key, value
    ↓
index = HashFunction(key) % TableSize
    ↓
Is Table[index] empty? ───Yes──→ Create new list at Table[index]
    ↓No
Add (key, value) to list at Table[index]
    ↓
END
```

---

## 18. AVL Tree Rotation Decision

```
After Insertion/Deletion
    ↓
Calculate balance factor of node
BF = height(left) - height(right)
    ↓
Is |BF| > 1? ───No──→ No rotation needed
    ↓Yes
Is BF > 1? ───Yes──→ Left Heavy
    ↓No              ↓
Right Heavy          Is left child left heavy? ───Yes──→ LL Case: Right Rotation
    ↓                    ↓No
Is right child        LR Case: Left-Right Rotation
right heavy? ───Yes──→ RR Case: Left Rotation
    ↓No
RL Case: Right-Left Rotation
```

---

## 19. Dijkstra's Algorithm

```
START
    ↓
Input: Graph G, source s
Initialize: dist[s] = 0, dist[all others] = ∞
Create Priority Queue PQ
Insert all vertices into PQ
    ↓
While PQ not empty
    ↓
    u = Extract vertex with min distance
    ↓
    For each neighbor v of u
        ↓
        alt = dist[u] + weight(u,v)
        ↓
        Is alt < dist[v]? ───Yes──→ dist[v] = alt
            ↓No                     Update v in PQ
        (Continue)
    ↓
(Loop back)
    ↓
Return dist[] array
    ↓
END
```

---

## 20. Expression Evaluation (Postfix)

```
START
    ↓
Input: Postfix expression
Create empty stack
    ↓
For each symbol in expression
    ↓
    Is symbol operand? ───Yes──→ Push onto stack
        ↓No
    (Symbol is operator)
    Pop two operands (op2, op1)
    Compute: result = op1 operator op2
    Push result onto stack
    ↓
(Continue to next symbol)
    ↓
Final result = Pop from stack
    ↓
END
```

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Tables Summary](Tables_Summary.md) | [🏠 Table of Contents](../README.md) | [Next: Diagram Descriptions ➡️](Diagram_Descriptions_Summary.md)

</div>

### Exam Traps
- Binary search off-by-one: use `while (l ≤ r)` and recompute mid carefully.
- Stability confusion: quicksort/heap sort are not stable; insertion/merge are.
- Hashing assumptions: uniform distribution required; handle collisions explicitly.
- Recursion base cases: missing base leads to stack overflow; verify termination.
- Queue vs stack behavior: ensure FIFO vs LIFO is preserved in implementations.
