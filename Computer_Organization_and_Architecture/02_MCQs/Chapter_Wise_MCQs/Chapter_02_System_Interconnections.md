# Chapter 02: System Interconnections - MCQs

## Level 1: Basic / Conceptual

**Q1. A system structure where all functional units (Processor, Memory, I/O) are connected to a single common communication pathway is called:**

A. Star Architecture  
B. Point-to-Point Architecture  
C. Single Bus Structure  
D. Mesh Architecture

**Correct Answer:** C  
**Explanation:**  
In a single bus structure, all units share a common set of wires (bus) to communicate. Only one transfer can happen at a time, making it simple but creating a potential bottleneck.  
**Difficulty Level:** Easy

---

**Q2. Which of the following buses is typically "Bidirectional"?**

A. Address Bus  
B. Data Bus  
C. Control Bus  
D. Interrupt Line

**Correct Answer:** B  
**Explanation:**  
The Data Bus carries information to and from the processor (Read and Write operations), so it must be bidirectional. The Address bus is unidirectional (Processor → Memory), and Control lines are mixed but typically originate from the CPU.  
**Difficulty Level:** Easy

---

**Q3. In a computer system, the "Address Bus" determines:**

A. The speed of data transfer  
B. The type of instructions available  
C. The maximum memory capacity the system can address  
D. The number of I/O devices supported

**Correct Answer:** C  
**Explanation:**  
The width of the address bus determines the number of unique memory locations the CPU can address. If the bus is $N$ bits wide, the addressable memory is $2^N$ locations.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. What is the primary disadvantage of using a Single Bus Structure for high-performance computers?**

A. High cost of implementation due to excessive wiring.  
B. Difficulty in adding new peripherals.  
C. Limited propagation delay between devices.  
D. Bus contention reduces overall system throughput.

**Correct Answer:** D  
**Explanation:**  
Since all devices share one path, the CPU must wait if an I/O device is using the bus (and vice versa). This contention creates a bottleneck, severely limiting the throughput compared to multi-bus systems.  
**Difficulty Level:** Medium

---

**Q5. In the context of Bus Arbitration, which method connects all devices in a serial fashion where the grant signal propagates from one device to the next?**

A. Independent Request  
B. Polling  
C. Daisy Chaining  
D. Direct Memory Access

**Correct Answer:** C  
**Explanation:**  
Daisy Chaining uses a serial connection for the Bus Grant signal. The signal passes through each device; if a device needs the bus, it blocks the signal; otherwise, it passes it to the next device. Priority is determined by physical proximity to the arbiter.  
**Difficulty Level:** Medium

---

**Q6. Which Bus Arbitration scheme is generally considered the fastest because it allows the arbiter to identify the requester immediately?**

A. Daisy Chaining  
B. Distributed Arbitration  
C. Polling  
D. Independent Request

**Correct Answer:** D  
**Explanation:**  
In Independent Request, each device has its own dedicated Request and Grant lines connected to the arbiter. The arbiter can instantly identify who is asking and grant access without the delay of polling or serial propagation.  
**Difficulty Level:** Medium

---

**Q7. Match the Bus Line to its correct characteristic:**

| Bus Type | Characteristic |
| :--- | :--- |
| 1. Address Bus | P. Carries command signals (Read/Write) |
| 2. Data Bus | Q. Unidirectional (CPU to Memory) |
| 3. Control Bus | R. Bidirectional (Shared bandwidth) |

A. 1-Q, 2-R, 3-P  
B. 1-R, 2-P, 3-Q  
C. 1-Q, 2-P, 3-R  
D. 1-P, 2-R, 3-Q

**Correct Answer:** A  
**Explanation:**  
*   **Address Bus:** Unidirectional (Q).
*   **Data Bus:** Bidirectional (R).
*   **Control Bus:** Carries timing and command signals (P).
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q8. Consider a system using "Polling" for bus arbitration. If the number of devices increases significantly, what is the most likely impact on system performance?**

A. The priority of the first device will increase.  
B. The reliability of the system will decrease due to wire failure.  
C. The overhead of polling will reduce the effective bus bandwidth.  
D. The cost of wiring will exceed that of Independent Request.

**Correct Answer:** C  
**Explanation:**  
In Polling, the arbiter must "ask" each device if it needs the bus. As the number of devices grows, the time spent polling (addressing each device) increases, introducing significant latency before a transfer can actually begin. This reduces the time available for actual data transfer.  
**Difficulty Level:** Hard

---

**Q9. Statement I: In a Multiple Bus Hierarchy, the "System Bus" is typically isolated from the "Expansion Bus" using a Bridge.**  
**Statement II: This isolation ensures that slow I/O devices do not affect the speed of CPU-Memory transactions.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
Modern architectures use a hierarchy. A Bridge (like the Northbridge/Southbridge) separates the high-speed CPU-Memory traffic (System Bus) from the slower I/O traffic (Expansion Bus/PCI). This prevents the CPU from waiting for slow peripherals, explaining the design choice.  
**Difficulty Level:** Hard

---

**Q10. Assertion (A): Daisy Chaining is the most reliable arbitration method.**  
**Reason (R): If one device in the chain fails, the bus grant signal can still reach the subsequent devices.**

A. Both A and R are true.  
B. Both A and R are false.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** B  
**Explanation:**  
Both statements are false. Daisy Chaining is the *least* reliable method because the grant signal is passed serially. If Device 1 fails (breaks the circuit), Device 2 and Device 3 will never receive the grant signal, causing a partial system failure.  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 01 MCQs](Chapter_01_Functional_Units.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 03 MCQs ➡️](Chapter_03_Buses_and_Bus_Architecture.md)

</div>
