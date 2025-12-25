# Chapter 12: Queues

## 1. Chapter Objective
To understand the queue data structure, its FIFO principle, types of queues, implementation methods, and applications in scheduling and resource management.

## 2. Syllabus Coverage
* **Topic:** Queues
* **Module:** 04 (Linear Data Structures)

## 3. Conceptual Introduction
A queue is a linear data structure that follows the First-In-First-Out (FIFO) principle—the first element added is the first one to be removed, like people standing in line.

* **The Big Picture:** Queues model real-world waiting scenarios and are fundamental to scheduling, buffering, and breadth-first algorithms.
* **Real-World Analogy:** A line at a ticket counter—the first person to arrive is the first to be served; new people join at the back.

## 4. Core Theory Explanation

### A. What is a Queue?

**Definition:** A queue is a linear data structure that follows the FIFO (First-In-First-Out) principle, where insertion occurs at one end (rear) and deletion occurs at the other end (front).

**Key Characteristics:**
- Elements are added at the rear/back
- Elements are removed from the front
- No random access to middle elements
- Maintains order of arrival

### B. Queue Operations

**1. Enqueue:** Add an element to the rear of the queue
**2. Dequeue:** Remove an element from the front of the queue
**3. Front/Peek:** View the front element without removing it
**4. Rear:** View the rear element
**5. isEmpty:** Check if the queue is empty
**6. isFull:** Check if the queue is full (for array-based)

### C. Types of Queues

**1. Simple Queue (Linear Queue):**
- Standard FIFO queue
- Elements added at rear, removed from front
- Simple but can waste space

```
Front                    Rear
  ↓                       ↓
[10] [20] [30] [40] [50]
```

**2. Circular Queue:**
- Rear wraps around to the front when it reaches the end
- Efficient space utilization
- No space wastage

```
     Front
       ↓
     [10] [20]
[50]         [30]
     [40]
       ↑
      Rear
```

**3. Priority Queue:**
- Each element has a priority
- Higher priority elements dequeued first
- Not strictly FIFO

**4. Deque (Double-Ended Queue):**
- Insertion and deletion at both ends
- More flexible than simple queue

### D. Queue Implementation Methods

**Method 1: Array-Based Simple Queue**

```cpp
#define MAX 100

class Queue {
private:
    int front, rear;
    int arr[MAX];
    
public:
    Queue() {
        front = -1;
        rear = -1;
    }
    
    bool isEmpty() {
        return (front == -1 || front > rear);
    }
    
    bool isFull() {
        return (rear == MAX - 1);
    }
    
    bool enqueue(int x) {
        if (isFull()) {
            cout << "Queue Overflow" << endl;
            return false;
        }
        
        if (front == -1) {
            front = 0;
        }
        
        arr[++rear] = x;
        return true;
    }
    
    int dequeue() {
        if (isEmpty()) {
            cout << "Queue Underflow" << endl;
            return -1;
        }
        
        int x = arr[front++];
        
        // Reset queue when empty
        if (front > rear) {
            front = rear = -1;
        }
        
        return x;
    }
    
    int peek() {
        if (isEmpty()) {
            return -1;
        }
        return arr[front];
    }
};
```

**Time Complexity:**
- Enqueue: O(1)
- Dequeue: O(1)
- Front/Rear: O(1)

**Space Complexity:** O(n)

**Method 2: Circular Queue Implementation**

```cpp
#define MAX 5

class CircularQueue {
private:
    int front, rear;
    int arr[MAX];
    int count;
    
public:
    CircularQueue() {
        front = 0;
        rear = -1;
        count = 0;
    }
    
    bool isEmpty() {
        return (count == 0);
    }
    
    bool isFull() {
        return (count == MAX);
    }
    
    bool enqueue(int x) {
        if (isFull()) {
            cout << "Queue is Full" << endl;
            return false;
        }
        
        rear = (rear + 1) % MAX;
        arr[rear] = x;
        count++;
        return true;
    }
    
    int dequeue() {
        if (isEmpty()) {
            cout << "Queue is Empty" << endl;
            return -1;
        }
        
        int x = arr[front];
        front = (front + 1) % MAX;
        count--;
        return x;
    }
    
    int peek() {
        if (isEmpty()) {
            return -1;
        }
        return arr[front];
    }
    
    void display() {
        if (isEmpty()) {
            cout << "Queue is Empty" << endl;
            return;
        }
        
        int i = front;
        for (int j = 0; j < count; j++) {
            cout << arr[i] << " ";
            i = (i + 1) % MAX;
        }
        cout << endl;
    }
};
```

**Method 3: Linked List-Based Queue**

