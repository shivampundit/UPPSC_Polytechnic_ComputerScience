# Chapter 11: Stacks

## 1. Chapter Objective
To understand the stack data structure, its LIFO principle, implementation methods, and applications in solving computational problems.

## 2. Syllabus Coverage
* **Topic:** Stacks
* **Module:** 04 (Linear Data Structures)

## 3. Conceptual Introduction
A stack is a linear data structure that follows the Last-In-First-Out (LIFO) principle—the last element added is the first one to be removed, like a stack of plates.

* **The Big Picture:** Stacks are fundamental to how computers handle function calls, expression evaluation, and undo mechanisms.
* **Real-World Analogy:** A stack of plates in a cafeteria—you can only add or remove plates from the top, not from the middle or bottom.

## 4. Core Theory Explanation

### A. What is a Stack?

**Definition:** A stack is a linear data structure that follows the LIFO (Last-In-First-Out) principle, where insertion and deletion occur at only one end called the "top."

**Key Characteristics:**
- Elements are added and removed from the same end (top)
- No random access to middle elements
- Size can be fixed (array-based) or dynamic (linked list-based)

### B. Stack Operations

**1. Push:** Add an element to the top of the stack
**2. Pop:** Remove the top element from the stack
**3. Peek/Top:** View the top element without removing it
**4. isEmpty:** Check if the stack is empty
**5. isFull:** Check if the stack is full (for array-based)

### C. Stack Implementation Methods

**Method 1: Array-Based Implementation**

```cpp
#define MAX 1000

class Stack {
private:
    int top;
    int arr[MAX];
    
public:
    Stack() {
        top = -1;
    }
    
    bool isEmpty() {
        return (top < 0);
    }
    
    bool isFull() {
        return (top >= MAX - 1);
    }
    
    bool push(int x) {
        if (isFull()) {
            cout << "Stack Overflow" << endl;
            return false;
        }
        arr[++top] = x;
        return true;
    }
    
    int pop() {
        if (isEmpty()) {
            cout << "Stack Underflow" << endl;
            return -1;
        }
        return arr[top--];
    }
    
    int peek() {
        if (isEmpty()) {
            cout << "Stack is Empty" << endl;
            return -1;
        }
        return arr[top];
    }
};
```

**Time Complexity:**
- Push: O(1)
- Pop: O(1)
- Peek: O(1)
- isEmpty/isFull: O(1)

**Space Complexity:** O(n) where n is MAX size

**Method 2: Linked List-Based Implementation**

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

class Stack {
private:
    Node* top;
    
public:
    Stack() {
        top = NULL;
    }
    
    bool isEmpty() {
        return (top == NULL);
    }
    
    void push(int x) {
        Node* newNode = new Node(x);
        newNode->next = top;
        top = newNode;
    }
    
    int pop() {
        if (isEmpty()) {
            cout << "Stack Underflow" << endl;
            return -1;
        }
        Node* temp = top;
        int popped = top->data;
        top = top->next;
        delete temp;
        return popped;
    }
    
    int peek() {
        if (isEmpty()) {
            cout << "Stack is Empty" << endl;
            return -1;
        }
        return top->data;
    }
};
```

**Time Complexity:**
- Push: O(1)
- Pop: O(1)
- Peek: O(1)

**Space Complexity:** O(n) where n is number of elements

### D. Stack Applications

**1. Function Call Management (Call Stack):**
```cpp
void functionA() {
    cout << "Inside A" << endl;
    functionB();  // B pushed to call stack
    cout << "Back to A" << endl;
}

void functionB() {
    cout << "Inside B" << endl;
    functionC();  // C pushed to call stack
    cout << "Back to B" << endl;
}

void functionC() {
    cout << "Inside C" << endl;
    // C pops, control returns to B
}

// Call Stack Visualization:
// [functionC]  ← top (after B calls C)
// [functionB]
// [functionA]
// [main]
```

**2. Expression Evaluation:**

**Infix to Postfix Conversion:**

```cpp
int precedence(char op) {
    if (op == '+' || op == '-') return 1;
    if (op == '*' || op == '/') return 2;
    if (op == '^') return 3;
    return 0;
}

