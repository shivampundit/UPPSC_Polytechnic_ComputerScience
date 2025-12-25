# Chapter 05: Register and Bus Transfer - MCQs

## Level 1: Basic / Conceptual

**Q1. In Register Transfer Language (RTL), which symbol is used to denote the transfer of information?**

A. $\rightarrow$  
B. $\leftarrow$  
C. $=$  
D. $>>$

**Correct Answer:** B  
**Explanation:**  
The **Replacement Operator** ($\leftarrow$) denotes the transfer of information from a source to a destination. For example, `R2 ← R1` means "Copy the content of R1 into R2."  
**Difficulty Level:** Easy

---

**Q2. Which state of a Three-State Bus Buffer allows the output to be electrically disconnected from the bus?**

A. Logic 0  
B. Logic 1  
C. High Impedance (Hi-Z)  
D. Floating Low

**Correct Answer:** C  
**Explanation:**  
The **High Impedance (Hi-Z)** state acts like an open switch (infinite resistance), effectively disconnecting the device from the bus. This allows other devices to drive the bus without interference (short circuits).  
**Difficulty Level:** Easy

---

**Q3. A "Micro-operation" in computer architecture refers to:**

A. A complex program written in C++.  
B. An elementary operation performed on data stored in registers during one clock pulse.  
C. The transfer of data to a hard disk.  
D. The process of compiling code.

**Correct Answer:** B  
**Explanation:**  
Micro-operations are the most basic operations (Shift, Clear, Load, Add) executed by the processor on data stored in registers. A single machine instruction (like `ADD`) is made up of a sequence of these micro-operations.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. To construct a common bus system for 8 registers where each register has 16 bits, using Multiplexers, what size and quantity of MUXes are required?**

A. 8 Multiplexers of size 16x1  
B. 16 Multiplexers of size 8x1  
C. 16 Multiplexers of size 16x1  
D. 1 Multiplexer of size 8x1

**Correct Answer:** B  
**Explanation:**  
*   **Number of MUXes** = Number of bits in each register (Bus Width) = 16.  
*   **Size of MUX** = Number of registers (Sources) $\times$ 1 = 8x1.  
So, we need **16 MUXes**, each being **8x1** size.  
**Difficulty Level:** Medium

---

**Q5. Consider the RTL statement: `P: R2 ← R1`. When does this transfer occur?**

A. Whenever the contents of R1 change.  
B. Continuously as long as the system is powered.  
C. Only when the control signal P is equal to 1, coincident with the clock edge.  
D. Only when the register R2 is empty.

**Correct Answer:** C  
**Explanation:**  
This is a **Conditional Transfer**. The transfer `R2 ← R1` is executed only if the control condition `P` is true (logic 1) during the active clock edge. If `P=0`, no transfer takes place.  
**Difficulty Level:** Medium

---

**Q6. Which type of micro-operation is specifically useful for serial transfer of data?**

A. Arithmetic Micro-operations  
B. Logical Micro-operations  
C. Shift Micro-operations  
D. Transfer Micro-operations

**Correct Answer:** C  
**Explanation:**  
**Shift** micro-operations (Shift Left, Shift Right) move bits sequentially. By shifting bits out of a register one by one, data can be transmitted serially over a single wire.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. How many Three-State Buffers are required to construct a common bus for 4 registers of 8 bits each?**

A. 4  
B. 12  
C. 32  
D. 8

**Correct Answer:** C  
**Explanation:**  
Each bit of each register requires one tri-state buffer to connect to the bus line.
Calculation: 4 Registers $\times$ 8 Bits/Register = **32 Buffers**.
These are controlled by decoders to ensure only one register drives the 8-line bus at a time.  
**Difficulty Level:** Hard

---

**Q8. Statement I: An Arithmetic Shift Right is different from a Logical Shift Right.**  
**Statement II: An Arithmetic Shift Right preserves the sign bit, whereas a Logical Shift Right fills the MSB with zero.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
**Arithmetic Shift Right (ASR)** is used for signed numbers (dividing by 2). It replicates the sign bit (MSB) to preserve the number's sign (e.g., negative stays negative). **Logical Shift Right (LSR)** is for unsigned data and simply shifts in a 0. This distinction is crucial for correct arithmetic, explaining Statement I.  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): In a Common Bus System using Multiplexers, the MUX selection lines determine the source register.**  
**Reason (R): The MUX output is connected directly to the destination register's load input.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** C  
**Explanation:**  
*   **Assertion is True:** The Select lines ($S_0, S_1...$) of the MUX choose which register's data goes onto the bus.  
*   **Reason is False:** The MUX output goes to the **Bus**. The destination register is selected by its specific **Load** control signal, not by the MUX output connection.  
**Difficulty Level:** Hard

---

**Q10. Match the RTL notation to its meaning:**

| Notation | Meaning |
| :--- | :--- |
| 1. `R2 ← R1` | P. Exchange contents of R1 and R2 |
| 2. `R2 ← R2 + 1` | Q. Transfer content of R1 to R2 |
| 3. `R1 ← R2, R2 ← R1` | R. Increment R2 |

A. 1-Q, 2-R, 3-P  
B. 1-P, 2-Q, 3-R  
C. 1-Q, 2-P, 3-R  
D. 1-R, 2-Q, 3-P

**Correct Answer:** A  
**Explanation:**  
*   `R2 ← R1` is a Transfer (Q).
*   `R2 ← R2 + 1` is an Increment (R).
*   `R1 ← R2, R2 ← R1` (simultaneous) denotes a Swap/Exchange (P).
**Difficulty Level:** Medium
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 04 MCQs](Chapter_04_Bus_Arbitration.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 06 MCQs ➡️](Chapter_06_Memory_Transfer.md)

</div>
