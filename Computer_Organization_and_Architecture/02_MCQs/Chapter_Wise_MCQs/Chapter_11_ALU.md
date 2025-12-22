# Chapter 11: Arithmetic and Logic Unit (ALU) - MCQs

## Level 1: Basic / Conceptual

**Q1. The Arithmetic Logic Unit (ALU) is primarily responsible for:**

A. Fetching instructions from memory.  
B. Storing data permanently on a disk.  
C. Performing integer arithmetic and bitwise logic operations.  
D. Managing Input/Output devices.

**Correct Answer:** C  
**Explanation:**  
The ALU is the combinational digital circuit within the processor that executes all arithmetic (Add, Sub, Mul) and logical (AND, OR, NOT) operations [web:261][web:265].  
**Difficulty Level:** Easy

---

**Q2. Which flag in the Status Register is set when the result of an arithmetic operation is `0`?**

A. Carry Flag (C)  
B. Overflow Flag (V)  
C. Zero Flag (Z)  
D. Sign Flag (S)

**Correct Answer:** C  
**Explanation:**  
The **Zero Flag (Z)** is a single bit in the status register (PSW) that is set to `1` (True) if the result of the last ALU operation was zero. Otherwise, it is cleared to `0` [web:266].  
**Difficulty Level:** Easy

---

**Q3. What distinguishes an "Arithmetic Shift Right" from a "Logical Shift Right"?**

A. Arithmetic Shift Right fills the vacated MSB with 0.  
B. Logical Shift Right fills the vacated MSB with the sign bit.  
C. Arithmetic Shift Right preserves the sign bit (MSB), while Logical Shift Right fills it with 0.  
D. There is no difference; they are synonymous.

**Correct Answer:** C  
**Explanation:**  
**Arithmetic Shift Right (ASR)** is used for signed numbers (divide by 2). It replicates the sign bit (MSB) to ensure a negative number stays negative. **Logical Shift Right (LSR)** is for unsigned data and simply shifts in a 0, potentially changing the sign [web:260][web:274].  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. The main advantage of a "Carry Look-Ahead Adder" over a "Ripple Carry Adder" is:**

A. It uses fewer logic gates.  
B. It consumes less power.  
C. It significantly reduces the propagation delay of the carry.  
D. It can perform subtraction without extra hardware.

**Correct Answer:** C  
**Explanation:**  
In a **Ripple Carry Adder**, each bit position must wait for the carry from the previous position, causing a delay proportional to $N$ bits. A **Carry Look-Ahead Adder** calculates the carry signals for all positions simultaneously (in parallel) using extra logic ($G$ and $P$ functions), drastically reducing delay [web:264][web:270].  
**Difficulty Level:** Medium

---

**Q5. When adding two signed 8-bit numbers, which condition indicates that an "Overflow" has occurred?**

A. There is a carry out of the MSB.  
B. The Carry-In to the MSB is different from the Carry-Out of the MSB.  
C. The result is zero.  
D. The Sign bit of the result is 1.

**Correct Answer:** B  
**Explanation:**  
For signed 2's complement arithmetic, overflow occurs if the addition of two positive numbers yields a negative result or vice-versa. This is detected electronically by `XOR`ing the Carry-In ($C_{n-1}$) and Carry-Out ($C_n$) of the Most Significant Bit. If $C_{in} \neq C_{out}$, Overflow ($V=1$) [web:263][web:269].  
**Difficulty Level:** Medium

---

**Q6. Match the Logic Gate to its ALU function:**

| Gate | Function |
| :--- | :--- |
| 1. XOR | P. Masking bits (clearing to 0) |
| 2. AND | Q. Comparing two equal numbers (Result = 0) |
| 3. OR | R. Setting specific bits to 1 |

A. 1-Q, 2-P, 3-R  
B. 1-P, 2-Q, 3-R  
C. 1-R, 2-P, 3-Q  
D. 1-Q, 2-R, 3-P

**Correct Answer:** A  
**Explanation:**  
*   **XOR:** If two bits are equal, $A \oplus B = 0$. Used for comparison (Q).
*   **AND:** Used for **Masking** (forcing bits to 0) (P).
*   **OR:** Used for **Setting** (forcing bits to 1) (R).
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: The ALU is a sequential circuit because it contains internal flip-flops for the result.**  
**Statement II: The ALU is typically designed as a combinational circuit where the output depends solely on current inputs.**

A. Statement I is true, Statement II is false.  
B. Statement I is false, Statement II is true.  
C. Both statements are true.  
D. Both statements are false.

**Correct Answer:** B  
**Explanation:**  
The core ALU is a **Combinational Circuit** (gates, adders, muxes). It does *not* store data; it processes it. The registers (Accumulator, Flags) that store the results are external to the ALU core, though functionally tightly coupled. Thus, Statement I is false and II is true [web:261][web:268].  
**Difficulty Level:** Hard

---

**Q8. A 4-bit ALU is performing `Subtract` operation on $A=5 (0101)$ and $B=7 (0111)$. Which flags will be set? (Assume $A-B$ is implemented as $A + \bar{B} + 1$).**

A. $Z=0, S=1, C=0$  
B. $Z=0, S=0, C=1$  
C. $Z=1, S=0, C=1$  
D. $Z=0, S=1, C=1$

**Correct Answer:** A  
**Explanation:**  
Operation: $5 - 7 = -2$.
*   $A = 0101$
*   $-B$ (2's comp of 7) = $1000 + 1 = 1001$
*   Add: $0101 + 1001 = 1110$ (which is -2 in signed decimal).
*   **Z (Zero):** Result $\neq 0$ $\rightarrow$ $Z=0$.
*   **S (Sign):** MSB is 1 $\rightarrow$ $S=1$ (Negative).
*   **C (Carry):** No carry out from MSB $\rightarrow$ $C=0$ (Borrow occurred).  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): The implementation of multiplication in hardware is much faster than software emulation.**  
**Reason (R): Hardware multipliers (like Booth's Algorithm circuits) perform shift-and-add operations in parallel or pipelined stages.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
Software multiplication involves a loop executing `ADD` and `SHIFT` instructions repeatedly, taking many clock cycles. A hardware multiplier (combinational or array multiplier) implements this logic in silicon gates, allowing the product to be calculated in just one or a few clock cycles (R explains A) [web:265].  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 10 MCQs](Chapter_10_Addressing_Modes.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 12 MCQs ➡️](Chapter_12_Control_Unit.md)

</div>