string infixToPostfix(string infix) {
    stack<char> st;
    string postfix = "";
    
    for (int i = 0; i < infix.length(); i++) {
        char ch = infix[i];
        
        // If operand, add to output
        if (isalnum(ch)) {
            postfix += ch;
        }
        // If '(', push to stack
        else if (ch == '(') {
            st.push(ch);
        }
        // If ')', pop until '('
        else if (ch == ')') {
            while (!st.empty() && st.top() != '(') {
                postfix += st.top();
                st.pop();
            }
            st.pop(); // Remove '('
        }
        // If operator
        else {
            while (!st.empty() && precedence(st.top()) >= precedence(ch)) {
                postfix += st.top();
                st.pop();
            }
            st.push(ch);
        }
    }
    
    // Pop remaining operators
    while (!st.empty()) {
        postfix += st.top();
        st.pop();
    }
    
    return postfix;
}

// Example: A+B*C → ABC*+
// Time: O(n), Space: O(n)
```

**3. Balanced Parentheses Check:**

```cpp
bool isBalanced(string expr) {
    stack<char> st;
    
    for (char ch : expr) {
        // If opening bracket, push
        if (ch == '(' || ch == '{' || ch == '[') {
            st.push(ch);
        }
        // If closing bracket
        else if (ch == ')' || ch == '}' || ch == ']') {
            if (st.empty()) return false;
            
            char top = st.top();
            if ((ch == ')' && top == '(') ||
                (ch == '}' && top == '{') ||
                (ch == ']' && top == '[')) {
                st.pop();
            } else {
                return false;
            }
        }
    }
    
    return st.empty();
}

// Examples:
// "{[()]}" → true
// "{[(])}" → false
// Time: O(n), Space: O(n)
```

**4. Postfix Expression Evaluation:**

```cpp
int evaluatePostfix(string postfix) {
    stack<int> st;
    
    for (char ch : postfix) {
        // If operand, push to stack
        if (isdigit(ch)) {
            st.push(ch - '0');
        }
        // If operator, pop two operands
        else {
            int val2 = st.top(); st.pop();
            int val1 = st.top(); st.pop();
            
            switch(ch) {
                case '+': st.push(val1 + val2); break;
                case '-': st.push(val1 - val2); break;
                case '*': st.push(val1 * val2); break;
                case '/': st.push(val1 / val2); break;
            }
        }
    }
    
    return st.top();
}

// Example: "234*+" → 2 + (3 * 4) = 14
// Time: O(n), Space: O(n)
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Stack** | A linear data structure following LIFO (Last-In-First-Out) principle. |
| **Top** | The end of the stack where insertion and deletion occur. |
| **Push** | Operation to add an element to the top of the stack. |
| **Pop** | Operation to remove the top element from the stack. |
| **Peek/Top** | Operation to view the top element without removing it. |
| **Stack Overflow** | Error condition when attempting to push onto a full stack. |
| **Stack Underflow** | Error condition when attempting to pop from an empty stack. |
| **LIFO** | Last-In-First-Out: the last element added is the first to be removed. |

## 6. Visual Learning 🎨

### 📊 Diagram 1: Stack Operations

```
Initial Stack:        After Push(40):      After Pop():
                      
    ┌────┐               ┌────┐              ┌────┐
    │ 30 │ ← top         │ 40 │ ← top        │ 30 │ ← top
    ├────┤               ├────┤              ├────┤
    │ 20 │               │ 30 │              │ 20 │
    ├────┤               ├────┤              ├────┤
    │ 10 │               │ 20 │              │ 10 │
    └────┘               ├────┤              └────┘
                         │ 10 │
                         └────┘
```

### 📊 Diagram 2: Array-Based vs. Linked List Stack

```
Array-Based Stack:
┌───────────────────────┐
│ [10] [20] [30] [ ] [ ]│
│   0    1    2   3   4 │
│              ↑         │
│             top = 2    │
└───────────────────────┘
Fixed Size, Fast Access

Linked List Stack:
    top
     ↓
  ┌────┬──┐   ┌────┬──┐   ┌────┬──┐
  │ 30 │ ●┼──→│ 20 │ ●┼──→│ 10 │ ×│
  └────┴──┘   └────┴──┘   └────┴──┘
Dynamic Size, Pointer Overhead
```

