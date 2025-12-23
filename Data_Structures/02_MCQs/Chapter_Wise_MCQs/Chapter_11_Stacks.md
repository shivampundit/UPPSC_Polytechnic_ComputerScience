# Chapter 11: Stacks - MCQs

## Level 1: Basic / Conceptual

**Q1. A Stack is a:**

A. FIFO data structure  
B. LIFO data structure  
C. Random access data structure  
D. Tree structure

**Correct Answer:** B  
**Explanation:**  
Stack follows LIFO (Last-In-First-Out) principle - the last element added is the first to be removed. Think of a stack of plates: you add and remove from the top.  
**Difficulty Level:** Easy

---

**Q2. The operation to add an element to a stack is called:**

A. Enqueue  
B. Insert  
C. Push  
D. Append

**Correct Answer:** C  
**Explanation:**  
Push operation adds an element to the top of the stack. After push, the new element becomes the top element.  
**Difficulty Level:** Easy

---

**Q3. The operation to remove an element from a stack is called:**

A. Dequeue  
B. Delete  
C. Pop  
D. Remove

**Correct Answer:** C  
**Explanation:**  
Pop operation removes and returns the top element from the stack. After pop, the element below becomes the new top.  
**Difficulty Level:** Easy

---

**Q4. Which operation views the top element without removing it?**

A. Push  
B. Pop  
C. Peek (or Top)  
D. Search

**Correct Answer:** C  
**Explanation:**  
Peek (also called Top) returns the top element without removing it from the stack. It's a read-only operation that doesn't modify the stack.  
**Difficulty Level:** Easy

---

**Q5. The condition when no more elements can be added to a stack is called:**

A. Underflow  
B. Overflow  
C. Empty  
D. Full

**Correct Answer:** B  
**Explanation:**  
Stack overflow occurs when trying to push onto a full stack (in bounded/array implementation). Underflow occurs when trying to pop from an empty stack.  
**Difficulty Level:** Easy

---

**Q6. The time complexity of push and pop operations in a stack is:**

A. O(n)  
B. O(log n)  
C. O(1)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
Both push and pop operations work on the top of the stack only, taking constant time O(1) regardless of stack size. No traversal is needed.  
**Difficulty Level:** Easy

---

**Q7. A stack can be implemented using:**

A. Array only  
B. Linked list only  
C. Both array and linked list  
D. Neither

**Correct Answer:** C  
**Explanation:**  
Stack can be implemented using arrays (with top index) or linked lists (adding/removing at head). Both satisfy stack operations with O(1) time complexity.  
**Difficulty Level:** Easy

---

**Q8. In array-based stack implementation, which variable tracks the top?**

A. size  
B. top  
C. front  
D. rear

**Correct Answer:** B  
**Explanation:**  
A 'top' variable (index) tracks the position of the top element. Initially top = -1 (empty). After push, top++; after pop, top--.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. Which application does NOT use stacks?**

A. Function call management  
B. Expression evaluation  
C. Breadth-first search  
D. Undo mechanism

**Correct Answer:** C  
**Explanation:**  
BFS uses a queue (FIFO), not a stack. Stacks are used for: function calls (call stack), expression evaluation (postfix/infix conversion), undo operations, DFS, backtracking.  
**Difficulty Level:** Medium

---

**Q10. For evaluating postfix expression "5 3 + 2 *", the result is:**

A. 11  
B. 16  
C. 13  
D. 10

**Correct Answer:** B  
**Explanation:**  
Step 1: Push 5, Push 3
Step 2: Pop 3,5; Compute 5+3=8; Push 8
Step 3: Push 2
Step 4: Pop 2,8; Compute 8*2=16; Push 16
Result: 16  
**Difficulty Level:** Medium

---

**Q11. Infix expression "A + B * C" in postfix is:**

A. A B C * +  
B. A B + C *  
C. A B C + *  
D. * + A B C

