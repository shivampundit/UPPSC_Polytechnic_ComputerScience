# Chapter 07: Processor Organization - MCQs

## Level 1: Basic / Conceptual

**Q1. In a "Single Accumulator Organization," where is one of the operands for arithmetic operations implicitly located?**

A. In a general-purpose register (e.g., R1).  
B. In the Memory Data Register (MDR).  
C. In the Accumulator (AC).  
D. On the top of the stack.

**Correct Answer:** C  
**Explanation:**  
In Single Accumulator organizations (like early CPUs), instructions such as `ADD X` imply `AC ← AC + M[X]`. The Accumulator register is always one of the source operands and the destination for the result.  
**Difficulty Level:** Easy

---

**Q2. Which processor organization uses instructions with "Zero Addresses" (e.g., `ADD`)?**

A. General Register Organization  
B. Single Accumulator Organization  
C. Stack Organization  
D. Vector Processor Organization

**Correct Answer:** C  
**Explanation:**  
Stack-based processors use a Last-In-First-Out (LIFO) stack. Arithmetic instructions like `ADD` implicitly pop the top two values, add them, and push the result back. Since no explicit operand address is needed in the instruction, it is called a "Zero Address" instruction.  
**Difficulty Level:** Easy

---

**Q3. The primary advantage of "General Register Organization" over "Accumulator Organization" is:**

A. Reduced complexity of the Control Unit.  
B. Reduced number of memory accesses, improving speed.  
C. Smaller instruction size.  
D. Elimination of the need for an ALU.

**Correct Answer:** B  
**Explanation:**  
With multiple general-purpose registers (GPRs), frequently used variables can be kept inside the CPU. This avoids the bottleneck of constantly fetching operands from and storing results to the slower main memory, which is common in accumulator-based systems.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. Consider the instruction `ADD R1, R2, R3` (meaning `R1 ← R2 + R3`). This instruction format is typical of which organization?**

A. Stack Organization  
B. Single Accumulator Organization  
C. General Register Organization  
D. Memory-Memory Organization

**Correct Answer:** C  
**Explanation:**  
This is a **Three-Address Instruction**, typical of General Register Organization. It explicitly specifies two source registers and one destination register. Accumulator machines use One-Address, and Stack machines use Zero-Address formats.  
**Difficulty Level:** Medium

---

**Q5. In a processor with a Single Bus Organization, what is the main factor limiting the execution speed?**

A. The size of the register file.  
B. The width of the ALU.  
C. The bus contention, as only one transfer can occur at a time.  
D. The speed of the Instruction Decoder.

**Correct Answer:** C  
**Explanation:**  
In a single bus CPU, the ALU operands, results, and memory data all travel over the same path. For an operation like `C = A + B`, the bus is occupied sequentially for fetching A, fetching B, and storing C. This serial usage (contention) creates a performance bottleneck compared to multi-bus designs.  
**Difficulty Level:** Medium

---

**Q6. Match the Organization to its Instruction Style:**

| Organization | Instruction Example |
| :--- | :--- |
| 1. Accumulator | P. `ADD` (Implied operands) |
| 2. General Register | Q. `ADD X` (One operand address) |
| 3. Stack | R. `ADD R1, R2` (Two/Three operand addresses) |

A. 1-P, 2-Q, 3-R  
B. 1-Q, 2-R, 3-P  
C. 1-R, 2-P, 3-Q  
D. 1-Q, 2-P, 3-R

**Correct Answer:** B  
**Explanation:**  
*   **Accumulator:** Uses One-Address instructions (`ADD X`), implying `AC` is the other operand (Q).
*   **General Register:** Uses Two or Three-Address instructions (`ADD R1, R2`) (R).
*   **Stack:** Uses Zero-Address instructions (`ADD`), implying top of stack (P).
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: Stack Organization results in the smallest program code size (memory footprint).**  
**Statement II: Stack instructions do not require explicit address fields for operands.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
Since stack instructions (like `ADD`, `MUL`) have no operand fields (Zero Address), they are very short (often just the opcode byte). A program consisting of many such short instructions occupies less memory than one using 32-bit or 64-bit instructions with full addresses. Thus, II explains I.  
**Difficulty Level:** Hard

---

**Q8. Which of the following scenarios would justify using a "Register-Memory" architecture (like x86) over a "Load-Store" (Register-Register) architecture (like MIPS)?**

A. When you want to minimize the number of CPU registers to save die area.  
B. When you want to maximize the clock frequency by simplifying instruction decoding.  
C. When you want a fixed instruction length for easy pipelining.  
D. When you need to perform operations directly on data in memory without explicit loading.

**Correct Answer:** D  
**Explanation:**  
**Register-Memory** architectures allow arithmetic operations where one operand is in memory (e.g., `ADD EAX, [VAR]`). This reduces the "register pressure" (need for many registers) and code length (fewer `LOAD` instructions), whereas **Load-Store** (RISC) architectures strictly separate memory access from ALU operations.  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): In a Multiple Bus Organization, the ALU can perform an operation while data is being fetched from memory simultaneously.**  
**Reason (R): Multiple buses provide separate independent paths for data flow, allowing parallelism.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
In a 3-bus organization (for example), Bus A and Bus B can feed the ALU from registers, while the Instruction Fetch unit uses a separate path (or a previous cycle's buffer) to interact with memory. This parallelism reduces the number of cycles per instruction (CPI) compared to single-bus execution (R explains A).  
**Difficulty Level:** Hard

---

## Numerical MCQs

**Q10. If each bus transfer takes 1 cycle and the ALU operation takes 1 cycle, how many cycles are needed to execute `R1 ← R2 + R3` when operands are in registers? Compare Single-Bus vs 3-Bus organization.**

A. Single-Bus: 3 cycles; 3-Bus: 2 cycles  
B. Single-Bus: 4 cycles; 3-Bus: 2 cycles  
C. Single-Bus: 4 cycles; 3-Bus: 3 cycles  
D. Single-Bus: 5 cycles; 3-Bus: 3 cycles

**Correct Answer:** B  
**Solution:** Single-Bus requires sequential transfers: move R2 (1), move R3 (1), ALU add (1), write result to R1 (1) ⇒ 4 cycles. 3-Bus can feed both operands concurrently and write back on the next step: ALU add (1), write result (1) ⇒ 2 cycles.

---

**Q11. A stack machine uses 1-byte zero-address opcodes; a general register machine uses 4-byte three-address opcodes. For a program of 20 arithmetic operations, approximate code sizes are:**

A. Stack: 20B; Register: 80B  
B. Stack: 40B; Register: 80B  
C. Stack: 20B; Register: 20B  
D. Stack: 80B; Register: 20B

**Correct Answer:** A  
**Solution:** Stack: 20 × 1B = 20B. Register: 20 × 4B = 80B.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 06 MCQs](Chapter_06_Memory_Transfer.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 08 MCQs ➡️](Chapter_08_General_Register_Organization.md)

</div>