```cpp
class Node {
public:
    int data;
    Node* next;
    
    Node(int val) {
        data = val;
        next = NULL;
    }
};

class Queue {
private:
    Node *front, *rear;
    
public:
    Queue() {
        front = rear = NULL;
    }
    
    bool isEmpty() {
        return (front == NULL);
    }
    
    void enqueue(int x) {
        Node* newNode = new Node(x);
        
        if (rear == NULL) {
            front = rear = newNode;
            return;
        }
        
        rear->next = newNode;
        rear = newNode;
    }
    
    int dequeue() {
        if (isEmpty()) {
            cout << "Queue Underflow" << endl;
            return -1;
        }
        
        Node* temp = front;
        int x = front->data;
        front = front->next;
        
        if (front == NULL) {
            rear = NULL;
        }
        
        delete temp;
        return x;
    }
    
    int peek() {
        if (isEmpty()) {
            return -1;
        }
        return front->data;
    }
};
```

**Time Complexity:**
- Enqueue: O(1)
- Dequeue: O(1)

**Space Complexity:** O(n)

### E. Deque (Double-Ended Queue) Implementation

```cpp
#define MAX 100

class Deque {
private:
    int arr[MAX];
    int front, rear, size;
    
public:
    Deque() {
        front = -1;
        rear = 0;
        size = 0;
    }
    
    bool isEmpty() {
        return (size == 0);
    }
    
    bool isFull() {
        return (size == MAX);
    }
    
    void insertFront(int x) {
        if (isFull()) return;
        
        if (front == -1) {
            front = rear = 0;
        } else if (front == 0) {
            front = MAX - 1;
        } else {
            front--;
        }
        
        arr[front] = x;
        size++;
    }
    
    void insertRear(int x) {
        if (isFull()) return;
        
        if (front == -1) {
            front = rear = 0;
        } else {
            rear = (rear + 1) % MAX;
        }
        
        arr[rear] = x;
        size++;
    }
    
    void deleteFront() {
        if (isEmpty()) return;
        
        if (front == rear) {
            front = -1;
            rear = -1;
        } else {
            front = (front + 1) % MAX;
        }
        size--;
    }
    
    void deleteRear() {
        if (isEmpty()) return;
        
        if (front == rear) {
            front = -1;
            rear = -1;
        } else if (rear == 0) {
            rear = MAX - 1;
        } else {
            rear--;
        }
        size--;
    }
    
    int getFront() {
        return isEmpty() ? -1 : arr[front];
    }
    
    int getRear() {
        return isEmpty() ? -1 : arr[rear];
    }
};
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Queue** | A linear data structure following FIFO (First-In-First-Out) principle. |
| **Front** | The end where elements are removed (dequeue operation). |
| **Rear** | The end where elements are added (enqueue operation). |
| **Enqueue** | Operation to add an element to the rear of the queue. |
| **Dequeue** | Operation to remove an element from the front of the queue. |
| **FIFO** | First-In-First-Out: the first element added is the first to be removed. |
| **Circular Queue** | Queue where rear wraps to front, utilizing space efficiently. |
| **Priority Queue** | Queue where elements are dequeued based on priority, not arrival order. |
| **Deque** | Double-ended queue allowing insertion/deletion at both ends. |

## 6. Visual Learning 🎨

### 📊 Diagram 1: Queue Operations

```
Initial Queue:
Front                Rear
  ↓                   ↓
[10] [20] [30] [40] [50]

After Enqueue(60):
Front                     Rear
  ↓                        ↓
[10] [20] [30] [40] [50] [60]

After Dequeue():
     Front                 Rear
       ↓                    ↓
     [20] [30] [40] [50] [60]
(10 removed)
```

### 📊 Diagram 2: Circular Queue

```
Array: [0][1][2][3][4]

State 1: Enqueue(10, 20, 30)
Front=0, Rear=2
[10][20][30][ ][ ]

State 2: Dequeue() twice, Enqueue(40, 50, 60)
Front=2, Rear=0
[60][ ][30][40][50]
      ↑    ↑
     Rear Front
```

### 📊 Diagram 3: Types of Queues

```
Simple Queue:
Front → [10][20][30][40] ← Rear

Circular Queue:
      [10][20]
[40]        [30]
  ↑  [_]    ↓
Front      Rear

Priority Queue:
[P3:Task1]
[P1:Task2] ← Highest priority dequeued first
[P2:Task3]

Deque:
 ↕           ↕