**Correct Answer:** A  
**Explanation:**  
Following operator precedence (* before +): B * C first, then A +. Postfix maintains this order without parentheses: A B C * +.  
**Difficulty Level:** Medium

---

**Q12. To check balanced parentheses, we use:**

A. Queue  
B. Stack  
C. Array  
D. Tree

**Correct Answer:** B  
**Explanation:**  
Stack is ideal: push opening brackets, pop and match with closing brackets. If closing bracket doesn't match top, or stack empty/non-empty at end, parentheses are unbalanced.  
**Difficulty Level:** Medium

---

**Q13. The space complexity of recursive function calls is:**

A. O(1)  
B. O(log n)  
C. O(recursion depth)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
Each recursive call uses stack space (call stack). Space complexity equals maximum recursion depth. For linear recursion depth n, space is O(n).  
**Difficulty Level:** Medium

---

**Q14. Two stacks can share a single array by:**

A. Dividing array in half  
B. Starting one from left (index 0) and one from right (index n-1)  
C. Alternating elements  
D. Cannot share

**Correct Answer:** B  
**Explanation:**  
Efficient sharing: Stack1 grows from left (top1 starts at -1), Stack2 grows from right (top2 starts at n). Overflow when top1 + 1 == top2. Maximizes space utilization.  
**Difficulty Level:** Medium

---

**Q15. To reverse a string using stack:**

A. Push all characters, then pop all  
B. Use queue instead  
C. No need for stack  
D. Impossible

**Correct Answer:** A  
**Explanation:**  
Push each character onto stack (LIFO), then pop all. First character pushed is last popped, achieving reversal. Time: O(n), Space: O(n).  
**Difficulty Level:** Medium

---

**Q16. The Tower of Hanoi problem can be solved using:**

A. Queue  
B. Recursion (implicitly using call stack)  
C. Array  
D. Tree

**Correct Answer:** B  
**Explanation:**  
Tower of Hanoi is classically solved recursively. The recursive solution implicitly uses the call stack. Can also be solved iteratively using explicit stacks.  
**Difficulty Level:** Medium

---

**Q17. In expression evaluation, operator precedence is handled using:**

A. Queue  
B. Stack for operators  
C. Array  
D. No special structure needed

**Correct Answer:** B  
**Explanation:**  
During infix to postfix conversion, operator stack handles precedence: higher precedence operators pop lower precedence ones. Parentheses override precedence.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. For expression "(A + B) * C - D / E", the postfix form is:**

A. A B + C * D E / -  
B. A B C + * D E / -  
C. A B + C D E / * -  
D. A B + C * D E - /

**Correct Answer:** A  
**Explanation:**  
Step by step:
1. (A+B) → AB+
2. (AB+)*C → AB+C*
3. D/E → DE/
4. (AB+C*) - (DE/) → AB+C*DE/-  
**Difficulty Level:** Hard

---

**Q19. The minimum number of stacks needed to implement a queue is:**

A. 1  
B. 2  
C. 3  
D. Cannot be implemented

**Correct Answer:** B  
**Explanation:**  
Two stacks can implement a queue: Stack1 for enqueue, Stack2 for dequeue. When dequeue needed and Stack2 empty, transfer all from Stack1 to Stack2 (reversing order). Amortized O(1) per operation.  
**Difficulty Level:** Hard

---

**Q20. For iterative DFS traversal of a graph, we use:**

A. Queue  
B. Stack  
C. Priority queue  
D. Heap

**Correct Answer:** B  
**Explanation:**  
Iterative DFS uses explicit stack to mimic recursive call stack. Push start vertex, then repeatedly: pop vertex, process it, push unvisited neighbors. Stack enforces depth-first order.  
**Difficulty Level:** Hard

---

**Q21. A monotonic increasing stack maintains:**

A. Random order  
B. Elements in increasing order from bottom to top  
C. All same elements  
D. Decreasing order

**Correct Answer:** B  
**Explanation:**  
Monotonic increasing stack: when pushing, pop all elements greater than new element first. Maintains increasing order. Used in problems like next greater element, histogram area.  
**Difficulty Level:** Hard

