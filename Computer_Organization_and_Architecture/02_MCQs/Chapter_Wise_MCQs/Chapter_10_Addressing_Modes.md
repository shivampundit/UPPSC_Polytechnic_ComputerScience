# Chapter 10: Addressing Modes - MCQs

## Level 1: Basic / Conceptual

**Q1. Which addressing mode specifies the operand value directly within the instruction itself?**

A. Direct Addressing Mode  
B. Immediate Addressing Mode  
C. Indirect Addressing Mode  
D. Register Addressing Mode

**Correct Answer:** B  
**Explanation:**  
In **Immediate Addressing Mode**, the operand is part of the instruction (e.g., `ADD R1, #5` adds the value 5). No memory reference is needed to fetch the operand, making it very fast for constants [web:243][web:244].  
**Difficulty Level:** Easy

---

**Q2. In which addressing mode is the effective address (EA) of the operand equal to the address part of the instruction?**

A. Immediate Mode  
B. Direct (Absolute) Mode  
C. Relative Mode  
D. Implied Mode

**Correct Answer:** B  
**Explanation:**  
In **Direct Addressing Mode**, the instruction contains the actual memory address of the operand. If the instruction says `LOAD 500`, the data is fetched from memory location 500. $EA = \text{Address Field}$ [web:239].  
**Difficulty Level:** Easy

---

**Q3. The instruction `PUSH A` implicitly operates on the Stack Pointer (SP). This is an example of:**

A. Register Indirect Mode  
B. Relative Mode  
C. Implied (Implicit) Mode  
D. Indexed Mode

**Correct Answer:** C  
**Explanation:**  
**Implied Mode** instructions do not explicitly specify an effective address for the operand. The location (in this case, the Top of Stack) is implied by the opcode itself [web:252].  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. Which addressing mode is most suitable for handling position-independent code (relocatable code)?**

A. Direct Mode  
B. Relative Addressing Mode  
C. Absolute Mode  
D. Register Mode

**Correct Answer:** B  
**Explanation:**  
**PC-Relative Addressing** calculates the effective address as $PC + \text{Offset}$. If the program is moved (relocated) in memory, the relative distance (offset) between the instruction and the target remains the same, so the code works without modification [web:245][web:254].  
**Difficulty Level:** Medium

---

**Q5. To access elements of an array `A[i]` efficiently, which addressing mode is preferred?**

A. Immediate Mode  
B. Indirect Mode  
C. Indexed Addressing Mode  
D. Relative Mode

**Correct Answer:** C  
**Explanation:**  
**Indexed Addressing** uses a base address (start of array) plus an index register (holding `i`). By incrementing the index register, successive elements of the array can be accessed easily in a loop [web:248][web:239].  
**Difficulty Level:** Medium

---

**Q6. Match the Addressing Mode to its Effective Address (EA) calculation formula:**

| Mode | EA Formula |
| :--- | :--- |
| 1. Relative | P. $EA = \text{Address Part}$ |
| 2. Indirect | Q. $EA = M[\text{Address Part}]$ |
| 3. Direct | R. $EA = PC + \text{Address Part}$ |

A. 1-P, 2-Q, 3-R  
B. 1-R, 2-Q, 3-P  
C. 1-Q, 2-R, 3-P  
D. 1-R, 2-P, 3-Q

**Correct Answer:** B  
**Explanation:**  
*   **Relative:** $EA = PC + \text{Offset}$ (R).
*   **Indirect:** The instruction holds the address of the pointer, so $EA = \text{Content of (Address)}$ (Q).
*   **Direct:** The instruction holds the address directly (P).
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Consider an instruction `LOAD 1000(R1)` where R1 contains `200`. The memory at address `200` contains `300`, memory at `1000` contains `500`, and memory at `1200` contains `800`. If "Base Register Addressing" is used, what value is loaded?**

A. 300  
B. 500  
C. 800  
D. 1200

**Correct Answer:** C  
**Explanation:**  
In Base Register (or Displacement) mode, $EA = \text{Base Register} + \text{Displacement}$.
*   Base Register (R1) = 200.
*   Displacement = 1000.
*   $EA = 200 + 1000 = 1200$.
*   Value loaded = $M[1200] = 800$.  
**Difficulty Level:** Hard

---

**Q8. Statement I: Indirect Addressing Mode requires two memory references to fetch an operand.**  
**Statement II: This mode provides a large address space but slows down execution.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** B  
**Explanation:**  
*   **Statement I is True:** First reference reads the pointer address; second reference reads the actual operand.
*   **Statement II is True:** It allows addressing memory words larger than the instruction address field (using a full pointer in memory), but the double access makes it slow.
*   However, II is an *consequence* or *property*, not the *explanation* of why two references are needed (the mechanism defines the need).  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): Immediate Addressing Mode is the fastest mode for operand retrieval.**  
**Reason (R): The operand is fetched from the cache memory along with the instruction, requiring no separate data memory access.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
Since the operand is embedded within the instruction bytes, when the CPU fetches the instruction, it gets the operand "for free" in the same cycle (or fetch block). There is no need to initiate a separate read cycle to the data memory segment, making it the fastest method (R explains A).  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 09 MCQs](Chapter_09_Stack_Organization.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 11 MCQs ➡️](Chapter_11_ALU.md)

</div>
