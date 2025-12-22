# Chapter 14: Input/Output Devices - MCQs

## Level 1: Basic / Conceptual

**Q1. Which of the following is NOT a function of an I/O Interface?**

A. Data buffering (speed matching).  
B. Data format conversion (serial to parallel).  
C. Executing arithmetic operations on data.  
D. Handling control signals from the CPU.

**Correct Answer:** C  
**Explanation:**  
The **I/O Interface** acts as a bridge between the CPU and peripherals. It handles speed mismatch (buffering), signal conversion (logic levels), and data format changes. It does *not* perform arithmetic processing; that is the job of the ALU [web:315].  
**Difficulty Level:** Easy

---

**Q2. Devices such as keyboards, mice, and printers are collectively referred to as:**

A. Registers  
B. Peripherals  
C. Control Units  
D. Logic Gates

**Correct Answer:** B  
**Explanation:**  
**Peripherals** are external devices connected to the computer to provide input, output, or storage capabilities. They "surround" the core processing unit [web:319][web:321].  
**Difficulty Level:** Easy

---

**Q3. In "Memory-Mapped I/O", how does the CPU distinguish between a memory address and an I/O address?**

A. By using a separate control line (IO/M).  
B. By using a different bus for I/O.  
C. It does not distinguish; both share the same address space.  
D. By checking the device ID.

**Correct Answer:** C  
**Explanation:**  
In **Memory-Mapped I/O**, I/O ports are assigned specific addresses within the main memory address space. The CPU uses standard memory instructions (like `MOV` or `LOAD`) to access them, treating them exactly like RAM locations [web:80][web:83].  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. Which of the following is a primary advantage of "Isolated I/O" (I/O Mapped I/O)?**

A. It allows the use of complex addressing modes for I/O.  
B. It saves memory address space for actual RAM.  
C. It simplifies the software driver code.  
D. It eliminates the need for an I/O interface.

**Correct Answer:** B  
**Explanation:**  
**Isolated I/O** uses a separate address space for I/O ports (accessed via special `IN`/`OUT` instructions). This ensures that the full range of memory addresses is available for system RAM, which is crucial in systems with limited address bits [web:83][web:317].  
**Difficulty Level:** Medium

---

**Q5. In a computer using Memory-Mapped I/O, if the address bus is 16-bits wide and 4 KB of address space is reserved for I/O, how much memory is available for RAM?**

A. 64 KB  
B. 60 KB  
C. 32 KB  
D. 68 KB

**Correct Answer:** B  
**Explanation:**  
*   Total Address Space = $2^{16} = 65,536$ bytes = 64 KB.
*   Reserved for I/O = 4 KB.
*   Available for RAM = $64 \text{ KB} - 4 \text{ KB} = 60 \text{ KB}$.  
**Difficulty Level:** Medium

---

**Q6. Match the component to its role:**

| Component | Role |
| :--- | :--- |
| 1. Control Register | P. Holds the data being sent to the device |
| 2. Status Register | Q. Reports errors or readiness (Busy/Ready) |
| 3. Data Out Register | R. Receives commands (Start, Stop, Reset) |

A. 1-P, 2-Q, 3-R  
B. 1-R, 2-Q, 3-P  
C. 1-Q, 2-R, 3-P  
D. 1-R, 2-P, 3-Q

**Correct Answer:** B  
**Explanation:**  
*   **Control Register:** CPU writes commands here to control the device (R).
*   **Status Register:** CPU reads this to check if the device is ready or has an error (Q).
*   **Data Out Register:** CPU writes the actual data to be output here (P) [web:315].  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: Memory-Mapped I/O requires fewer CPU instructions in the instruction set than Isolated I/O.**  
**Statement II: Memory-Mapped I/O can utilize all memory-reference instructions (like AND, OR, ADD) on I/O ports.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
Because Memory-Mapped I/O treats ports as memory locations, the CPU doesn't need specialized `IN` and `OUT` opcodes. It reuses the existing `LOAD`, `STORE`, and arithmetic logic instructions for I/O, effectively reducing the size/complexity of the instruction set (I is true because of II) [web:83][web:323].  
**Difficulty Level:** Hard

---

**Q8. Why is "Buffering" essential in an I/O interface connecting a keyboard to a CPU?**

A. Because the keyboard generates analog signals.  
B. Because the CPU is much faster than the keyboard and would miss keystrokes without a holding buffer.  
C. Because the keyboard uses a higher voltage than the CPU.  
D. Because the keyboard is an output device.

**Correct Answer:** B  
**Explanation:**  
A human types at ~10 characters/second, while a CPU executes millions of instructions/second. Without a **Buffer** (register) in the interface to hold the keystroke code until the CPU reads it, the data might be lost or the CPU would have to synchronize dangerously slow [web:314].  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): Isolated I/O is faster than Memory-Mapped I/O for data transfer.**  
**Reason (R): Isolated I/O uses a separate, dedicated bus for I/O operations, avoiding contention with memory access.**

A. Both A and R are true.  
B. Both A and R are false.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** B  
**Explanation:**  
*   **Assertion is False:** Isolated I/O is not inherently faster; in fact, the specialized instructions might take longer than simple memory moves.
*   **Reason is False:** Isolated I/O typically shares the *same* physical data and address buses as memory; it just uses a different *control signal* (IO/M) to distinguish the address space. It rarely has a physically separate bus [web:323][web:80].  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 13 MCQs](Chapter_13_Memory_Organization.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 15 MCQs ➡️](Chapter_15_Interfaces_and_Ports.md)

</div>
