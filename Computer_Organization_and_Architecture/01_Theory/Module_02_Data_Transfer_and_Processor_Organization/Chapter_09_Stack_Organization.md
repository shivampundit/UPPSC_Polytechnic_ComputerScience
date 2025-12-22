# Chapter 09: Stack Organization

## 1. Chapter Objective
To explain the LIFO (Last-In-First-Out) stack mechanism, differentiating between Register Stacks and Memory Stacks, and detailing PUSH/POP operations.

## 2. Syllabus Coverage
*   **Topic:** Stack organization.
*   **Module:** 02 (Data Transfer and Processor Organization).

## 3. Conceptual Introduction
A **Stack** is a storage structure that follows the **LIFO** principle. The last item put in is the first one taken out.
*   **Analogy:** A stack of plates in a cafeteria. You can only take the top plate (POP) or add a plate to the top (PUSH). You cannot access the bottom plate directly.

## 4. Core Theory Explanation
There are two ways to implement a stack in a computer:

### A. Register Stack (Hardware Stack)
*   **Concept:** A dedicated collection of finite registers (e.g., 64 registers).
*   **Components:**
    *   **SP (Stack Pointer):** Holds the address of the Top of Stack (TOS).
    *   **Stack Limits:** Hardware flags for **FULL** (cannot push) and **EMPTY** (cannot pop) [web:47].
*   **Pros:** Extremely fast (no memory access).
*   **Cons:** Limited size (expensive hardware).

### B. Memory Stack (Software Stack)
*   **Concept:** A reserved section of the main RAM is used as the stack.
*   **Components:**
    *   **SP:** A CPU register holding the memory address of the TOS.
    *   **Growth:** Typically grows **downwards** (towards lower memory addresses) [web:52][web:57].
*   **Pros:** Huge size (limited only by RAM).
*   **Cons:** Slower (requires memory cycles).

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **SP (Stack Pointer)** | The register tracking the current top element. |
| **PUSH** | The operation to insert data onto the stack. |
| **POP** | The operation to remove data from the stack. |
| **Stack Overflow** | Trying to PUSH when the stack is full. |
| **Stack Underflow** | Trying to POP when the stack is empty. |

## 6. Visual Learning

**FLOWCHART: PUSH Operation (Memory Stack growing down)**
Check Overflow? (No) → SP ← SP - 1 (Decrement SP) → M[SP] ← DR (Write Data) → Success

**FLOWCHART: POP Operation**
Check Underflow? (No) → DR ← M[SP] (Read Data) → SP ← SP + 1 (Increment SP) → Success

## 7. Working / Operation (Memory Stack)
*   **PUSH R1:**
    1.  `SP ← SP - 1` (Move pointer to new empty slot).
    2.  `M[SP] ← R1` (Store data).
*   **POP R1:**
    1.  `R1 ← M[SP]` (Retrieve data).
    2.  `SP ← SP + 1` (Move pointer back).

## 8. Examples
*   **Reverse Polish Notation (RPN):**
    *   Infix: `(A + B) * C`
    *   Postfix (Stack): `A B + C *`
    *   **Execution:** Push A, Push B, Add (Pop A, B, push Result), Push C, Multiply.

## 9. Lecturer Notes
*   **Crucial Distinction:** In many architectures (like x86), the stack grows **down** (High Address to Low Address). So PUSH **decrements** the SP. In a Register Stack, it often grows **up** (increments). Always clarify the direction.
*   **Why use it?** Stacks are essential for **Function Calls** and **Interrupt Handling** (saving the state).

## 10. Exam-Oriented Highlights
*   **Q:** What happens to the SP during a PUSH operation on a downward-growing stack? **A:** It is decremented.
*   **Q:** What is a zero-address instruction? **A:** An instruction that uses the stack (e.g., `ADD`), implying operands are the top two items.

## 11. Summary
Stacks (LIFO) are critical for nested subroutine calls and expression evaluation. They can be built using fast dedicated **registers** or flexible **memory** regions. The **SP** (Stack Pointer) is the key register managing access.
