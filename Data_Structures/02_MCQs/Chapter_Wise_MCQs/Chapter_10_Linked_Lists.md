# Chapter 10: Linked Lists - MCQs

## Level 1: Basic / Conceptual

**Q1. The main advantage of a linked list over an array is:**

A. Faster access to elements  
B. Dynamic size and efficient insertions/deletions  
C. Less memory usage  
D. Better cache performance

**Correct Answer:** B  
**Explanation:**  
Linked lists allow dynamic memory allocation and efficient O(1) insertions/deletions at known positions (no shifting required). Arrays have fixed size and require shifting elements for insertions/deletions in the middle.  
**Difficulty Level:** Easy

---

**Q2. In a singly linked list, each node contains:**

A. Only data  
B. Data and one pointer to the next node  
C. Data and two pointers (previous and next)  
D. Data and a pointer to the head

**Correct Answer:** B  
**Explanation:**  
A singly linked list node has two parts: (1) data field to store the value, and (2) a next pointer that stores the address of the next node in the list.  
**Difficulty Level:** Easy

---

**Q3. The time complexity to insert a node at the beginning of a singly linked list is:**

A. O(1)  
B. O(n)  
C. O(log n)  
D. O(n²)

**Correct Answer:** A  
**Explanation:**  
Inserting at the beginning requires: create new node, set its next to current head, update head to new node. These are constant-time operations: O(1).  
**Difficulty Level:** Easy

---

**Q4. Which pointer marks the end of a singly linked list?**

A. HEAD  
B. TAIL  
C. NULL  
D. END

**Correct Answer:** C  
**Explanation:**  
The last node in a linked list has its next pointer set to NULL, indicating the end of the list. NULL is a special value meaning "no address".  
**Difficulty Level:** Easy

---

**Q5. The primary disadvantage of a linked list compared to an array is:**

A. Dynamic size  
B. No random access  
C. Can grow indefinitely  
D. Easier insertions

**Correct Answer:** B  
**Explanation:**  
Linked lists don't support direct/random access. To access the kth element, you must traverse k nodes from the head, taking O(k) time. Arrays provide O(1) random access.  
**Difficulty Level:** Easy

---

**Q6. In a doubly linked list, each node has:**

A. One pointer  
B. Two pointers (previous and next)  
C. Three pointers  
D. No pointers

**Correct Answer:** B  
**Explanation:**  
Doubly linked list nodes contain: (1) data, (2) prev pointer to the previous node, and (3) next pointer to the next node, allowing bidirectional traversal.  
**Difficulty Level:** Easy

---

**Q7. A circular linked list differs from a linear linked list in that:**

A. It uses less memory  
B. The last node points back to the first node  
C. It cannot be traversed  
D. It stores data differently

**Correct Answer:** B  
**Explanation:**  
In a circular linked list, the last node's next pointer points to the first node (head) instead of NULL, forming a circle. This allows continuous traversal.  
**Difficulty Level:** Easy

---

**Q8. To delete a node from a singly linked list, you need:**

A. The node to be deleted only  
B. The previous node and the node to be deleted  
C. The next node only  
D. The head node only

**Correct Answer:** B  
**Explanation:**  
To delete a node, you must update the previous node's next pointer to skip over the deleted node. Without access to the previous node, you can't update this link in a singly linked list.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. What is the time complexity to find the middle element of a linked list with n nodes?**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
To find the middle, you typically traverse the list (possibly using slow/fast pointer technique). Even with the optimization, you traverse ~n/2 nodes, which is O(n).  
**Difficulty Level:** Medium

---

**Q10. In a linked list of n nodes, what is the time complexity to insert a node at the end without a tail pointer?**

A. O(1)  
B. O(n)  
C. O(log n)  
D. O(n log n)

**Correct Answer:** B  
**Explanation:**  
Without a tail pointer, you must traverse all n nodes to reach the end, then insert. Traversal: O(n), Insertion: O(1), Total: O(n).  
**Difficulty Level:** Medium

---

**Q11. What is the main advantage of a doubly linked list over a singly linked list?**

A. Uses less memory  
B. Allows traversal in both directions  
C. Faster insertion at beginning  
D. Better cache performance