### 📊 Table 1: Array vs. Linked List Implementation

| Feature | Array-Based | Linked List-Based |
| :--- | :--- | :--- |
| **Size** | Fixed (MAX) | Dynamic |
| **Memory Usage** | Contiguous, may waste space | Non-contiguous, exact usage |
| **Push/Pop Time** | O(1) | O(1) |
| **Cache Performance** | Better (locality) | Worse (scattered) |
| **Overflow** | Possible | Not possible (until memory full) |
| **Implementation** | Simpler | More complex |

### 📊 Table 2: Expression Notations

| Notation | Example | Description |
| :--- | :--- | :--- |
| **Infix** | A + B * C | Operator between operands (human-readable) |
| **Prefix** | + A * B C | Operator before operands (Polish notation) |
| **Postfix** | A B C * + | Operator after operands (Reverse Polish) |

## 7. Code Examples

### Complete Stack Application: Undo Mechanism

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

class TextEditor {
private:
    string text;
    stack<string> history;
    
public:
    TextEditor() {
        text = "";
    }
    
    void write(string newText) {
        history.push(text);  // Save current state
        text += newText;
        cout << "Current text: " << text << endl;
    }
    
    void undo() {
        if (history.empty()) {
            cout << "Nothing to undo!" << endl;
            return;
        }
        text = history.top();
        history.pop();
        cout << "After undo: " << text << endl;
    }
    
    void display() {
        cout << "Text: " << text << endl;
    }
};

int main() {
    TextEditor editor;
    
    editor.write("Hello ");
    editor.write("World ");
    editor.write("!");
    editor.undo();
    editor.undo();
    editor.display();  // Output: Hello 
    
    return 0;
}
```

### Stack-Based Depth-First Search (DFS)

```cpp
#include <iostream>
#include <stack>
#include <vector>
using namespace std;

class Graph {
private:
    int V;  // Number of vertices
    vector<int>* adj;  // Adjacency list
    
public:
    Graph(int V) {
        this->V = V;
        adj = new vector<int>[V];
    }
    
    void addEdge(int v, int w) {
        adj[v].push_back(w);
    }
    
