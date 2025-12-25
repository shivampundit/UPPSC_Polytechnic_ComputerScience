# Chapter 06: Memory Transfer - MCQs

## Level 1: Basic / Conceptual

**Q1. In Register Transfer Language (RTL), which of the following expressions correctly represents a Memory Read operation?**

A. `M[AR] ← R1`  
B. `R1 ← M[AR]`  
C. `AR ← M[R1]`  
D. `M[R1] ← AR`

**Correct Answer:** B  
**Explanation:**  
*   `M[AR]` denotes the memory word located at the address held in the Address Register (AR).
*   The arrow `←` points to the destination.
*   Therefore, `R1 ← M[AR]` means "Read the data from Memory at address AR and store it in Register R1" (Memory Read).  
**Difficulty Level:** Easy

---

**Q2. Which register is specifically used to hold the **Address** of the memory location to be accessed?**

A. Memory Data Register (MDR)  
B. Program Counter (PC)  
C. Memory Address Register (MAR)  
D. Instruction Register (IR)

**Correct Answer:** C  
**Explanation:**  
The **MAR** (Memory Address Register) acts as the interface between the CPU and the Address Bus. It holds the address of the target memory cell for both Read and Write operations.  
**Difficulty Level:** Easy

---

**Q3. The time elapsed between the initiation of a memory operation (Read signal) and the availability of data is known as:**

A. Memory Cycle Time  
B. Memory Access Time  
C. Seek Time  
D. Latency

**Correct Answer:** B  
**Explanation:**  
**Memory Access Time** is the delay from the moment the CPU sends the address/read signal until the data is valid on the bus. **Cycle Time** is the minimum time between two *successive* memory operations (usually Access Time + Recovery Time).  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. To perform a Memory Write operation (`M[AR] ← R1`), which sequence of events is correct?**

A. Place Address in MAR → Assert Read → Place Data in MDR → Wait.  
B. Place Data in MDR → Place Address in MAR → Assert Write Signal.  
C. Assert Write Signal → Place Address in MAR → Place Data in MDR.  
D. Place Address in MAR → Assert Write → Read Data from MDR.

**Correct Answer:** B  
**Explanation:**  
For a Write operation, the memory needs two things stable before the `Write` pulse arrives:
1.  **Where** to write (Address in MAR).
2.  **What** to write (Data in MDR).
Once both are placed on the respective buses, the Write control signal is asserted to latch the data into the memory cell.  
**Difficulty Level:** Medium

---

**Q5. Why is the Memory Data Register (MDR) often bidirectional?**

A. Because it connects to the bidirectional Data Bus.  
B. Because it connects to the Address Bus.  
C. Because it needs to increment and decrement values.  
D. Because it stores both instructions and addresses simultaneously.

**Correct Answer:** A  
**Explanation:**  
The **MDR** must handle data flowing in two directions:
1.  **Read:** Memory → Data Bus → MDR → CPU.
2.  **Write:** CPU → MDR → Data Bus → Memory.
Thus, it requires bidirectional buffers to interface with the system data bus.  
**Difficulty Level:** Medium

---

**Q6. Match the RTL symbol to its description:**

| Symbol | Description |
| :--- | :--- |
| 1. `M` | P. Represents a specific memory word |
| 2. `[ ]` | Q. Represents the Memory Unit (array) |
| 3. `M[PC]` | R. Specifies the address/index |

A. 1-Q, 2-R, 3-P  
B. 1-P, 2-Q, 3-R  
C. 1-R, 2-P, 3-Q  
D. 1-Q, 2-P, 3-R

**Correct Answer:** A  
**Explanation:**  
*   `M` generally stands for the Memory Unit (Q).
*   `[ ]` brackets enclose the address (Index) (R).
*   `M[PC]` specifies the *content* of the memory word at the address in PC (P).
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: Memory Access Time is always shorter than Memory Cycle Time.**  
**Statement II: Memory Cycle Time includes Access Time plus a recovery period required for the memory electronics to stabilize.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
After a read/write operation, internal lines (like bit lines in DRAM) need to be pre-charged or refreshed before the next access can begin. This "Recovery Time" is added to the "Access Time". Therefore, $Cycle Time = Access Time + Recovery Time$, making Cycle Time longer.  
**Difficulty Level:** Hard

---

**Q8. Consider a system where the Address Bus is 16-bit and Data Bus is 8-bit. Which of the following operations is valid in a single memory cycle?**

A. `M[R1] ← R2` where R2 is 16-bit.  
B. `M[R1] ← R2` where R1 is 32-bit (holding a 16-bit value) and R2 is 8-bit.  
C. `R1 ← M[R2]` where M[R2] returns 16 bits.  
D. `M[R1] ← M[R2]` (Direct Memory-to-Memory transfer).

**Correct Answer:** B  
**Explanation:**  
*   The Data Bus is 8-bit, so we can only transfer 8 bits (1 byte) at a time. Option A requires 16 bits (2 cycles).
*   Option D is invalid because standard Von Neumann architecture cannot transfer data directly from Memory to Memory; it must go through a CPU register (`M → R, R → M`).
*   Option B is valid: R1 provides the address (16-bit value fits in bus), and R2 provides 8-bit data.  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): The CPU cannot access the memory directly; it must go through the MAR and MDR.**  
**Reason (R): The memory unit is an independent hardware component that requires stable address and data inputs on its pins, which are provided by these holding registers.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
The internal clock of the CPU is much faster than the Memory. If the CPU placed an address on the bus directly from an internal dynamic register, it might change before the memory has time to latch it. MAR and MDR act as **buffers/latches** that hold the signals stable for the duration of the memory cycle (R explains A).  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 05 MCQs](Chapter_05_Register_and_Bus_Transfer.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 07 MCQs ➡️](Chapter_07_Processor_Organization.md)

</div>
