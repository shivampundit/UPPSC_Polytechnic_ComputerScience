# Chapter 15: Interfaces and Ports - MCQs

## Level 1: Basic / Conceptual

**Q1. In "Programmed I/O", who is responsible for checking the readiness of the peripheral device?**

A. The Device itself (Interrupt)  
B. The DMA Controller  
C. The CPU (Polling)  
D. The Memory Management Unit

**Correct Answer:** C  
**Explanation:**  
In **Programmed I/O**, the CPU stays in a busy-wait loop, repeatedly reading the device's status register to check the "Ready" bit. This is also called "Polling" and wastes CPU cycles [web:327].  
**Difficulty Level:** Easy

---

**Q2. Which mode of data transfer is the fastest for moving large blocks of data from disk to memory?**

A. Programmed I/O  
B. Interrupt-Driven I/O  
C. Direct Memory Access (DMA)  
D. Serial Transfer

**Correct Answer:** C  
**Explanation:**  
**DMA (Direct Memory Access)** allows a dedicated hardware controller to take over the system bus and transfer data directly between I/O and Memory without constant CPU intervention, achieving the highest throughput for bulk data [web:325][web:335].  
**Difficulty Level:** Easy

---

**Q3. The "Strobe Control" method of asynchronous data transfer uses:**

A. Two control lines (Request and Acknowledge).  
B. A single control line to indicate valid data.  
C. A common clock signal.  
D. Start and Stop bits.

**Correct Answer:** B  
**Explanation:**  
**Strobe Control** uses a single line (Strobe) sent by the source to tell the destination that the data on the bus is valid. It does not provide confirmation (Acknowledgment) back to the source [web:98][web:333].  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. In the "Cycle Stealing" mode of DMA:**

A. The DMA controller takes control of the bus for the entire block transfer.  
B. The DMA controller transfers one word at a time by forcing the CPU to pause for one bus cycle.  
C. The CPU and DMA controller access memory simultaneously.  
D. The DMA controller steals instructions from the CPU cache.

**Correct Answer:** B  
**Explanation:**  
In **Cycle Stealing**, the DMA controller "steals" a bus cycle from the CPU to transfer a single word of data. The CPU is paused only momentarily, allowing it to continue processing (mostly) while background transfer happens. In contrast, "Burst Mode" halts the CPU for the entire block duration [web:328][web:337].  
**Difficulty Level:** Medium

---

**Q5. What is the primary disadvantage of the "Strobe Control" method compared to "Handshaking"?**

A. It is slower.  
B. It requires more wires.  
C. There is no guarantee that the destination received the data.  
D. It is only suitable for synchronous transfer.

**Correct Answer:** C  
**Explanation:**  
Strobe is a "fire and forget" method. If the destination is busy and misses the strobe pulse, the data is lost, and the source never knows. **Handshaking** solves this with an "Acknowledge" signal [web:329][web:333].  
**Difficulty Level:** Medium

---

**Q6. Match the DMA Mode to its description:**

| DMA Mode | Description |
| :--- | :--- |
| 1. Burst Mode | P. DMA uses the bus only when CPU is not using it |
| 2. Cycle Stealing | Q. DMA locks the bus for the entire block transfer |
| 3. Transparent Mode | R. DMA transfers one word per request, pausing CPU |

A. 1-Q, 2-R, 3-P  
B. 1-P, 2-Q, 3-R  
C. 1-Q, 2-P, 3-R  
D. 1-R, 2-P, 3-Q

**Correct Answer:** A  
**Explanation:**  
*   **Burst Mode:** Transfers a whole block at once (High throughput, CPU blocked) (Q).
*   **Cycle Stealing:** Transfers one word at a time (CPU paused briefly) (R).
*   **Transparent Mode:** Transfers only when CPU is idle/not using the bus (Lowest impact, slowest) (P) [web:332][web:337].  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: Interrupt-driven I/O is more efficient than Programmed I/O for slow devices.**  
**Statement II: It eliminates the need for the CPU to constantly check the device status.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
Programmed I/O wastes CPU cycles in a "busy-wait" loop. Interrupts allow the CPU to execute other tasks and only attend to the device when it signals (interrupts) that it is ready. This removal of busy-waiting is the direct cause (explanation) of the efficiency gain (II explains I) [web:327][web:328].  
**Difficulty Level:** Hard

---

**Q8. A DMA controller transfers 32-bit words to memory with a cycle time of 100 ns. The CPU operates at 500 MHz. If the DMA uses "Cycle Stealing" to transfer 1000 words/sec, what is the impact on CPU performance?**

A. The CPU speed reduces by 50%.  
B. The CPU is halted for 1 ms every second.  
C. The impact is negligible (~0.005%).  
D. The CPU stops completely.

**Correct Answer:** C  
**Explanation:**  
*   CPU Cycles per second = $500 \times 10^6$.
*   DMA steals 1000 cycles per second (1 cycle per word).
*   Percentage lost = $\frac{1000}{500,000,000} \times 100 = 0.0002\%$.
*   This illustrates why DMA is efficient—the CPU barely notices the stolen cycles [web:331].  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): In the Handshaking protocol, the "Source" device must hold the data valid on the bus until it receives an acknowledgment.**  
**Reason (R): If the data is removed before acknowledgment, the destination device might read invalid or unstable data (glitches).**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
The essence of the handshake is confirmation. The Sequence is: Source puts Data $\rightarrow$ Asserts Valid $\rightarrow$ Destination reads $\rightarrow$ Asserts Ack $\rightarrow$ Source removes Data. If the Source removed data *before* the Ack, the Destination might latch garbage (R explains A) [web:329][web:333].  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 14 MCQs](Chapter_14_IO_Devices.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 16 MCQs ➡️](Chapter_16_Interrupts.md)

</div>