**Correct Answer:** B  
**Explanation:**  
Doubly linked lists can be traversed forward and backward. They also make deletion easier (can access previous node directly), but use more memory (extra pointer per node).  
**Difficulty Level:** Medium

---

**Q12. To reverse a singly linked list, what is the time and space complexity?**

A. O(n) time, O(n) space  
B. O(n²) time, O(1) space  
C. O(n) time, O(1) space  
D. O(n log n) time, O(1) space

**Correct Answer:** C  
**Explanation:**  
Reversing requires one pass through the list, reversing pointers: O(n) time. Using iterative approach with 3 pointers (prev, current, next): O(1) space.  
**Difficulty Level:** Medium

---

**Q13. In a circular linked list, how can you detect that you've completed one full cycle?**

A. Encounter NULL  
B. Compare current node with a marked starting node  
C. Count n nodes  
D. Both B and C

**Correct Answer:** D  
**Explanation:**  
Since there's no NULL, you must either: (1) remember the starting node and stop when you reach it again, or (2) count n nodes if n is known.  
**Difficulty Level:** Medium

---

**Q14. What is Floyd's Cycle Detection Algorithm (Tortoise and Hare) time complexity?**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
Floyd's algorithm uses slow (moves 1 step) and fast (moves 2 steps) pointers. If there's a cycle, they meet within O(n) steps. Without cycle, fast reaches end in O(n).  
**Difficulty Level:** Medium

---

**Q15. For a linked list implementation of a stack, which operation is most efficient?**

A. Access middle element  
B. Push/Pop at head  
C. Search for element  
D. Access last element

**Correct Answer:** B  
**Explanation:**  
Push and Pop at the head (front) of a linked list are O(1) operations - just update the head pointer. Other operations require traversal: O(n).  
**Difficulty Level:** Medium

---

**Q16. What is the memory overhead per node in a doubly linked list compared to an array?**

A. 1 pointer (4 or 8 bytes)  
B. 2 pointers (8 or 16 bytes)  
C. No overhead  
D. 1 byte

**Correct Answer:** B  
**Explanation:**  
Each doubly linked list node has two pointers (prev, next), each 4 bytes (32-bit) or 8 bytes (64-bit). Arrays have no pointer overhead, just contiguous data.  
**Difficulty Level:** Medium

---

**Q17. When would you prefer a linked list over an array?**

A. Frequent random access needed  
B. Frequent insertions/deletions at arbitrary positions  
C. Memory is limited  
D. Cache performance is critical

**Correct Answer:** B  
**Explanation:**  
Linked lists excel when frequent insertions/deletions occur, especially in the middle, as no shifting is required (O(1) once position found). Arrays require O(n) shifting.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. What is the minimum number of pointers needed to reverse a singly linked list iteratively?**

A. 1  
B. 2  
C. 3  
D. 4

**Correct Answer:** C  
**Explanation:**  
Three pointers are needed: (1) prev (initially NULL), (2) current (initially head), (3) next (to save next node before reversing link). This allows one-pass O(n) reversal with O(1) space.  
**Difficulty Level:** Hard

---

**Q19. In an XOR linked list, what is stored in the link field of each node?**

A. Address of next node  
B. XOR of previous and next node addresses  
C. XOR of all node addresses  
D. Address of previous node

**Correct Answer:** B  
**Explanation:**  
XOR linked list is a memory-efficient doubly linked list where each node stores: XOR(address of prev, address of next). This saves one pointer per node while allowing bidirectional traversal.  
**Difficulty Level:** Hard

---

**Q20. What is the time complexity to find the nth node from the end in a singly linked list (single pass)?**

