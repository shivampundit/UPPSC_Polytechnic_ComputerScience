
***

### 2. `02_MCQs/Chapter_Wise_MCQs/Chapter_01_Functional_Units.md`

```markdown
# Chapter 01: Functional Units - MCQs

## Level 1: Basic / Conceptual

**Q1. The fundamental model of a computer system that stores both data and instructions in the same memory is known as:**

A. Harvard Architecture  
B. RISC Architecture  
C. Von Neumann Architecture  
D. Pipeline Architecture

**Correct Answer:** C  
**Explanation:**  
The Von Neumann Architecture is characterized by the "Stored Program Concept," where a single memory unit is used to store both program instructions and data. Harvard architecture uses physically separate memories for instructions and data.  
**Difficulty Level:** Easy

---

**Q2. Which of the following is NOT one of the five basic functional units of a computer system?**

A. Input Unit  
B. Output Unit  
C. Arithmetic and Logic Unit  
D. Operating System

**Correct Answer:** D  
**Explanation:**  
The five basic functional units are Input, Output, Memory, Arithmetic & Logic Unit (ALU), and Control Unit. The Operating System is software, not a hardware functional unit.  
**Difficulty Level:** Easy

---

**Q3. The combination of the Arithmetic Logic Unit (ALU) and the Control Unit (CU) is commonly referred to as the:**

A. Memory Unit  
B. Central Processing Unit (CPU)  
C. Input/Output Subsystem  
D. System Bus

**Correct Answer:** B  
**Explanation:**  
The CPU is composed of the ALU (which performs operations), the Control Unit (which coordinates operations), and Registers. These components work together to execute instructions.  
**Difficulty Level:** Easy

---

**Q4. The register that holds the address of the next instruction to be fetched from memory is called the:**

A. Instruction Register (IR)  
B. Program Counter (PC)  
C. Memory Address Register (MAR)  
D. Accumulator (AC)

**Correct Answer:** B  
**Explanation:**  
The Program Counter (PC) is a special register that tracks the execution sequence by holding the memory address of the *next* instruction to be executed. The IR holds the *current* instruction.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q5. In the context of functional units, what is the primary function of the Memory Address Register (MAR)?**

A. To store the data being written to memory  
B. To store the instruction currently being executed  
C. To hold the address of the memory location currently being accessed  
D. To decode the control signals for memory access

**Correct Answer:** C  
**Explanation:**  
The MAR holds the address of the specific memory location that the processor wants to read from or write to. It connects directly to the address bus. The data itself is held in the MDR (Memory Data Register).  
**Difficulty Level:** Medium

---

**Q6. Which functional unit is responsible for decoding instructions and generating the necessary timing signals for other units?**

A. Arithmetic Logic Unit  
B. Control Unit  
C. Memory Unit  
D. Input Unit

**Correct Answer:** B  
**Explanation:**  
The Control Unit (CU) fetches the instruction from memory, decodes it (interprets what needs to be done), and issues control signals (timing signals) to the ALU, Memory, and I/O to execute the operation.  
**Difficulty Level:** Medium

---

**Q7. Consider the flow of data in a standard computer organization. Which of the following statements is TRUE regarding the Input Unit?**

A. It sends data directly to the Output Unit bypassing the CPU.  
B. It converts external binary data into human-readable format.  
C. It stores long-term data like a hard disk.  
D. It accepts external information and converts it into a binary form usable by the memory and processor.

**Correct Answer:** D  
**Explanation:**  
The Input Unit acts as an interface between the outside world and the computer. Its job is to accept signals (keystrokes, audio, etc.) and convert them into digital binary data that the system can process. Option B describes the Output Unit.  
**Difficulty Level:** Medium

---

**Q8. Match the Register to its specific function:**

| Register | Function |
| :--- | :--- |
| 1. IR | P. Holds the data to be written to memory |
| 2. PC | Q. Holds the current instruction being executed |
| 3. MDR | R. Performs arithmetic calculations |
| 4. AC | S. Holds the address of the next instruction |

A. 1-Q, 2-S, 3-P, 4-R  
B. 1-S, 2-Q, 3-P, 4-R  
C. 1-Q, 2-P, 3-S, 4-R  
D. 1-R, 2-S, 3-P, 4-Q

**Correct Answer:** A  
**Explanation:**  
*   **IR (Instruction Register):** Holds the fetched instruction (Q).
*   **PC (Program Counter):** Holds the address of the next instruction (S).
*   **MDR (Memory Data Register):** Holds data moving in/out of memory (P).
*   **AC (Accumulator):** Often used implicitly by the ALU for arithmetic results (R).
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q9. The "Von Neumann Bottleneck" refers to a performance limitation caused by:**

A. The slow speed of the Arithmetic Logic Unit compared to the Control Unit.  
B. The limited number of Input/Output devices a system can support.  
C. The shared bus between the CPU and Memory for both data and instructions.  
D. The inability of the CPU to execute floating-point operations efficiently.

**Correct Answer:** C  
**Explanation:**  
In Von Neumann architecture, a single shared bus is used for both data and instructions. The CPU is much faster than the memory transfer rate. Consequently, the CPU spends a significant amount of time waiting for data/instructions to arrive from memory, creating a bottleneck.  
**Difficulty Level:** Hard

---

**Q10. Statement I: The ALU performs operations on data stored in the main memory directly.**  
**Statement II: Data must be loaded into processor registers before the ALU can operate on it.**

A. Both Statement I and Statement II are true.  
B. Both Statement I and Statement II are false.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** D  
**Explanation:**  
The ALU typically operates on data stored in high-speed internal processor registers (like the Accumulator or General Purpose Registers). It does not directly operate on data in the slow Main Memory. Data must first be transferred (loaded) from Memory to Registers.  
**Difficulty Level:** Hard

---

**Q11. Assertion (A): The Control Unit is often considered the "nervous system" of the computer.**  
**Reason (R): It performs the actual data processing and mathematical calculations required by the program.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** C  
**Explanation:**  
The Assertion is true: The Control Unit coordinates all units like a nervous system. The Reason is false: The Control Unit does *not* perform data processing or calculations; that is the function of the ALU. The CU only issues signals to tell the ALU to perform the calculation.  
**Difficulty Level:** Hard

---

**Q12. Which of the following accurately describes the interaction between the MAR and MDR during a memory "Read" operation?**

A. The CPU places the data in MDR, and the address in MAR, then asserts the Read signal.  
B. The CPU places the address in MAR, asserts the Read signal, and the memory places the data into MDR.  
C. The CPU places the address in MDR, asserts the Read signal, and memory places data into MAR.  
D. The Memory places the address in MAR and the data in MDR simultaneously.

**Correct Answer:** B  
**Explanation:**  
For a Read operation:
1. The CPU places the address of the desired location into the MAR.
2. The CPU issues a Read control signal.
3. The Memory responds by placing the data found at that address onto the data bus, which is then latched into the MDR.
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

⬅️ Previous: *None* | [🏠 Table of Contents](../README.md) | [Next: Chapter 02 MCQs ➡️](Chapter_02_System_Interconnections.md)

</div>
