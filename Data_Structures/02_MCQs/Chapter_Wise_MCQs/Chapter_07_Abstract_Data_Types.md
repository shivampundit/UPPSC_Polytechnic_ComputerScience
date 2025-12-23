# Chapter 07: Abstract Data Types - MCQs

## Level 1: Basic / Conceptual

**Q1. An Abstract Data Type (ADT) defines:**

A. Implementation details  
B. What operations can be performed, not how  
C. Programming language specifics  
D. Memory allocation strategy

**Correct Answer:** B  
**Explanation:**  
An ADT specifies WHAT operations are available (the interface) without specifying HOW they are implemented. For example, a Stack ADT defines push, pop, peek operations without specifying whether it uses an array or linked list internally.  
**Difficulty Level:** Easy

---

**Q2. Which is NOT a common ADT?**

A. List  
B. Stack  
C. Array  
D. Queue

**Correct Answer:** C  
**Explanation:**  
Array is a data structure (a concrete implementation), not an ADT. ADTs are abstract specifications like List, Stack, Queue, Set, Map that can be implemented using various data structures including arrays or linked lists.  
**Difficulty Level:** Easy

---

**Q3. The main advantage of using ADTs is:**

A. Faster execution  
B. Less memory usage  
C. Separation of interface from implementation  
D. Automatic garbage collection

**Correct Answer:** C  
**Explanation:**  
ADTs provide abstraction by separating the interface (what operations are available) from implementation (how operations are performed). This allows changing implementation without affecting code that uses the ADT.  
**Difficulty Level:** Easy

---

**Q4. Which ADT follows Last-In-First-Out (LIFO) principle?**

A. Queue  
B. Stack  
C. List  
D. Tree

**Correct Answer:** B  
**Explanation:**  
Stack ADT follows LIFO (Last-In-First-Out) where the most recently added element is the first to be removed. Think of a stack of plates - you add and remove from the top.  
**Difficulty Level:** Easy

---

**Q5. Which ADT follows First-In-First-Out (FIFO) principle?**

A. Stack  
B. Priority Queue  
C. Queue  
D. Set

**Correct Answer:** C  
**Explanation:**  
Queue ADT follows FIFO (First-In-First-Out) where elements are removed in the order they were added. Like a line of people - first person in line is first to be served.  
**Difficulty Level:** Easy

---

**Q6. A Set ADT ensures:**

A. Elements are ordered  
B. No duplicate elements  
C. FIFO ordering  
D. Constant time access

**Correct Answer:** B  
**Explanation:**  
Set ADT's defining property is that it contains no duplicate elements. Each element appears at most once. Sets may or may not maintain order depending on the implementation (e.g., HashSet vs TreeSet).  
**Difficulty Level:** Easy

---

**Q7. A Map (or Dictionary) ADT stores:**

A. Only keys  
B. Only values  
C. Key-value pairs  
D. Arrays

**Correct Answer:** C  
**Explanation:**  
Map ADT stores associations between keys and values (key-value pairs). Each key maps to exactly one value, allowing retrieval of values using their associated keys.  
**Difficulty Level:** Easy

---

**Q8. Encapsulation in ADTs means:**

A. Data and operations are bundled together  
B. Implementation is exposed  
C. No operations are allowed  
D. Data is always public

**Correct Answer:** A  
**Explanation:**  
Encapsulation means bundling data and operations that manipulate that data together, while hiding internal implementation details. Users interact with the ADT only through its defined interface.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. A Priority Queue ADT differs from a regular Queue because:**

A. It's slower  
B. Elements are served based on priority, not arrival order  
C. It can't be implemented  
D. It uses more memory

**Correct Answer:** B  
**Explanation:**  
Priority Queue ADT serves elements based on their priority (highest/lowest first), not arrival order. For example, in a hospital emergency room, critical patients are treated first regardless of arrival time.  
**Difficulty Level:** Medium

---

**Q10. Which operation is NOT typically part of the List ADT?**

A. Insert at position  
B. Delete at position  
C. Access by index  
D. Hash function

**Correct Answer:** D  
**Explanation:**  
List ADT typically supports insert, delete, access, search operations. Hash function is associated with Hash Table/Map ADT, not List ADT.  
**Difficulty Level:** Medium

---

**Q11. The Stack ADT can be implemented using:**

A. Array only  
B. Linked list only  
C. Both array and linked list  
D. Neither

**Correct Answer:** C  
**Explanation:**  
Stack ADT is abstract - it can be implemented using arrays (with a top index) or linked lists (adding/removing at head). Both implementations satisfy the Stack ADT interface.  
**Difficulty Level:** Medium

---

**Q12. For a Deque (Double-Ended Queue) ADT, operations are allowed:**

A. Only at front  
B. Only at rear  
C. At both front and rear  
D. At any position

**Correct Answer:** C  
**Explanation:**  
Deque (Double-Ended Queue) ADT allows insertion and deletion at both front and rear ends. It's more flexible than a regular queue but maintains linear structure.  
**Difficulty Level:** Medium

---

**Q13. A Bag (Multiset) ADT differs from Set ADT in that:**

A. It allows duplicates  
B. It's always sorted  
C. It's faster  
D. It uses less memory

