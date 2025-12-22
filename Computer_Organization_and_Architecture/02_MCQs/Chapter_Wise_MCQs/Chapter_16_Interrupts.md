# Chapter 16: Interrupts - MCQs

## Level 1: Basic / Conceptual

**Q1. An interrupt that can be temporarily ignored or disabled by the processor is known as:**

A. Non-Maskable Interrupt (NMI)  
B. Vectored Interrupt  
C. Maskable Interrupt  
D. Software Interrupt

**Correct Answer:** C  
**Explanation:**  
**Maskable Interrupts** can be disabled (masked) by setting a bit in the processor's status register. The CPU can choose to ignore them while executing critical tasks. **Non-Maskable Interrupts (NMI)** cannot be ignored (e.g., power failure) [web:340][web:348].  
**Difficulty Level:** Easy

---

**Q2. What is a "Vectored Interrupt"?**

A. An interrupt where the CPU must poll all devices to find the source.  
B. An interrupt where the device provides the memory address (vector) of the service routine.  
C. An interrupt caused by a mathematical error (like divide by zero).  
D. An interrupt that uses a daisy chain connection.

**Correct Answer:** B  
**Explanation:**  
In a **Vectored Interrupt**, the interrupting device sends a specific code (vector) or address directly to the CPU. The CPU uses this vector to jump immediately to the correct Interrupt Service Routine (ISR) without polling [web:344][web:356].  
**Difficulty Level:** Easy

---

**Q3. Upon receiving an interrupt, the CPU must first:**

A. Execute the ISR immediately.  
B. Save the current state (PC and PSW) to the stack.  
C. Reset the peripheral device.  
D. Clear all memory.

**Correct Answer:** B  
**Explanation:**  
To resume the original program correctly after handling the interrupt, the CPU must save the "Context" (Program Counter and Status Flags) onto the Stack before jumping to the ISR [web:345][web:347].  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. In the "Daisy Chaining" priority method, which device has the highest priority?**

A. The device physically closest to the CPU.  
B. The device physically farthest from the CPU.  
C. The device with the highest ID number.  
D. The device that requests the interrupt first.

**Correct Answer:** A  
**Explanation:**  
The **Daisy Chain** passes the "Interrupt Acknowledge" (Grant) signal serially from the CPU. The first device in the chain gets the signal first; if it has a pending request, it "eats" the signal (blocks it). Therefore, the device closest to the CPU has the highest priority [web:346][web:355].  
**Difficulty Level:** Medium

---

**Q5. A "Priority Encoder" is used in which type of interrupt arbitration scheme?**

A. Daisy Chaining  
B. Parallel Priority Interrupt  
C. Polling  
D. Software Polling

**Correct Answer:** B  
**Explanation:**  
In **Parallel Priority** arbitration, individual request lines from all devices are fed into a hardware **Priority Encoder**. The encoder outputs the binary vector of the highest priority active request, allowing the CPU to identify the source immediately [web:346][web:355].  
**Difficulty Level:** Medium

---

**Q6. Match the term to its definition:**

| Term | Definition |
| :--- | :--- |
| 1. ISR | P. CPU asks each device "Did you interrupt?" |
| 2. Polling | Q. Code executed to handle an interrupt |
| 3. NMI | R. Interrupt that cannot be disabled |

A. 1-Q, 2-P, 3-R  
B. 1-P, 2-Q, 3-R  
C. 1-R, 2-P, 3-Q  
D. 1-Q, 2-R, 3-P

**Correct Answer:** A  
**Explanation:**  
*   **ISR (Interrupt Service Routine):** The handler code (Q).
*   **Polling:** The software method of checking devices sequentially (P).
*   **NMI (Non-Maskable Interrupt):** Critical interrupt (R).
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: Polling is slower than Vectored Interrupts for handling many devices.**  
**Statement II: In Polling, the CPU must execute instructions to check the status of every device in sequence.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
Vectored interrupts jump directly to the handler. Polling requires the CPU to run a loop checking Device 1, then Device 2, etc. If the interrupting device is #50 in the list, the CPU wastes time checking the first 49. This software overhead makes it slower (II explains I) [web:344][web:349].  
**Difficulty Level:** Hard

---

**Q8. What happens if a higher priority interrupt occurs while the CPU is currently servicing a lower priority interrupt?**

A. The higher priority interrupt is ignored until the ISR completes.  
B. The system crashes.  
C. The CPU pauses the current ISR (saves state again) and nests the higher priority interrupt.  
D. The higher priority interrupt is placed in a queue.

**Correct Answer:** C  
**Explanation:**  
This is called **Interrupt Nesting**. If interrupts are enabled within the ISR (and the hardware supports priority), a critical event can interrupt a non-critical handler. The CPU pushes the current ISR's context to the stack and handles the new, urgent one [web:135].  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): The Return from Interrupt (RTI/IRET) instruction is different from a standard subroutine Return (RET).**  
**Reason (R): RTI pops both the Program Counter and the Status Register (Flags) from the stack, whereas RET usually pops only the Program Counter.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
When an interrupt occurs, the hardware automatically pushes flags (PSW) to preserve the processor status (Zero, Carry, etc.) because the ISR might change them. A standard function call (`CALL`) assumes the software will manage flags if needed. Therefore, `RTI` must restore the full hardware context (R explains A) [web:347][web:351].  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 15 MCQs](Chapter_15_Interfaces_and_Ports.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 17 MCQs ➡️](Chapter_17_Exceptions.md)

</div>
