# Chapter 12: Queues - MCQs

## Level 1: Basic / Conceptual

**Q1. A Queue is a:**

A. LIFO data structure  
B. FIFO data structure  
C. Random access structure  
D. Tree structure

**Correct Answer:** B  
**Explanation:**  
Queue follows FIFO (First-In-First-Out) principle - the first element added is the first to be removed. Like a line of people: first person in line is first to be served.  
**Difficulty Level:** Easy

---

**Q2. The operation to add an element to a queue is called:**

A. Push  
B. Pop  
C. Enqueue  
D. Insert

**Correct Answer:** C  
**Explanation:**  
Enqueue operation adds an element to the rear (back) of the queue. The new element becomes the last element in the queue.  
**Difficulty Level:** Easy

---

**Q3. The operation to remove an element from a queue is called:**

A. Dequeue  
B. Pop  
C. Delete  
D. Remove

**Correct Answer:** A  
**Explanation:**  
Dequeue operation removes and returns the element from the front of the queue. After dequeue, the next element becomes the new front.  
**Difficulty Level:** Easy

---

**Q4. In a queue, elements are removed from:**

A. Rear  
B. Middle  
C. Front  
D. Any position

**Correct Answer:** C  
**Explanation:**  
In a queue, elements are always removed from the front (following FIFO). New elements are added at the rear, creating a flow from rear to front.  
**Difficulty Level:** Easy

---

**Q5. The time complexity of enqueue and dequeue operations is:**

A. O(1)  
B. O(n)  
C. O(log n)  
D. O(n²)

**Correct Answer:** A  
**Explanation:**  
Both enqueue (add at rear) and dequeue (remove from front) are O(1) operations as they only involve updating pointers/indices at the ends.  
**Difficulty Level:** Easy

---

**Q6. A circular queue solves the problem of:**

A. Overflow  
B. Wasted space in linear queue  
C. Slow operations  
D. Memory leaks

**Correct Answer:** B  
**Explanation:**  
In linear queue, rear moves forward with enqueues. Even after dequeues create space at front, it can't be reused. Circular queue wraps around using modulo, reusing freed space.  
**Difficulty Level:** Easy

---

**Q7. In a circular queue, front and rear wrap around using:**

A. Division  
B. Subtraction  
C. Modulo operation  
D. Multiplication

**Correct Answer:** C  
**Explanation:**  
Circular queue uses modulo: rear = (rear + 1) % SIZE and front = (front + 1) % SIZE. This wraps indices back to 0 when reaching SIZE, creating circular behavior.  
**Difficulty Level:** Easy

---

**Q8. A queue can be implemented using:**

A. Array only  
B. Linked list only  
C. Both array and linked list  
D. Neither

**Correct Answer:** C  
**Explanation:**  
Queue can be implemented using arrays (circular queue for efficiency) or linked lists (with head and tail pointers). Both provide O(1) enqueue and dequeue operations.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. In a circular queue of size 5, if front=2 and rear=4, how many elements are present?**

A. 2  
B. 3  
C. 4  
D. 5

**Correct Answer:** B  
**Explanation:**  
Elements = (rear - front + SIZE) % SIZE + 1 = (4-2+5)%5 + 1 = 7%5 + 1 = 2+1 = 3. Or count positions: 2, 3, 4 = 3 elements. One position kept empty to distinguish full from empty.  
**Difficulty Level:** Medium

---

**Q10. The condition for circular queue being full is:**

A. rear == front  
B. (rear + 1) % SIZE == front  
C. rear == SIZE - 1  
D. front == -1

**Correct Answer:** B  
**Explanation:**  
Queue is full when next rear position would overlap with front: (rear + 1) % SIZE == front. We keep one space empty to distinguish full from empty condition.  
**Difficulty Level:** Medium

---

**Q11. A priority queue dequeues elements based on:**

A. Arrival order  
B. Priority (highest/lowest first)  
C. Random order  
D. Alphabetical order

**Correct Answer:** B  
**Explanation:**  
Priority queue serves elements based on priority, not arrival order. Can be min-priority (lowest first) or max-priority (highest first). Typically implemented using heaps.  
**Difficulty Level:** Medium