[10][20][30][40]
Insert/Delete at both ends
```

### 📊 Table 1: Queue Types Comparison

| Feature | Simple Queue | Circular Queue | Priority Queue | Deque |
| :--- | :--- | :--- | :--- | :--- |
| **Space Usage** | Wastes space | Efficient | Depends | Efficient |
| **Insertion** | Rear only | Rear (wraps) | By priority | Both ends |
| **Deletion** | Front only | Front (wraps) | Highest priority | Both ends |
| **Complexity** | Simple | Moderate | Complex | Moderate |
| **Best For** | Basic FIFO | Limited space | Task scheduling | Flexible ops |

### 📊 Table 2: Implementation Comparison

| Feature | Array-Based | Linked List-Based |
| :--- | :--- | :--- |
| **Size** | Fixed | Dynamic |
| **Memory** | Contiguous | Non-contiguous |
| **Enqueue Time** | O(1) | O(1) |
| **Dequeue Time** | O(1) | O(1) |
| **Space Wastage** | Possible in simple queue | None |
| **Cache Performance** | Better | Worse |

## 7. Code Examples

### Complete Circular Queue with Main

```cpp
#include <iostream>
using namespace std;

#define MAX 5

class CircularQueue {
private:
    int arr[MAX];
    int front, rear, count;
    
public:
    CircularQueue() {
        front = 0;
        rear = -1;
        count = 0;
    }
    
    bool isEmpty() {
        return (count == 0);
    }
    
    bool isFull() {
        return (count == MAX);
    }
    
    void enqueue(int x) {
        if (isFull()) {
            cout << "Queue Full!" << endl;
            return;
        }
        rear = (rear + 1) % MAX;
        arr[rear] = x;
        count++;
        cout << "Enqueued: " << x << endl;
    }
    
    int dequeue() {
        if (isEmpty()) {
            cout << "Queue Empty!" << endl;
            return -1;
        }
        int x = arr[front];
        front = (front + 1) % MAX;
        count--;
        return x;
    }
    
    void display() {
        if (isEmpty()) {
            cout << "Queue is Empty" << endl;
            return;
        }
        
        cout << "Queue: ";
        int i = front;
        for (int j = 0; j < count; j++) {
            cout << arr[i] << " ";
            i = (i + 1) % MAX;
        }
        cout << endl;
    }
};

int main() {
    CircularQueue q;
    
    q.enqueue(10);
    q.enqueue(20);
    q.enqueue(30);
    q.display();  // 10 20 30
    
    cout << "Dequeued: " << q.dequeue() << endl;  // 10
    cout << "Dequeued: " << q.dequeue() << endl;  // 20
    
    q.enqueue(40);
    q.enqueue(50);
    q.enqueue(60);  // Wraps around
    q.display();  // 30 40 50 60
    
    return 0;
}
```

### Priority Queue Using STL

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    // Max heap (default): largest element has highest priority
    priority_queue<int> pq;
    
    pq.push(30);
    pq.push(10);
    pq.push(50);
    pq.push(20);
    
    cout << "Priority Queue (Max Heap):" << endl;
    while (!pq.empty()) {
        cout << pq.top() << " ";  // 50 30 20 10
        pq.pop();
    }
    cout << endl;
    
    // Min heap: smallest element has highest priority
    priority_queue<int, vector<int>, greater<int>> minPq;
    
    minPq.push(30);
    minPq.push(10);
    minPq.push(50);
    minPq.push(20);
    
    cout << "Priority Queue (Min Heap):" << endl;
    while (!minPq.empty()) {
        cout << minPq.top() << " ";  // 10 20 30 50
        minPq.pop();
    }
    cout << endl;
    
    return 0;
}
```

## 8. Applications

### Real-World Applications of Queues:

1. **CPU Scheduling:**
   - Operating systems manage process queues
   - Round-robin scheduling
   - Job scheduling in multi-programming

2. **Print Spooling:**
   - Documents sent to printer join a queue
   - Printed in FIFO order
   - Print job management

3. **Network Packet Management:**
   - Routers use queues for packet forwarding
   - QoS (Quality of Service) management
   - Buffer management

4. **Breadth-First Search (BFS):**
   - Graph and tree traversal algorithm
   - Level-order traversal
   - Shortest path in unweighted graphs

5. **Customer Service:**
   - Call centers queue incoming calls
   - Ticket booking systems
   - Bank queues

6. **Asynchronous Data Transfer:**
   - I/O buffers
   - Keyboard buffer
   - Message queues in systems

7. **Simulation:**
   - Traffic flow simulation
   - Customer service simulation
   - Event-driven simulations

### BFS Implementation Using Queue

```cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

class Graph {
    int V;
    vector<int>* adj;
    
public:
    Graph(int V) {
        this->V = V;
        adj = new vector<int>[V];
    }
    
    void addEdge(int v, int w) {
        adj[v].push_back(w);
    }
    
    void BFS(int start) {
        vector<bool> visited(V, false);
        queue<int> q;
        
        visited[start] = true;
        q.push(start);
        
        cout << "BFS Traversal: ";
        while (!q.empty()) {
            int vertex = q.front();
            q.pop();
            cout << vertex << " ";
            
            for (int neighbor : adj[vertex]) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    q.push(neighbor);
                }
            }
        }
        cout << endl;
    }
};

int main() {
    Graph g(5);
    g.addEdge(0, 1);
    g.addEdge(0, 2);
    g.addEdge(1, 3);
    g.addEdge(1, 4);
    
    g.BFS(0);  // Output: 0 1 2 3 4
    return 0;
}
```

