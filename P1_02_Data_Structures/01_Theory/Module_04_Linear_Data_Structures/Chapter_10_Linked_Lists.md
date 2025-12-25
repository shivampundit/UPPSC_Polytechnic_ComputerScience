# Chapter 10: Linked Lists

## 1. Chapter Objective
To understand linked lists as a fundamental linear data structure, their types, operations, and implementations for dynamic memory management.

## 2. Syllabus Coverage
* **Topic:** Linked Lists
* **Module:** 04 (Linear Data Structures)

## 3. Conceptual Introduction
A linked list is a linear data structure where elements are not stored in contiguous memory locations. Instead, each element (called a node) contains a data field and a reference (pointer) to the next node.

* **The Big Picture:** Unlike arrays which require contiguous memory, linked lists use scattered memory locations connected via pointers. This provides flexibility in size but trades off direct access.
* **Real-World Analogy:** Think of a treasure hunt where each clue leads to the next location—you can't skip ahead; you must follow the chain.

## 4. Core Theory Explanation

### A. What is a Linked List?

**Definition:** A linked list is a collection of nodes where each node contains:
1. **Data:** The actual value stored
2. **Pointer/Reference:** Address of the next node

**Node Structure:**
```cpp
struct Node {
    int data;        // Data field
    Node* next;      // Pointer to next node
};
```

### B. Types of Linked Lists

**1. Singly Linked List:**
- Each node points to the next node
- Last node points to NULL
- Traversal only in forward direction

```
[Data|Next] → [Data|Next] → [Data|Next] → NULL
    HEAD
```

**2. Doubly Linked List:**
- Each node has two pointers: next and previous
- Allows bidirectional traversal
- More memory overhead

```
NULL ← [Prev|Data|Next] ⇄ [Prev|Data|Next] ⇄ [Prev|Data|Next] → NULL
           HEAD
```

**3. Circular Linked List:**
- Last node points back to the first node (or head)
- No NULL at the end
- Can be singly or doubly circular

```
[Data|Next] → [Data|Next] → [Data|Next] ⤴
    ↑_____________________________|
    HEAD
```

### C. Basic Operations on Linked Lists

**1. Insertion:**

**At Beginning (Head):**
```cpp
void insertAtHead(Node** head, int value) {
    Node* newNode = new Node();
    newNode->data = value;
    newNode->next = *head;
    *head = newNode;
}
// Time: O(1), Space: O(1)
```

**At End (Tail):**
```cpp
void insertAtEnd(Node** head, int value) {
    Node* newNode = new Node();
    newNode->data = value;
    newNode->next = NULL;
    
    if (*head == NULL) {
        *head = newNode;
        return;
    }
    
    Node* temp = *head;
    while (temp->next != NULL) {
        temp = temp->next;
    }
    temp->next = newNode;
}
// Time: O(n), Space: O(1)
```

**At Specific Position:**
```cpp
void insertAtPosition(Node** head, int value, int position) {
    Node* newNode = new Node();
    newNode->data = value;
    
    if (position == 0) {
        newNode->next = *head;
        *head = newNode;
        return;
    }
    
    Node* temp = *head;
    for (int i = 0; i < position - 1 && temp != NULL; i++) {
        temp = temp->next;
    }
    
    if (temp == NULL) return; // Invalid position
    
    newNode->next = temp->next;
    temp->next = newNode;
}
// Time: O(n), Space: O(1)
```

**2. Deletion:**

```cpp
void deleteNode(Node** head, int key) {
    Node* temp = *head;
    Node* prev = NULL;
    
    // If head node holds the key
    if (temp != NULL && temp->data == key) {
        *head = temp->next;
        delete temp;
        return;
    }
    
    // Search for the key
    while (temp != NULL && temp->data != key) {
        prev = temp;
        temp = temp->next;
    }
    
    // Key not found
    if (temp == NULL) return;
    
    // Unlink the node
    prev->next = temp->next;
    delete temp;
}
// Time: O(n), Space: O(1)
```