---

**Q12. Which algorithm uses a queue?**

A. Depth-first search  
B. Breadth-first search  
C. Quick sort  
D. In-order traversal

**Correct Answer:** B  
**Explanation:**  
BFS uses a queue to explore nodes level by level. Enqueue start vertex, then repeatedly: dequeue vertex, process it, enqueue unvisited neighbors. Queue ensures level-order exploration.  
**Difficulty Level:** Medium

---

**Q13. A deque (double-ended queue) allows:**

A. Insertion and deletion only at front  
B. Insertion and deletion only at rear  
C. Insertion and deletion at both front and rear  
D. No operations

**Correct Answer:** C  
**Explanation:**  
Deque supports insertFront(), insertRear(), deleteFront(), deleteRear() - all four operations at both ends. More flexible than standard queue, can be used as stack or queue.  
**Difficulty Level:** Medium

---

**Q14. To implement a queue using two stacks:**

A. Use one stack for enqueue, one for dequeue  
B. Impossible  
C. Use one stack only  
D. Use three stacks

**Correct Answer:** A  
**Explanation:**  
Stack1 for enqueue (just push). For dequeue: if Stack2 empty, transfer all from Stack1 to Stack2 (reversing order), then pop from Stack2. Amortized O(1) per operation.  
**Difficulty Level:** Medium

---

**Q15. In CPU scheduling, which queue implementation is used?**

A. Simple queue for FCFS  
B. Priority queue for priority scheduling  
C. Circular queue for round-robin  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Different scheduling uses different queues: FCFS uses simple FIFO queue, priority scheduling uses priority queue, round-robin uses circular queue for cyclic process scheduling.  
**Difficulty Level:** Medium

---

**Q16. For a queue implemented using linked list with head and tail pointers:**

A. Enqueue at tail is O(1)  
B. Dequeue at head is O(1)  
C. Both A and B  
D. Both are O(n)

**Correct Answer:** C  
**Explanation:**  
With both head (front) and tail (rear) pointers: enqueue adds at tail (O(1)), dequeue removes from head (O(1)). Without tail pointer, enqueue would be O(n) to find last node.  
**Difficulty Level:** Medium

---

**Q17. The main application of circular queue is:**

A. CPU scheduling  
B. Memory management  
C. Traffic management systems  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Circular queues are used in: CPU scheduling (round-robin), buffering (keyboard, printer buffers), traffic systems (traffic light timing), anywhere cyclic resource allocation is needed.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. A queue with getMin() operation in O(1) requires:**

A. Single queue  
B. Queue with auxiliary min-queue/deque  
C. Priority queue  
D. Cannot be done in O(1)

**Correct Answer:** B  
**Explanation:**  
Maintain auxiliary double-ended queue (deque) storing indices/values in increasing order. On enqueue, remove elements from back larger than new element. Front of deque always has minimum. All operations O(1) amortized.  
**Difficulty Level:** Hard

---

**Q19. For implementing k queues in a single array:**

A. Divide array into k equal parts (fixed allocation)  
B. Use dynamic allocation with overflow handling  
C. Both A and B are possible  
D. Cannot be done

**Correct Answer:** C  
**Explanation:**  
Fixed: divide array into k segments, simple but can waste space. Dynamic: track free space, allow queues to grow/shrink, handle overflow by shifting. Trade-off between simplicity and space efficiency.  
**Difficulty Level:** Hard

---

**Q20. The sliding window maximum problem can be solved using:**

A. Simple queue O(nk)  
B. Monotonic deque O(n)  
C. Priority queue O(n log k)  
D. Both B and C

**Correct Answer:** D  
**Explanation:**  
Monotonic decreasing deque maintains potential maximums for current window - O(n). Priority queue (max-heap) can also solve it - O(n log k). Deque is more efficient for this specific problem.  
**Difficulty Level:** Hard

---

**Q21. In a circular queue of size n, maximum elements that can be stored is:**

A. n  
B. n-1  
C. n+1  
D. 2n

**Correct Answer:** B  
**Explanation:**  
One position must be kept empty to distinguish between full and empty conditions. If all n positions used, full and empty both have front==rear, creating ambiguity.  
**Difficulty Level:** Hard

