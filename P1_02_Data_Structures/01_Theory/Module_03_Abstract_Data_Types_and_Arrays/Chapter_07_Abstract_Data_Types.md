# Chapter 07: Abstract Data Types (ADT)

## 1. Chapter Objective
To understand the concept of Abstract Data Types, their importance in software design, and how they separate interface from implementation.

## 2. Syllabus Coverage
* **Topic:** Abstract Data Types (ADT)
* **Module:** 03 (Abstract Data Types and Arrays)

## 3. Conceptual Introduction
An Abstract Data Type (ADT) is a logical description of how we view data and the operations allowed on it, without specifying how these will be implemented. Think of it as a "contract" that defines what operations are available, but not how they work internally.

* **Why ADT?** It provides modularity—we can change implementation without affecting code that uses the ADT.
* **Real-World Analogy:** A car's steering wheel (interface) works the same whether the car uses hydraulic or electric steering (implementation).

## 4. Core Theory Explanation

### A. What is an ADT?

**Definition:** An ADT is a mathematical model for data types where a data type is defined by its behavior (operations) from the user's point of view, not by its implementation.

**Components of an ADT:**
1. **Data:** The values that variables of the type can hold
2. **Operations:** The functions that can be performed on the data
3. **Axioms/Rules:** Constraints on the operations

### B. ADT vs. Data Structure

| Aspect | Abstract Data Type (ADT) | Data Structure |
|:-------|:-------------------------|:---------------|
| **Definition** | Logical/Conceptual view | Physical/Concrete implementation |
| **Focus** | What operations are supported | How operations are implemented |
| **Example** | List ADT (what it does) | Array, Linked List (how it's done) |
| **Level** | High-level specification | Low-level implementation |
| **Change** | Remains stable | Can be changed/optimized |

## 5. Common ADTs

### 1. List ADT
**Operations:**
- insert(x, position): Insert element x at position
- delete(position): Remove element at position
- find(x): Locate element x
- size(): Return number of elements

**Implementations:** Array, Linked List

### 2. Stack ADT
**Operations:**
- push(x): Add element to top
- pop(): Remove top element
- peek(): View top element
- isEmpty(): Check if empty

**Implementations:** Array-based, Linked List-based

### 3. Queue ADT
**Operations:**
- enqueue(x): Add element to rear
- dequeue(): Remove element from front
- front(): View front element
- isEmpty(): Check if empty

**Implementations:** Array-based, Circular Array, Linked List

### 4. Set ADT
**Operations:**
- add(x): Add element (if not present)
- remove(x): Remove element
- contains(x): Check membership
- union(S): Union with another set

**Implementations:** Hash table, Binary Search Tree

## 6. Visual Learning 🎨

### Diagram: ADT Abstraction Layers

```
┌──────────────────────────────────────┐
│     User/Client Code                 │  (Uses ADT interface)
├──────────────────────────────────────┤
│     ADT Interface                    │  (What operations?)
│  • Operations defined                │
│  • No implementation details         │
├──────────────────────────────────────┤
│     Implementation                   │  (How operations work?)
│  • Actual data structures            │
│  • Algorithm details                 │
└──────────────────────────────────────┘
```

## 7. Example: Stack ADT

### ADT Specification:
```
Stack ADT:
- push(item): Add item to top
- pop(): Remove and return top item
- peek(): Return top item without removing
- isEmpty(): Return true if stack is empty
- size(): Return number of items
```

### Implementation 1: Array-based
```cpp
class Stack {
private:
    int arr[MAX];
    int top;
public:
    void push(int x) { arr[++top] = x; }
    int pop() { return arr[top--]; }
    int peek() { return arr[top]; }
    bool isEmpty() { return top == -1; }
};
```

### Implementation 2: Linked List-based
```cpp
class Stack {
private:
    Node* top;
public:
    void push(int x) { 
        Node* newNode = new Node(x);
        newNode->next = top;
        top = newNode;
    }
    int pop() {
        int val = top->data;
        top = top->next;
        return val;
    }
};
```

## 8. Benefits of ADT

1. **Encapsulation:** Hide implementation details
2. **Modularity:** Changes don't affect users
3. **Reusability:** Same interface, different contexts
4. **Maintainability:** Easier to update and fix
5. **Flexibility:** Can swap implementations
6. **Security:** Users can't access internal data directly

## 9. Lecturer Notes

* **Analogy:** ADT is like a TV remote:
  - You know **what** buttons do (change channel, volume)
  - You don't know **how** it communicates with TV
  - Manufacturer can change internal mechanism without changing buttons

* **Teaching Tip:** Compare ADT to a restaurant menu (interface) vs. kitchen recipes (implementation).

## 10. Exam-Oriented Highlights

* **V. Imp:** Difference between ADT and Data Structure is frequently asked.
* **V. Imp:** Be able to specify operations for common ADTs.
* **Q:** Can one ADT have multiple implementations?
  **A:** Yes! Example: List ADT can be implemented as Array or Linked List.
* **Q:** Why use ADT?
  **A:** Abstraction, modularity, and flexibility in choosing implementation.

## 11. Key Takeaways

1. ✅ ADT is a logical view (what), Data Structure is physical view (how)
2. ✅ ADT defines operations without implementation details
3. ✅ Same ADT can have multiple implementations
4. ✅ ADT promotes good software engineering practices
5. ✅ Users work with ADT interface, not implementation
6. ✅ Common ADTs: List, Stack, Queue, Set, Map

## 12. Summary

An Abstract Data Type (ADT) is a high-level description of a collection of data and operations on that data, specified independent of any particular implementation. ADTs provide abstraction by separating the interface (what operations are supported) from the implementation (how operations are performed). This separation allows for flexibility, maintainability, and reusability in software design. Common ADTs include List, Stack, Queue, and Set, each with multiple possible implementations.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 06: Time-Space Trade-off](../Module_02_Asymptotic_Analysis/Chapter_06_Time_Space_Tradeoff.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 08: Arrays and Applications ➡️](Chapter_08_Arrays_and_Applications.md)

</div>