---

**Q22. The "Next Greater Element" problem can be solved efficiently using:**

A. Brute force O(n²)  
B. Monotonic stack O(n)  
C. Sorting O(n log n)  
D. Only binary search

**Correct Answer:** B  
**Explanation:**  
Traverse array right to left, maintain monotonic decreasing stack. For each element, pop smaller elements (they found their next greater), then stack top is next greater. O(n) time, O(n) space.  
**Difficulty Level:** Hard

---

**Q23. To find the largest rectangular area in a histogram:**

A. Brute force O(n²)  
B. Stack-based O(n) solution  
C. Sorting required  
D. No efficient solution exists

**Correct Answer:** B  
**Explanation:**  
Use monotonic increasing stack tracking indices. When current bar is smaller than stack top, calculate area with popped bar as height. Classic O(n) stack algorithm.  
**Difficulty Level:** Hard

---

**Q24. The space complexity of converting infix to postfix using stack is:**

A. O(1)  
B. O(n) for operator stack  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
Worst case: all operators on stack (e.g., deeply nested parentheses). Stack size can be O(n) where n is expression length. Output also O(n), total space O(n).  
**Difficulty Level:** Hard

---

**Q25. A min-stack supports:**

A. Only push/pop  
B. Push, pop, and getMin() all in O(1)  
C. getMin() in O(n)  
D. Requires O(n²) space

**Correct Answer:** B  
**Explanation:**  
Min-stack maintains minimum element at each stack state. Implementation: two stacks (main and min) or single stack storing pairs (value, current_min). All operations O(1) time, O(n) space.  
**Difficulty Level:** Hard

---

**Q26. Stack overflow in recursive programs occurs when:**

A. Base case is reached  
B. Recursion depth exceeds stack limit  
C. Function returns  
D. Memory is freed

**Correct Answer:** B  
**Explanation:**  
Each recursive call consumes stack space for parameters, local variables, return address. If recursion too deep (no/incorrect base case, or problem size too large), stack memory exhausted causing overflow.  
**Difficulty Level:** Hard

---

**Q27. The Celebrity Problem (find person known by all but knows none) can be solved using:**

A. O(n²) brute force  
B. Stack-based O(n) solution  
C. Sorting  
D. No efficient solution

**Correct Answer:** B  
**Explanation:**  
Push all people onto stack. Pop two, eliminate non-celebrity based on knows() query. Repeat until one remains. Verify candidate. O(n) queries, O(n) space for stack.  
**Difficulty Level:** Hard

---

**Q28. Which data structure can be used to implement stack with getMiddle() operation in O(1)?**

A. Array  
B. Doubly linked list with pointer to middle  
C. Single linked list  
D. Cannot be done in O(1)

**Correct Answer:** B  
**Explanation:**  
Use doubly linked list with head and middle pointers. Push/pop at head adjusts middle pointer by checking size parity. All operations including getMiddle() in O(1).  
**Difficulty Level:** Hard

---

**Q29. To check if an expression has redundant parentheses:**

A. Count parentheses  
B. Use stack to track operators between parentheses  
C. Remove all parentheses  
D. Cannot be checked

**Correct Answer:** B  
**Explanation:**  
Use stack: push '(' and operators. On ')', check if operator exists between matching '('. If immediate '(' with no operator, redundant. Example: ((a+b)) has redundant outer ().  
**Difficulty Level:** Hard

...

**Q30. The stack frame (activation record) contains:**

A. Only return address  
B. Return address, parameters, local variables, saved registers  
C. Only local variables  
D. Only parameters

**Correct Answer:** B  
**Explanation:**  
Stack frame for function call contains: return address (where to resume), parameters, local variables, saved register values, frame pointer. Created on call, destroyed on return.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 10 MCQs](Chapter_10_Linked_Lists.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 12 MCQs ➡️](Chapter_12_Queues.md)

</div>