---

**Q22. Josephus problem can be efficiently solved using:**

A. Array  
B. Circular queue/list  
C. Stack  
D. Tree

**Correct Answer:** B  
**Explanation:**  
Josephus problem: n people in circle, eliminate every kth. Circular queue/list naturally models this. Dequeue and enqueue (k-1) people, then dequeue (eliminate) one. Repeat until one remains.  
**Difficulty Level:** Hard

---

**Q23. For a priority queue implemented as binary heap:**

A. Insertion is O(log n), extraction is O(1)  
B. Insertion is O(1), extraction is O(log n)  
C. Both insertion and extraction are O(log n)  
D. Both are O(1)

**Correct Answer:** C  
**Explanation:**  
Binary heap: insert at end and bubble up (O(log n)), extract root and bubble down (O(log n)). Finding min/max is O(1) (root), but removing it requires restructuring - O(log n).  
**Difficulty Level:** Hard

---

**Q24. To implement a stack using a single queue:**

A. Impossible  
B. Make enqueue costly O(n), pop is O(1)  
C. Make push O(1), dequeue costly O(n)  
D. Both B and C work

**Correct Answer:** B  
**Explanation:**  
On push: enqueue new element, then dequeue and enqueue all n-1 existing elements. This moves new element to front. Pop is just dequeue. Makes most recent element accessible first (LIFO).  
**Difficulty Level:** Hard

---

**Q25. In a bounded buffer producer-consumer problem:**

A. Producers use stack, consumers use queue  
B. Both use same circular queue with synchronization  
C. No data structure needed  
D. Use separate structures

**Correct Answer:** B  
**Explanation:**  
Circular queue models bounded buffer: producers enqueue (produce), consumers dequeue (consume). Synchronization (semaphores/locks) prevents race conditions when buffer is full/empty.  
**Difficulty Level:** Hard

---

**Q26. The time complexity of finding kth element from the front in a queue is:**

A. O(1)  
B. O(k)  
C. O(log k)  
D. O(n)

**Correct Answer:** B  
**Explanation:**  
Must dequeue k-1 elements to reach kth element. Each dequeue is O(1), total O(k). If non-destructive peek needed, must enqueue back after viewing - still O(k).  
**Difficulty Level:** Hard

---

**Q27. A queue supporting findMiddle() in O(1) requires:**

A. Array implementation  
B. Doubly linked list with pointer to middle  
C. Single linked list  
D. Cannot be done in O(1)

**Correct Answer:** B  
**Explanation:**  
Use doubly linked list with front, rear, and middle pointers. On enqueue/dequeue, adjust middle pointer based on size parity. All operations including findMiddle() in O(1).  
**Difficulty Level:** Hard

---

**Q28. For event-driven simulation, which queue type is most appropriate?**

A. Simple FIFO queue  
B. Priority queue ordered by event time  
C. Stack  
D. Circular queue

**Correct Answer:** B  
**Explanation:**  
Event-driven simulation needs events processed in time order, not arrival order. Priority queue (min-heap) with event time as priority ensures next event to occur is always processed first.  
**Difficulty Level:** Hard

---

**Q29. The wasted space problem in simple queue implementation can be quantified as:**

A. Always 0%  
B. Up to (rear/SIZE) × 100%  
C. Up to (front/SIZE) × 100%  
D. Always 50%

**Correct Answer:** C  
**Explanation:**  
As front advances, space before it becomes unusable in simple queue. Worst case: front near SIZE-1, all space before front wasted. Wasted = front positions out of SIZE total ≈ (front/SIZE) × 100%.  
**Difficulty Level:** Hard

---

**Q30. To reverse a queue using only queue operations:**

A. Impossible  
B. Use recursion (implicit stack)  
C. Use auxiliary queue  
D. Both B works

**Correct Answer:** B  
**Explanation:**  
Recursively dequeue all elements (storing in call stack), then enqueue them back during unwinding. Base case: empty queue. Recursion depth = n, space O(n) for call stack.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 11 MCQs](Chapter_11_Stacks.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 13 MCQs ➡️](Chapter_13_Searching_and_Sorting.md)

</div>
