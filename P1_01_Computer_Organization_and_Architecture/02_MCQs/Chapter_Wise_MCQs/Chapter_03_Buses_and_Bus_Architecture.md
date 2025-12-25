# Chapter 03: Buses and Bus Architecture - MCQs

## Level 1: Basic / Conceptual

**Q1. In a standard computer bus system, which of the following lines is typically unidirectional?**

A. Data Bus  
B. Control Bus  
C. Address Bus  
D. Expansion Bus

**Correct Answer:** C  
**Explanation:**  
The **Address Bus** carries memory addresses from the CPU to the Memory/IO devices. Since the CPU is the only unit that generates addresses to select locations, this bus is unidirectional (CPU → System). Data and Control buses are often bidirectional.  
**Difficulty Level:** Easy

---

**Q2. The width of the Data Bus directly determines:**

A. The maximum memory capacity of the system.  
B. The processing speed (word size) of the system.  
C. The number of I/O devices that can be connected.  
D. The priority of interrupts.

**Correct Answer:** B  
**Explanation:**  
The **Data Bus width** (e.g., 32-bit, 64-bit) defines how much data can be moved in a single clock cycle. This correlates with the processor's "Word Size" and directly impacts system performance and throughput.  
**Difficulty Level:** Easy

---

**Q3. What is the primary function of a "Bridge" in a multiple bus architecture?**

A. To generate clock signals for asynchronous buses.  
B. To store data temporarily during power failure.  
C. To connect and isolate two buses with different speeds.  
D. To arbitrate between multiple processors.

**Correct Answer:** C  
**Explanation:**  
A **Bridge** connects two different buses (e.g., the high-speed System Bus and the lower-speed Peripheral Bus). It buffers data and handles the speed mismatch, ensuring fast components aren't slowed down by slow ones.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. If a computer has a 32-bit Address Bus and a 16-bit Data Bus, what is the maximum addressable memory capacity?**

A. 64 KB  
B. 16 MB  
C. 4 GB  
D. 16 GB

**Correct Answer:** C  
**Explanation:**  
The addressable memory space is determined **only** by the width of the Address Bus.
Formula: $Capacity = 2^{\text{Address Bus Width}}$.
Calculation: $2^{32} \text{ locations} = 4 \text{ Giga Locations} = 4 \text{ GB}$ (assuming byte addressability). The Data Bus width affects speed, not capacity.  
**Difficulty Level:** Medium

---

**Q5. Which of the following best describes "Multiplexed Bus" architecture?**

A. Using separate physical wires for Address and Data.  
B. Using the same physical lines to carry Address and Data at different times.  
C. Using multiple processors to drive a single bus.  
D. Using wireless signals for bus communication.

**Correct Answer:** B  
**Explanation:**  
**Multiplexing** reduces the total number of pins/wires required on a chip. The same set of lines (e.g., AD0-AD15) carries the Address first (during $T_1$), and then carries Data (during $T_2$). A control signal (like ALE - Address Latch Enable) distinguishes between them.  
**Difficulty Level:** Medium

---

**Q6. Match the Bus Timing protocol to its characteristic:**

| Protocol | Characteristic |
| :--- | :--- |
| 1. Synchronous Bus | P. Uses "Handshake" signals (Ready/Ack) |
| 2. Asynchronous Bus | Q. Events occur at fixed clock intervals |
| 3. Isochronous Bus | R. Guaranteed bandwidth with time constraints |

A. 1-P, 2-Q, 3-R  
B. 1-Q, 2-P, 3-R  
C. 1-R, 2-Q, 3-P  
D. 1-Q, 2-R, 3-P

**Correct Answer:** B  
**Explanation:**  
*   **Synchronous:** Driven by a common clock; events happen at fixed ticks (Q).
*   **Asynchronous:** No shared clock; relies on Handshaking signals (Ready/Wait) to coordinate timing (P).
*   **Isochronous:** Used for streaming (Video/Audio); guarantees data arrives within a specific time window (R).
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: An Asynchronous Bus is generally slower than a Synchronous Bus of the same width.**  
**Statement II: Asynchronous buses require a "Handshake" protocol for every data transfer, introducing overhead.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
Synchronous buses assume the data is valid on the clock edge, requiring no verification. Asynchronous buses must wait for a "Data Ready" signal and send back an "Acknowledge" signal for *every* transfer. This back-and-forth handshaking adds propagation delay, making it inherently slower but more flexible.  
**Difficulty Level:** Hard

---

**Q8. Why is a Multiple Bus Hierarchy (System Bus + Mezzanine Bus + I/O Bus) preferred over a Single Bus structure in modern PC architecture?**

A. To reduce the total power consumption of the chipset.  
B. To isolate high-speed CPU-Memory traffic from slow I/O traffic.  
C. To allow the CPU to access I/O devices without using an address bus.  
D. To eliminate the need for Bus Arbitration.

**Correct Answer:** B  
**Explanation:**  
In a single bus, a slow Printer could block the CPU from reading Memory. In a hierarchy, the CPU and Memory talk on a fast internal bus (Front Side Bus/QPI), while peripherals sit on a slower expansion bus (PCI/USB). The CPU only interacts with the slow bus when necessary, preserving overall system throughput.  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): The address bus is typically wider than the data bus in general-purpose computers.**  
**Reason (R): The number of memory locations is usually much larger than the number of bits stored in a single location.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
A typical system might have 4GB ($2^{32}$) locations, requiring a 32-bit Address Bus. However, each location holds only 1 byte (8 bits) or 1 word (32/64 bits). Since $N$ (Address bits) scales logarithmically with Capacity, while Data width is fixed by architecture, Address buses are often sufficient to cover the huge capacity (R explains A).  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 02 MCQs](Chapter_02_System_Interconnections.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 04 MCQs ➡️](Chapter_04_Bus_Arbitration.md)

</div>