A. O(1)  
B. O(n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
Using two pointers with n gap between them: move first pointer n steps, then move both until first reaches end. Second pointer is now at nth from end. Total: O(n) single pass.  
**Difficulty Level:** Hard

---

**Q21. For detecting and removing a cycle in a linked list, what is the complete time complexity?**

A. O(1)  
B. O(n)  
C. O(n²)  
D. O(n log n)

**Correct Answer:** B  
**Explanation:**  
Floyd's algorithm detects cycle in O(n). To remove it: find cycle start (O(n)), then traverse to node before start and set its next to NULL (O(n)). Total: O(n).  
**Difficulty Level:** Hard

---

**Q22. What is the space complexity of merging two sorted linked lists?**

A. O(1)  
B. O(n)  
C. O(log n)  
D. O(n²)

**Correct Answer:** A  
**Explanation:**  
Merging two sorted linked lists can be done in-place by just rearranging pointers, without creating new nodes. Only a few pointers needed: O(1) space. Time: O(m+n).  
**Difficulty Level:** Hard

---

**Q23. In a skip list (probabilistic data structure), what is the average search complexity?**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(√n)

**Correct Answer:** B  
**Explanation:**  
Skip list maintains multiple layers of linked lists with different "skip" distances. Average search, insert, delete: O(log n), similar to balanced trees but simpler to implement.  
**Difficulty Level:** Hard

---

**Q24. What is the key advantage of using a sentinel (dummy) node at the head of a linked list?**

A. Faster traversal  
B. Simplifies edge cases (empty list, insertion at beginning)  
C. Uses less memory  
D. Improves cache performance

**Correct Answer:** B  
**Explanation:**  
A sentinel node (always present, not counted) eliminates special cases: never need to check if list is empty or update head pointer. Simplifies code logic at cost of one extra node.  
**Difficulty Level:** Hard

---

**Q25. For a linked list with n nodes, what is the time complexity of sorting using merge sort?**

A. O(n log n)  
B. O(n²)  
C. O(n)  
D. O(log n)

**Correct Answer:** A  
**Explanation:**  
Merge sort on linked list: recursively split (using fast/slow pointers to find middle), sort halves, merge. Time: O(n log n), Space: O(log n) for recursion stack (no extra space for merge).  
**Difficulty Level:** Hard

---

**Q26. What technique is used to detect the start of a cycle in a linked list after detecting its existence?**

A. Keep a counter  
B. Move one pointer to head, then move both at same speed until they meet  
C. Use hash table  
D. Reverse the list

**Correct Answer:** B  
**Explanation:**  
After Floyd's algorithm detects cycle (pointers meet): move one pointer to head, keep other at meeting point. Move both one step at a time. They'll meet at cycle start. Mathematical proof ensures this works.  
**Difficulty Level:** Hard

---

**Q27. In a self-organizing list with "Move to Front" heuristic, what happens after accessing an element?**

A. Element is deleted  
B. Element is moved to the front of the list  
C. Element is moved to the back  
D. Nothing changes

**Correct Answer:** B  
**Explanation:**  
Move-to-Front (MTF) heuristic: after accessing an element, move it to the front. This improves access time for frequently accessed elements (temporal locality).  
**Difficulty Level:** Hard

---

**Q28. What is the time complexity to find the intersection point of two linked lists?**

A. O(1)  
B. O(m + n) where m, n are list lengths  
C. O(m × n)  
D. O(log(m + n))

**Correct Answer:** B  
**Explanation:**  
Optimal approach: find lengths m and n, align starting points by advancing in longer list, then move both pointers together until they meet. Total operations: O(m + n).  
**Difficulty Level:** Hard

---

**Q29. For a linked list, what is the best case time complexity for deleting all nodes with a specific value?**

A. O(1)  
B. O(k) where k is number of such nodes  
C. O(n)  
D. O(n log n)

**Correct Answer:** C  
**Explanation:**  
Even in best case (value not in list), you must traverse all n nodes to verify. If k occurrences exist, deletion is O(1) per node but traversal still requires O(n). Total: O(n).  
**Difficulty Level:** Hard

---

**Q30. What is the primary use case for a multiply-linked list (nodes with more than 2 pointers)?**

A. Faster insertion  
B. Representing complex data structures like sparse matrices or graphs  
C. Reducing memory usage  
D. Improving cache performance

**Correct Answer:** B  
**Explanation:**  
Multiply-linked lists (e.g., nodes with 4 pointers) can efficiently represent multi-dimensional data structures like sparse matrices (row/column links) or graphs with multiple relationships.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 09 MCQs](Chapter_09_Sparse_Matrices.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 11 MCQs ➡️](Chapter_11_Stacks.md)

</div>