## 9. Lecturer Notes 💡

### Teaching Tips:

**1. Physical Demonstration:**
- Line up students to represent a queue
- First student in is first to leave
- Emphasize FIFO visually

**2. Real-Life Examples:**
- Cafeteria line
- Ticket counter
- Bank queues
- Print spooler

**3. Common Mistakes:**
- Confusing FIFO (queue) with LIFO (stack)
- Incorrect circular queue indexing
- Forgetting to check overflow/underflow

**4. Teaching Progression:**
- Start with simple queue concept
- Introduce space wastage problem
- Show circular queue as solution
- Explore priority queue and deque

**5. Visualization:**
- Draw before/after diagrams for each operation
- Use colored markers for front/rear pointers
- Animate circular queue wrapping

## 10. Exam-Oriented Highlights ⭐

### Most Important Topics for Exams:

1. **Queue Operations and FIFO Principle** ⭐⭐⭐
   - Enqueue and Dequeue operations
   - Front and Rear pointers
   - Time complexity analysis

2. **Circular Queue** ⭐⭐⭐
   - Why circular queue is needed
   - Implementation using modulo operator
   - Space efficiency

3. **Array vs. Linked List Implementation** ⭐⭐
   - Advantages and disadvantages
   - Memory management
   - Overflow conditions

4. **Types of Queues** ⭐⭐
   - Simple, Circular, Priority, Deque
   - Use cases for each type

5. **Applications** ⭐⭐
   - BFS algorithm
   - CPU scheduling
   - Real-world examples

### Expected Question Patterns:

**Theoretical:**
- Define queue and explain FIFO
- Difference between queue and stack
- Types of queues with examples
- Applications in operating systems

**Numerical:**
- Trace enqueue/dequeue operations
- Calculate positions in circular queue
- Determine queue state after operations

**Coding:**
- Implement circular queue
- Implement queue using stacks
- BFS using queue

## 11. Common Problems and Solutions

**Problem 1:** Implement queue using two stacks.

```cpp
class QueueUsingStacks {
    stack<int> s1, s2;
    
public:
    void enqueue(int x) {
        s1.push(x);
    }
    
    int dequeue() {
        if (s2.empty()) {
            while (!s1.empty()) {
                s2.push(s1.top());
                s1.pop();
            }
        }
        
        if (s2.empty()) return -1;
        
        int x = s2.top();
        s2.pop();
        return x;
    }
};
// Enqueue: O(1), Dequeue: Amortized O(1)
```

**Problem 2:** Generate binary numbers from 1 to n using queue.

```cpp
void generateBinary(int n) {
    queue<string> q;
    q.push("1");
    
    for (int i = 0; i < n; i++) {
        string s = q.front();
        q.pop();
        cout << s << " ";
        
        q.push(s + "0");
        q.push(s + "1");
    }
}
// Output for n=5: 1 10 11 100 101
```

**Problem 3:** Reverse first K elements of queue.

```cpp
void reverseK(queue<int>& q, int k) {
    stack<int> st;
    
    // Push first k to stack
    for (int i = 0; i < k; i++) {
        st.push(q.front());
        q.pop();
    }
    
    // Enqueue from stack (reversed)
    while (!st.empty()) {
        q.push(st.top());
        st.pop();
    }
    
    // Move remaining elements to back
    for (int i = 0; i < q.size() - k; i++) {
        q.push(q.front());
        q.pop();
    }
}
```

## 12. Key Takeaways

1. ✅ Queues follow FIFO (First-In-First-Out) principle
2. ✅ Operations: enqueue (rear), dequeue (front) in O(1) time
3. ✅ Circular queue solves space wastage in simple queue
4. ✅ Priority queue orders elements by priority, not arrival
5. ✅ Deque allows insertion/deletion at both ends
6. ✅ Essential for BFS, scheduling, and buffering
7. ✅ Can be implemented using arrays or linked lists

## 13. Summary

Queues are fundamental linear data structures that operate on the FIFO principle, where elements are added at the rear and removed from the front. They can be implemented using arrays or linked lists, with circular queues providing efficient space utilization. Various types include simple queues, circular queues, priority queues, and deques, each serving specific purposes. Queues are indispensable in CPU scheduling, print spooling, network packet management, and breadth-first search algorithms. Understanding queue operations and their O(1) time complexity is crucial for designing efficient systems and solving computational problems.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 11: Stacks](Chapter_11_Stacks.md) | [🏠 Table of Contents](../../../README.md) | [Next: Chapter 13: Searching and Sorting ➡️](../../Module_05_Algorithms_and_Advanced_Structures/Chapter_13_Searching_and_Sorting.md)

</div>