    void DFS(int start) {
        vector<bool> visited(V, false);
        stack<int> st;
        
        st.push(start);
        
        while (!st.empty()) {
            int vertex = st.top();
            st.pop();
            
            if (!visited[vertex]) {
                cout << vertex << " ";
                visited[vertex] = true;
            }
            
            // Push adjacent vertices
            for (int neighbor : adj[vertex]) {
                if (!visited[neighbor]) {
                    st.push(neighbor);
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
    
    cout << "DFS Traversal: ";
    g.DFS(0);  // Output: 0 2 1 4 3
    
    return 0;
}
```

## 8. Applications

### Real-World Applications of Stacks:

1. **Function Call Management:**
   - Operating system maintains a call stack
   - Tracks function calls and return addresses
   - Handles recursion

2. **Undo/Redo Operations:**
   - Text editors (Ctrl+Z)
   - Graphic design software
   - Database transactions

3. **Browser History:**
   - Back button functionality
   - Forward stack for redo navigation

4. **Expression Evaluation:**
   - Compilers evaluate arithmetic expressions
   - Convert infix to postfix/prefix
   - Calculate results efficiently

5. **Syntax Checking:**
   - Check balanced parentheses in code
   - Validate XML/HTML tags
   - Compiler syntax validation

6. **Backtracking Algorithms:**
   - Maze solving
   - N-Queens problem
   - Sudoku solver
   - Game tree exploration

7. **Memory Management:**
   - Stack memory allocation for local variables
   - Function call frames

## 9. Lecturer Notes 💡

### Teaching Tips:

**1. Physical Demonstration:**
- Use a stack of books or plates
- Students physically push/pop items
- Emphasize LIFO visually

**2. Relate to Real Life:**
- Cafeteria plate dispenser
- Stack of papers on a desk
- Browser back button

**3. Common Student Mistakes:**
- Confusing top with bottom
- Not checking for underflow/overflow
- Misunderstanding pointer manipulation in linked implementation

**4. Practice Progression:**
- Start with basic push/pop
- Move to balanced parentheses
- Then tackle infix-to-postfix
- Finally, complex applications

**5. Debugging Tips:**
- Draw stack state after each operation
- Trace through code step-by-step
- Use visualization tools

## 10. Exam-Oriented Highlights ⭐

### Most Important Topics for Exams:

1. **Stack Operations and Implementation** ⭐⭐⭐
   - Push, Pop, Peek operations
   - Array vs. Linked List implementation
   - Time/Space complexity

2. **Infix to Postfix Conversion** ⭐⭐⭐
   - Algorithm and implementation
   - Very common in exams

3. **Postfix Expression Evaluation** ⭐⭐⭐
   - Step-by-step evaluation
   - Frequent numerical problems

4. **Balanced Parentheses** ⭐⭐
   - Algorithm to check
   - Code implementation

5. **Applications of Stack** ⭐⭐
   - Function calls, recursion
   - Undo mechanisms, backtracking

### Expected Question Patterns:

**Theoretical:**
- Define stack and its operations
- Advantages of stack data structure
- Difference between array and linked list implementation

**Numerical:**
- Convert infix to postfix: A+B*(C-D)
- Evaluate postfix: 562+*
- Trace stack operations step-by-step

**Coding:**
- Implement stack using array
- Check balanced parentheses
- Infix to postfix conversion

## 11. Common Problems and Solutions

**Problem 1:** Implement stack using two queues.

```cpp
class StackUsingQueues {
    queue<int> q1, q2;
    
public:
    void push(int x) {
        q2.push(x);
        while (!q1.empty()) {
            q2.push(q1.front());
            q1.pop();
        }
        swap(q1, q2);
    }
    
    int pop() {
        if (q1.empty()) return -1;
        int x = q1.front();
        q1.pop();
        return x;
    }
    
    int top() {
        return q1.empty() ? -1 : q1.front();
    }
};
// Push: O(n), Pop: O(1)
```

**Problem 2:** Get minimum element in O(1) time.

```cpp
class MinStack {
    stack<int> mainStack;
    stack<int> minStack;
    
public:
    void push(int x) {
        mainStack.push(x);
        if (minStack.empty() || x <= minStack.top()) {
            minStack.push(x);
        }
    }
    
    void pop() {
        if (mainStack.top() == minStack.top()) {
            minStack.pop();
        }
        mainStack.pop();
    }
    
    int getMin() {
        return minStack.top();
    }
};
// All operations: O(1)
```

**Problem 3:** Reverse a string using stack.

```cpp
string reverseString(string str) {
    stack<char> st;
    
    // Push all characters
    for (char ch : str) {
        st.push(ch);
    }
    
    // Pop to get reversed
    string reversed = "";
    while (!st.empty()) {
        reversed += st.top();
        st.pop();
    }
    
    return reversed;
}
// Time: O(n), Space: O(n)
```

## 12. Key Takeaways

1. ✅ Stacks follow LIFO (Last-In-First-Out) principle
2. ✅ Two main implementations: array-based (fixed size) and linked list (dynamic)
3. ✅ All basic operations (push, pop, peek) are O(1)
4. ✅ Essential for function call management and recursion
5. ✅ Used extensively in expression evaluation and conversion
6. ✅ Fundamental to backtracking algorithms and undo mechanisms
7. ✅ Stack overflow and underflow are critical error conditions to handle

## 13. Summary

Stacks are fundamental linear data structures that operate on the LIFO principle, where elements are added and removed from the same end (top). They can be implemented using arrays (fixed size) or linked lists (dynamic size), both offering O(1) time complexity for basic operations. Stacks are essential in computer science for managing function calls, evaluating expressions, checking balanced parentheses, and implementing undo mechanisms. Their simple yet powerful nature makes them indispensable in compiler design, operating systems, and algorithm development, particularly for backtracking and depth-first search applications.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 10: Linked Lists](Chapter_10_Linked_Lists.md) | [🏠 Table of Contents](../../../README.md) | [Next: Chapter 12: Queues ➡️](Chapter_12_Queues.md)

</div>
