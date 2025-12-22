# Chapter 08: General Register Organization - MCQs

## Level 1: Basic / Conceptual

**Q1. In a General Register Organization, the "Control Word" is used to:**

A. Store the result of an arithmetic operation.  
B. Select the source registers, destination register, and ALU operation for a clock cycle.  
C. Hold the address of the next instruction to be fetched.  
D. Determine the clock speed of the processor.

**Correct Answer:** B  
**Explanation:**  
The **Control Word** is a binary code that simultaneously configures the Multiplexers (to select operands), the ALU (to select the operation), and the Decoder (to select the destination register) for executing one micro-operation [web:56][web:214].  
**Difficulty Level:** Easy

---

**Q2. In a typical bus organization for 7 CPU registers, which component is used to select the source registers for the ALU?**

A. Decoder  
B. Encoder  
C. Multiplexer (MUX)  
D. Flip-Flop

**Correct Answer:** C  
**Explanation:**  
**Multiplexers** are used to select one register out of many to drive the A-bus or B-bus (inputs to the ALU). For example, if there are 7 registers, two 8x1 MUXes would be used to select the two operands [web:51][web:215].  
**Difficulty Level:** Easy

---

**Q3. Which component is responsible for directing the result from the ALU back to the correct destination register?**

A. Encoder  
B. Decoder  
C. Multiplexer  
D. Comparator

**Correct Answer:** B  
**Explanation:**  
A **Decoder** (connected to the SELD field of the control word) activates the "Load" enable signal of exactly one register, allowing the result on the output bus to be stored in that specific register [web:215].  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. A processor has 16 registers, an ALU with 32 operations, and uses a General Register Organization. What is the minimum size of the Control Word?**

A. 14 bits  
B. 16 bits  
C. 17 bits  
D. 20 bits

**Correct Answer:** C  
**Explanation:**  
*   **SELA** (Select Source A): $\log_2(16) = 4$ bits.  
*   **SELB** (Select Source B): $\log_2(16) = 4$ bits.  
*   **SELD** (Select Dest): $\log_2(16) = 4$ bits.  
*   **OPR** (ALU Op): $\log_2(32) = 5$ bits.  
*   **Total:** $4 + 4 + 4 + 5 = 17$ bits.  
**Difficulty Level:** Medium

---

**Q5. To perform the operation `R1 ← R2 - R3`, what are the roles of SELA, SELB, and SELD fields in the control word?**

A. SELA selects R1, SELB selects R2, SELD selects R3.  
B. SELA selects R2, SELB selects R3, SELD selects R1.  
C. SELA selects R3, SELB selects R2, SELD selects R1.  
D. SELA selects R1, SELB selects R3, SELD selects R2.

**Correct Answer:** B  
**Explanation:**  
*   **SELA:** Selects the first operand (R2).
*   **SELB:** Selects the second operand (R3).
*   **SELD:** Selects the destination register where the result will be stored (R1) [web:56].
**Difficulty Level:** Medium

---

**Q6. What happens if the SELA field in the control word is set to `000` (assuming `000` is mapped to "Input" instead of a register)?**

A. The system crashes.  
B. The ALU receives 0 as the operand.  
C. The ALU receives data from the external Input Data bus.  
D. The ALU performs a No-Op.

**Correct Answer:** C  
**Explanation:**  
In many designs, code `000` of the MUX is reserved for external data input. This allows data to be brought into the register file from the outside world (like Memory or I/O) through the ALU path [web:56].  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: General Register Organization typically uses a 3-bus structure internally.**  
**Statement II: This allows two operands to be read and one result to be written in the same clock cycle.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
A 3-bus structure consists of a **Bus A** (Source 1), **Bus B** (Source 2), and **Output Bus/Bus C** (Result). This specific architecture is chosen to enable the simultaneous movement of two operands to the ALU and the result back to the register file within a single clock tick, achieving high throughput [web:215].  
**Difficulty Level:** Hard

---

**Q8. Consider a Control Word where `SELA = R1`, `SELB = R1`, `OPR = XOR`, and `SELD = R1`. What is the effect of this operation?**

A. It doubles the value of R1.  
B. It clears R1 to zero.  
C. It complements the bits of R1.  
D. It performs no change (No-Op).

**Correct Answer:** B  
**Explanation:**  
The operation is `R1 ← R1 XOR R1`.  
Any value XORed with itself results in 0 (e.g., `1010` XOR `1010` = `0000`). This is a common, efficient idiom used in assembly language to clear a register.  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): The "Decoder" in the general register organization is connected to the Load input of all registers.**  
**Reason (R): It ensures that the result from the ALU is written to only one specific destination register.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
The result on the output bus is physically connected to the inputs of *all* registers. However, we want to update only *one*. The Decoder takes the `SELD` bits and activates the `Load` signal for only the selected register, enabling it to latch the data while others ignore it.  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 07 MCQs](Chapter_07_Processor_Organization.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 09 MCQs ➡️](Chapter_09_Stack_Organization.md)

</div>