**3. Search:**

```cpp
bool search(Node* head, int key) {
    Node* current = head;
    while (current != NULL) {
        if (current->data == key)
            return true;
        current = current->next;
    }
    return false;
}
// Time: O(n), Space: O(1)
```

**4. Traversal:**

```cpp
void display(Node* head) {
    Node* temp = head;
    while (temp != NULL) {
        cout << temp->data << " → ";
        temp = temp->next;
    }
    cout << "NULL" << endl;
}
// Time: O(n), Space: O(1)
```

### D. Advanced Operations

**1. Reverse a Linked List:**

```cpp
Node* reverse(Node* head) {
    Node* prev = NULL;
    Node* current = head;
    Node* next = NULL;
    
    while (current != NULL) {
        next = current->next;  // Store next
        current->next = prev;  // Reverse link
        prev = current;        // Move prev forward
        current = next;        // Move current forward
    }
    return prev; // New head
}
// Time: O(n), Space: O(1)
```

**2. Detect Cycle (Floyd's Algorithm):**

```cpp
bool hasCycle(Node* head) {
    Node* slow = head;
    Node* fast = head;
    
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
        
        if (slow == fast)
            return true; // Cycle detected
    }
    return false;
}
// Time: O(n), Space: O(1)
```

**3. Find Middle Element:**

```cpp
Node* findMiddle(Node* head) {
    Node* slow = head;
    Node* fast = head;
    
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow; // Middle node
}
// Time: O(n), Space: O(1)
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Node** | A basic unit of linked list containing data and pointer(s) to next/previous nodes. |
| **Head** | Pointer to the first node in the linked list. |
| **Tail** | Pointer to the last node in the linked list. |
| **NULL Pointer** | Special pointer value indicating end of list or empty list. |
| **Traversal** | Process of visiting each node in the list sequentially. |
| **Dynamic Memory** | Memory allocated at runtime (heap) rather than compile time (stack). |
| **Dangling Pointer** | Pointer that references deallocated memory, causing undefined behavior. |

## 6. Visual Learning 🎨

### 📊 Diagram 1: Singly Linked List Structure

```
     HEAD
      ↓
   ┌─────┬────┐    ┌─────┬────┐    ┌─────┬────┐
   │  10 │  ●─┼───→│  20 │  ●─┼───→│  30 │ NULL│
   └─────┴────┘    └─────┴────┘    └─────┴────┘
    Node 1          Node 2          Node 3
    
Address: 1000        1024            1048
```

### 📊 Diagram 2: Doubly Linked List

```
     HEAD
      ↓
NULL←─┬────┬─────┬────┐  ┌────┬─────┬────┐  ┌────┬─────┬────┐
      │ ●  │  10 │  ●─┼─→│ ●  │  20 │  ●─┼─→│ ●  │  30 │ NULL│
      └────┴─────┴────┘  └────┴─────┴────┘  └────┴─────┴────┘
                            ↑         ↓
                         prev       next
```

### 📊 Diagram 3: Circular Linked List

```
     HEAD
      ↓
   ┌─────┬────┐    ┌─────┬────┐    ┌─────┬────┐
   │  10 │  ●─┼───→│  20 │  ●─┼───→│  30 │  ●─┼─┐
   └─────┴────┘    └─────┴────┘    └─────┴────┘ │
      ↑                                           │
      └───────────────────────────────────────────┘
```

### 📊 Table 1: Array vs. Linked List Comparison

| Feature | Array | Linked List |
| :--- | :--- | :--- |
| **Memory Allocation** | Contiguous | Non-contiguous |
| **Size** | Fixed (static) | Dynamic |
| **Access Time** | O(1) - Direct | O(n) - Sequential |
| **Insertion at Beginning** | O(n) | O(1) |
| **Deletion** | O(n) | O(1) if node known |
| **Memory Usage** | Less overhead | Extra for pointers |
| **Cache Performance** | Better (locality) | Worse (scattered) |

## 7. Code Examples

### Complete Singly Linked List Implementation (C++)

```cpp
#include <iostream>
using namespace std;

class Node {
public:
    int data;
    Node* next;
    
    Node(int val) {
        data = val;
        next = NULL;
    }
};

class LinkedList {
private:
    Node* head;
    
public:
    LinkedList() {
        head = NULL;
    }
    
    // Insert at beginning
    void insertAtHead(int val) {
        Node* newNode = new Node(val);
        newNode->next = head;
        head = newNode;
    }
    
    // Insert at end
    void insertAtEnd(int val) {
        Node* newNode = new Node(val);
        
        if (head == NULL) {
            head = newNode;
            return;
        }
        
        Node* temp = head;
        while (temp->next != NULL) {
            temp = temp->next;
        }
        temp->next = newNode;
    }
    
    // Delete node with given value
    void deleteNode(int key) {
        if (head == NULL) return;
        
        if (head->data == key) {
            Node* temp = head;
            head = head->next;
            delete temp;
            return;
        }
        
        Node* temp = head;
        while (temp->next != NULL && temp->next->data != key) {
            temp = temp->next;
        }
        
        if (temp->next == NULL) return;
        
        Node* nodeToDelete = temp->next;
        temp->next = temp->next->next;
        delete nodeToDelete;
    }
    
    // Display list
    void display() {
        Node* temp = head;
        while (temp != NULL) {
            cout << temp->data << " → ";
            temp = temp->next;
        }
        cout << "NULL" << endl;
    }
    
    // Reverse the list
    void reverse() {
        Node* prev = NULL;
        Node* current = head;
        Node* next = NULL;
        
        while (current != NULL) {
            next = current->next;
            current->next = prev;
            prev = current;
            current = next;
        }
        head = prev;
    }
};

int main() {
    LinkedList list;
    
    list.insertAtEnd(10);
    list.insertAtEnd(20);
    list.insertAtEnd(30);
    list.insertAtHead(5);
    
    cout << "Original List: ";
    list.display();  // Output: 5 → 10 → 20 → 30 → NULL
    
    list.deleteNode(20);
    cout << "After deleting 20: ";
    list.display();  // Output: 5 → 10 → 30 → NULL
    
    list.reverse();
    cout << "Reversed List: ";
    list.display();  // Output: 30 → 10 → 5 → NULL
    
    return 0;
}
```

## 8. Applications

### Real-World Applications of Linked Lists:

1. **Dynamic Memory Allocation:**
   - Operating systems use linked lists to manage free memory blocks
   - Heap memory management

2. **Implementation of Other Data Structures:**
   - Stacks (push/pop operations)
   - Queues (enqueue/dequeue operations)
   - Graphs (adjacency lists)
   - Hash tables (collision resolution via chaining)

3. **Undo Functionality:**
   - Text editors maintain a linked list of actions
   - Each node stores a previous state

4. **Music/Video Playlist:**
   - Previous/Next song navigation
   - Circular linked list for repeat mode

5. **Browser History:**
   - Back and forward navigation
   - Doubly linked list implementation

6. **Image Viewer:**
   - Previous/Next image navigation
   - Circular linked list for slideshow

## 9. Lecturer Notes 💡

### Teaching Tips:

**1. Start with Physical Demonstration:**
- Use students standing in line, each holding a card with the "next person's name"
- Show how inserting someone in the middle doesn't require moving everyone

**2. Common Misconceptions:**
- Students often confuse pointer values with data values
- Emphasize that `next` stores an **address**, not data
- Draw memory diagrams showing actual addresses

**3. Practice Exercises:**
- Start with paper-based pointer manipulation before coding
- Have students trace through insertion/deletion step-by-step
- Use visualization tools (e.g., VisuAlgo)

**4. Key Analogies:**
- **Train cars:** Each car is connected to the next
- **Treasure hunt:** Follow clues to reach the next location
- **Chain:** Links connected in sequence

## 10. Exam-Oriented Highlights ⭐

### Most Important Topics for Exams:

1. **Node Structure and Basic Operations** ⭐⭐⭐
   - Define a node structure
   - Write insertion/deletion functions
   - Time complexity analysis

2. **Types of Linked Lists** ⭐⭐⭐
   - Singly vs. Doubly vs. Circular
   - When to use each type

3. **Reversing a Linked List** ⭐⭐⭐
   - Both iterative and recursive approaches
   - Very common interview question

4. **Cycle Detection (Floyd's Algorithm)** ⭐⭐
   - Understand tortoise-hare approach
   - Why it works mathematically

5. **Array vs. Linked List Comparison** ⭐⭐
   - Advantages and disadvantages
   - Time complexity comparisons

### Expected Question Patterns:

**Theoretical:**
- Define linked list and its types
- Advantages over arrays
- Applications in real-world systems

**Numerical:**
- Calculate memory required for n nodes
- Trace insertion/deletion operations
- Find complexity of operations

**Coding:**
- Implement basic operations
- Reverse a linked list
- Detect and remove cycles

## 11. Common Problems and Solutions

**Problem 1:** Write a function to find the length of a linked list.

```cpp
int getLength(Node* head) {
    int count = 0;
    Node* temp = head;
    while (temp != NULL) {
        count++;
        temp = temp->next;
    }
    return count;
}
// Time: O(n), Space: O(1)
```

**Problem 2:** Find the nth node from the end.

```cpp
Node* nthFromEnd(Node* head, int n) {
    Node* first = head;
    Node* second = head;
    
    // Move first n steps ahead
    for (int i = 0; i < n; i++) {
        if (first == NULL) return NULL;
        first = first->next;
    }
    
    // Move both until first reaches end
    while (first != NULL) {
        first = first->next;
        second = second->next;
    }
    
    return second;
}
// Time: O(n), Space: O(1)
```

**Problem 3:** Remove duplicates from a sorted linked list.

```cpp
void removeDuplicates(Node* head) {
    Node* current = head;
    
    while (current != NULL && current->next != NULL) {
        if (current->data == current->next->data) {
            Node* temp = current->next;
            current->next = current->next->next;
            delete temp;
        } else {
            current = current->next;
        }
    }
}
// Time: O(n), Space: O(1)
```

## 12. Key Takeaways

1. ✅ Linked lists provide dynamic size and efficient insertion/deletion
2. ✅ Three main types: singly, doubly, and circular linked lists
3. ✅ Operations have O(n) time for search but O(1) for insertion at head
4. ✅ Pointers/references are fundamental to linked list implementation
5. ✅ Trade-off: Flexibility vs. direct access (compared to arrays)
6. ✅ Floyd's cycle detection uses two pointers at different speeds
7. ✅ Essential for implementing stacks, queues, and graphs

## 13. Summary

Linked lists are fundamental linear data structures that store elements in nodes connected via pointers. Unlike arrays, they don't require contiguous memory, allowing dynamic size changes. The three main types—singly, doubly, and circular—serve different purposes based on traversal needs. While linked lists excel at insertion and deletion (O(1) at head), they sacrifice direct access (O(n) for search). Understanding pointer manipulation and memory management is crucial for working with linked lists effectively. They form the foundation for many other data structures and are widely used in operating systems, databases, and application development.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 09: Sparse Matrices](../../Module_03_Abstract_Data_Types_and_Arrays/Chapter_09_Sparse_Matrices.md) | [🏠 Table of Contents](../../../README.md) | [Next: Chapter 11: Stacks ➡️](Chapter_11_Stacks.md)

</div>