**Correct Answer:** A  
**Explanation:**  
Bag (or Multiset) ADT is like a Set but allows duplicate elements. Each element can appear multiple times. For example, {1, 2, 2, 3} is a valid bag but not a valid set.  
**Difficulty Level:** Medium

---

**Q14. The main operations of a Stack ADT are:**

A. Enqueue, Dequeue  
B. Push, Pop, Peek  
C. Insert, Delete, Search  
D. Add, Remove, Contains

**Correct Answer:** B  
**Explanation:**  
Stack ADT's primary operations are: Push (add to top), Pop (remove from top), and Peek/Top (view top element without removing). These define the LIFO behavior.  
**Difficulty Level:** Medium

---

**Q15. Iterator is an ADT that:**

A. Sorts elements  
B. Provides sequential access to elements  
C. Implements hash functions  
D. Deletes elements

**Correct Answer:** B  
**Explanation:**  
Iterator ADT provides a way to access elements of a collection sequentially without exposing the underlying representation. It typically has hasNext() and next() operations.  
**Difficulty Level:** Medium

---

**Q16. Which statement about ADTs is TRUE?**

A. ADTs specify implementation details  
B. Multiple implementations of same ADT must have same complexity  
C. ADTs can have multiple implementations with different complexities  
D. ADTs are language-specific

**Correct Answer:** C  
**Explanation:**  
Same ADT can have different implementations with different performance characteristics. For example, List ADT implemented as array has O(1) access, while linked list implementation has O(n) access.  
**Difficulty Level:** Medium

---

**Q17. A Graph ADT typically includes operations like:**

A. Push and Pop  
B. Add Vertex, Add Edge, Get Neighbors  
C. Sort and Search  
D. Only traversal

**Correct Answer:** B  
**Explanation:**  
Graph ADT operations include adding/removing vertices and edges, getting neighbors of a vertex, checking for edge existence, and traversal operations (BFS/DFS).  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. The difference between interface and implementation in ADTs is:**

A. There is no difference  
B. Interface defines what, implementation defines how  
C. Interface is slower  
D. Implementation is abstract

**Correct Answer:** B  
**Explanation:**  
Interface defines WHAT operations are available and their signatures (the contract). Implementation defines HOW these operations are actually performed (the concrete realization). This separation is the essence of abstraction.  
**Difficulty Level:** Hard

---

**Q19. A Sorted Set ADT guarantees:**

A. No duplicates and elements in sorted order  
B. Only uniqueness  
C. Only sorting  
D. FIFO ordering

**Correct Answer:** A  
**Explanation:**  
Sorted Set ADT combines Set properties (no duplicates) with ordering (elements maintained in sorted order). Example: TreeSet in Java maintains elements in sorted order while ensuring uniqueness.  
**Difficulty Level:** Hard

---

**Q20. The concept of polymorphism in ADTs allows:**

A. Only one implementation  
B. Different implementations to be used interchangeably  
C. Faster execution  
D. Less memory usage

**Correct Answer:** B  
**Explanation:**  
Polymorphism allows different implementations of the same ADT to be used interchangeably through the same interface. Code written against the ADT interface works with any implementation.  
**Difficulty Level:** Hard

---

**Q21. A Position ADT in a List represents:**

A. An integer index  
B. An abstract reference to a location  
C. Always the first element  
D. Memory address

**Correct Answer:** B  
**Explanation:**  
Position ADT is an abstraction that represents a location in a list without exposing whether it's an index (for array) or node reference (for linked list). This maintains ADT abstraction.  
**Difficulty Level:** Hard

---

**Q22. Generic ADTs (using type parameters) provide:**

A. Slower performance  
B. Type safety and reusability  
C. No benefits  
D. Larger code size

**Correct Answer:** B  
**Explanation:**  
Generic ADTs (e.g., List<T> in Java) allow the same ADT to work with different types while maintaining type safety at compile time, improving code reusability and preventing type errors.  
**Difficulty Level:** Hard

---

**Q23. The Composite pattern relates to ADTs by:**

A. Avoiding ADTs  
B. Treating individual objects and compositions uniformly  
C. Making ADTs slower  
D. Removing abstraction

**Correct Answer:** B  
**Explanation:**  
Composite pattern allows treating primitive and composite objects uniformly through a common interface (ADT). For example, a File and Directory might both implement a FileSystem ADT.  
**Difficulty Level:** Hard

---

**Q24. Immutable ADTs are those where:**

A. Operations modify the object  
B. Operations return new objects, original unchanged  
C. No operations are allowed  
D. Implementation can't change

**Correct Answer:** B  
**Explanation:**  
Immutable ADTs don't allow modification after creation. Operations return new instances rather than modifying existing ones. This provides thread safety and simplifies reasoning about code.  
**Difficulty Level:** Hard

---

**Q25. Which design principle is most important for ADTs?**

A. Always use arrays  
B. Information hiding and encapsulation  
C. Expose all internal data  
D. Avoid abstraction

**Correct Answer:** B  
**Explanation:**  
Information hiding and encapsulation are fundamental to ADTs. By hiding implementation details and exposing only necessary operations, ADTs provide modularity, flexibility, and maintainability.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 06 MCQs](Chapter_06_Time_Space_Tradeoff.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 08 MCQs ➡️](Chapter_08_Arrays_and_Applications.md)

</div>
