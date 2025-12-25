# Chapter 04: Bus Arbitration - MCQs

## Level 1: Basic / Conceptual

**Q1. What is the definition of a "Bus Master" in a computer system?**

A. A device that constantly monitors the bus for errors.  
B. A device capable of initiating data transfers by gaining control of the bus.  
C. A software program that manages memory allocation.  
D. A passive device that only responds to read/write requests.

**Correct Answer:** B  
**Explanation:**  
A **Bus Master** is any device (like the CPU or DMA Controller) that can actively request control of the bus to initiate a transaction. Devices that only respond (like Memory) are called **Bus Slaves**.  
**Difficulty Level:** Easy

---

**Q2. Which signal line is commonly used by a device to indicate to the arbiter that it needs to use the bus?**

A. Bus Grant (BG)  
B. Bus Busy (BB)  
C. Bus Request (BR)  
D. Address Latch Enable (ALE)

**Correct Answer:** C  
**Explanation:**  
The **Bus Request (BR)** line is asserted by a master to ask for ownership. The arbiter replies with **Bus Grant (BG)**. The **Bus Busy (BB)** line indicates the bus is currently in use.  
**Difficulty Level:** Easy

---

**Q3. Bus arbitration is primarily required to:**

A. Prevent multiple masters from driving the bus simultaneously.  
B. Increase the clock speed of the bus.  
C. Convert parallel data to serial data.  
D. Check for parity errors in transmission.

**Correct Answer:** A  
**Explanation:**  
If two devices try to put data on the shared bus lines at the same time, it causes a short circuit or data corruption (collision). **Arbitration** ensures only one master controls the bus at any given instant.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. In the "Daisy Chaining" method of bus arbitration, how is the priority of a device determined?**

A. By a priority code sent to the arbiter.  
B. By the order in which the device is connected physically to the Bus Grant line.  
C. By the amount of data the device needs to transfer.  
D. By a random selection process.

**Correct Answer:** B  
**Explanation:**  
In Daisy Chaining, the Bus Grant signal passes serially from the arbiter to Device 1, then Device 2, and so on. The device closest to the arbiter (Device 1) checks the signal first; if it wants the bus, it blocks the signal. Thus, proximity determines priority.  
**Difficulty Level:** Medium

---

**Q5. Which of the following is a significant disadvantage of the Daisy Chaining arbitration method?**

A. It requires a large number of control lines.  
B. It is very expensive to implement.  
C. It is susceptible to failure if a single device in the chain breaks.  
D. It uses a complex software algorithm.

**Correct Answer:** C  
**Explanation:**  
Since the grant signal is propagated serially through each device's interface, if one device fails (open circuit), the signal cannot reach any device further down the chain, causing a partial system failure.  
**Difficulty Level:** Medium

---

**Q6. In the "Independent Request" arbitration scheme:**

A. All devices share a single Bus Request line.  
B. Each device has a dedicated pair of Request and Grant lines connected to the arbiter.  
C. The arbiter polls each device sequentially.  
D. Devices contend for the bus using collision detection.

**Correct Answer:** B  
**Explanation:**  
**Independent Request** is a parallel scheme where every master has its own private line to the arbiter. This allows the arbiter to see all requests simultaneously and use a flexible algorithm to decide who goes next.  
**Difficulty Level:** Medium

---

**Q7. Match the Arbitration Method to its key feature:**

| Method | Feature |
| :--- | :--- |
| 1. Polling | P. Grant signal passes serially |
| 2. Daisy Chaining | Q. Separate Request/Grant lines for each device |
| 3. Independent Request | R. Arbiter addresses each device sequentially |

A. 1-P, 2-Q, 3-R  
B. 1-R, 2-P, 3-Q  
C. 1-Q, 2-R, 3-P  
D. 1-R, 2-Q, 3-P

**Correct Answer:** B  
**Explanation:**  
*   **Polling:** Arbiter "asks" devices one by one using address lines (R).
*   **Daisy Chaining:** Serial propagation of grant signal (P).
*   **Independent Request:** Dedicated parallel lines for fast response (Q).
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q8. Why is the "Polling" method considered robust against device failure compared to Daisy Chaining?**

A. Because it uses wireless signals.  
B. Because the failure of one device does not break the communication path to others.  
C. Because it allows multiple devices to transmit simultaneously.  
D. Because it uses optical fibers.

**Correct Answer:** B  
**Explanation:**  
In Polling, the arbiter addresses devices via address lines. If Device 2 is dead and doesn't respond, the arbiter simply times out or moves the counter to Device 3. The path to Device 3 does not go *through* Device 2, unlike in Daisy Chaining.  
**Difficulty Level:** Hard

---

**Q9. Statement I: Distributed Arbitration does not require a central bus controller.**  
**Statement II: In Distributed Arbitration, devices detect collisions or use a self-selection mechanism to determine the winner.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
Distributed arbitration eliminates the central "boss" (Arbiter). Instead, all devices participate in a selection phase (often by asserting an ID on the bus). The device with the highest ID (or priority logic) wins. This decentralized logic explains *how* it functions without a central controller.  
**Difficulty Level:** Hard

---

**Q10. Assertion (A): The Independent Request scheme is faster than the Polling scheme.**  
**Reason (R): In Independent Request, the arbiter knows immediately which devices are requesting the bus without needing to step through a counter.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
Polling incurs a delay because the arbiter must sequence through device addresses (1, 2, 3...). Independent Request lines allow the arbiter to see "Device 5 wants the bus" instantly in hardware logic, minimizing the arbitration delay (latency).  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 03 MCQs](Chapter_03_Buses_and_Bus_Architecture.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 05 MCQs ➡️](Chapter_05_Register_and_Bus_Transfer.md)

</div>
