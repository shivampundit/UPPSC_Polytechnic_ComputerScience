# Chapter 09: Stack Organization - MCQs

## Level 1: Basic / Conceptual

**Q1. The Stack Organization in a computer system follows which access principle?**

A. FIFO (First In First Out)  
B. LIFO (Last In First Out)  
C. Random Access  
D. Associative Access

**Correct Answer:** B  
**Explanation:**  
A stack is a storage structure that operates on the **Last-In-First-Out (LIFO)** principle. The item most recently added (pushed) is the first one to be removed (popped) [web:202][web:235].  
**Difficulty Level:** Easy

---

**Q2. Which register is used to point to the top of the stack?**

A. Program Counter (PC)  
B. Instruction Register (IR)  
C. Stack Pointer (SP)  
D. Accumulator (AC)

**Correct Answer:** C  
**Explanation:**  
The **Stack Pointer (SP)** is a dedicated register that holds the address of the data item currently at the "top" of the stack. It is automatically incremented or decremented during PUSH/POP operations [web:202][web:226].  
**Difficulty Level:** Easy

---

**Q3. If a user tries to perform a "POP" operation on an empty stack, which error condition occurs?**

A. Stack Overflow  
B. Stack Underflow  
C. Segmentation Fault  
D. Page Fault

**Correct Answer:** B  
**Explanation:**  
**Stack Underflow** happens when the stack contains no elements (SP is at the base), and a POP command is executed. Conversely, pushing onto a full stack causes **Stack Overflow** [web:225][web:231].  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. In a "Memory Stack" that grows downwards (towards lower addresses), what is the correct sequence of operations for a PUSH command?**

A. `SP ← SP + 1` ; `M[SP] ← Data`  
B. `M[SP] ← Data` ; `SP ← SP + 1`  
C. `SP ← SP - 1` ; `M[SP] ← Data`  
D. `M[SP] ← Data` ; `SP ← SP - 1`

**Correct Answer:** C  
**Explanation:**  
For a stack growing downwards (typical in many CPUs like x86), the SP must first point to the *next* available empty slot (lower address) before writing.
1. Decrement SP (`SP ← SP - 1`).
2. Write Data (`M[SP] ← Data`).  
**Difficulty Level:** Medium

---

**Q5. Evaluate the following Reverse Polish Notation (RPN) expression using a stack: `3 4 + 5 *`**

A. 17  
B. 23  
C. 35  
D. 19

**Correct Answer:** C  
**Explanation:**  
1. Push 3. Stack: `[3]`
2. Push 4. Stack: `[3, 4]`
3. Op `+`: Pop 4, 3. Calc $3+4=7$. Push 7. Stack: `[7]`
4. Push 5. Stack: `[7, 5]`
5. Op `*`: Pop 5, 7. Calc $7 \times 5 = 35$. Push 35. Stack: `[35]`  
**Difficulty Level:** Medium

---

**Q6. Comparing a "Register Stack" vs. a "Memory Stack", which of the following is TRUE?**

A. Register stacks have unlimited size.  
B. Memory stacks are faster than register stacks.  
C. Register stacks are faster but have limited capacity.  
D. Memory stacks do not require a Stack Pointer.

**Correct Answer:** C  
**Explanation:**  
**Register Stack:** Implemented inside the CPU using a limited number of flip-flops. It is very fast but expensive and small.
**Memory Stack:** Implemented in RAM. It is slower (requires memory cycles) but flexible and large [web:202][web:204].  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: Zero-Address instructions (like `ADD`) are only possible in Stack-based architectures.**  
**Statement II: The operands for Zero-Address instructions are implicitly the top two elements of the stack.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
In stack architecture, the instruction `ADD` does not specify operands because the hardware logic is hardwired to pop the top two values ($TOS$ and $TOS-1$), add them, and push the result. This implicit addressing allows the instruction to have "Zero" address fields (II explains I).  
**Difficulty Level:** Hard

---

**Q8. Consider a stack of size 64 words. The Stack Pointer (SP) currently holds value `10`. What happens if 5 PUSH operations and 2 POP operations are performed? (Assume stack grows up, SP increments on Push).**

A. SP becomes 13  
B. SP becomes 15  
C. SP becomes 7  
D. Stack Overflow

**Correct Answer:** A  
**Explanation:**  
*   Initial SP = 10.
*   5 PUSH operations: `SP = 10 + 5 = 15`.
*   2 POP operations: `SP = 15 - 2 = 13`.
*   Final SP = 13. (Since $13 < 64$, no overflow occurs).  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): The Reverse Polish Notation (RPN) is preferred for evaluating arithmetic expressions in compilers.**  
**Reason (R): RPN eliminates the need for parentheses and operator precedence rules during evaluation.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
Standard infix notation `(A + B) * C` requires complex parsing logic to handle precedence and brackets. RPN `A B + C *` represents the execution order linearly. A computer can evaluate it in a single pass using a simple stack, making it highly efficient for compilers (R explains A) [web:224][web:236].  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 08 MCQs](Chapter_08_General_Register_Organization.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 10 MCQs ➡️](Chapter_10_Addressing_Modes.md)

</div>
