# Chapter 18: Modes of Data Transfer - MCQs

## Level 1: Basic / Conceptual

**Q1. In which mode of data transfer can information be transmitted in both directions, but only in one direction at a time?**

A. Simplex  
B. Half-Duplex  
C. Full-Duplex  
D. Multiplex

**Correct Answer:** B  
**Explanation:**  
In **Half-Duplex** mode, both stations can transmit and receive, but not simultaneously (e.g., Walkie-Talkies). **Simplex** is one-way only (e.g., Keyboard to CPU), and **Full-Duplex** is simultaneous two-way (e.g., Telephone) [web:113][web:371].  
**Difficulty Level:** Easy

---

**Q2. Which transmission mode sends multiple bits of data simultaneously over separate lines?**

A. Serial Transmission  
B. Parallel Transmission  
C. Asynchronous Transmission  
D. Isochronous Transmission

**Correct Answer:** B  
**Explanation:**  
**Parallel Transmission** uses a group of wires (e.g., 8 or 32) to send an entire byte or word at one clock tick. It is faster for short distances but expensive due to cabling [web:334][web:373].  
**Difficulty Level:** Easy

---

**Q3. Isochronous data transfer is best suited for which type of application?**

A. Transferring text files.  
B. Sending emails.  
C. Real-time audio/video streaming.  
D. Downloading static images.

**Correct Answer:** C  
**Explanation:**  
**Isochronous** transfer guarantees data arrives at a steady rate with fixed latency, which is critical for time-sensitive data like video or voice where gaps/jitter would cause glitches. It prioritizes timing over absolute data integrity (no retries) [web:375][web:381].  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. "Crosstalk" and "Skew" are significant problems primarily in:**

A. Serial Transmission over fiber optics.  
B. Parallel Transmission over long cables.  
C. Wireless Transmission.  
D. Satellite Communication.

**Correct Answer:** B  
**Explanation:**  
*   **Skew:** In parallel cables, different bits travel at slightly different speeds, arriving at different times.
*   **Crosstalk:** Electrical interference between adjacent wires affects signal quality.
These issues limit the length and speed of parallel cables (like old Printer ports) compared to modern serial links (like USB) [web:377][web:380].  
**Difficulty Level:** Medium

---

**Q5. In Asynchronous Serial Transmission, synchronization is achieved by:**

A. A common clock wire shared by sender and receiver.  
B. Framing bits (Start and Stop bits) surrounding each character.  
C. Sending a "synch" packet every second.  
D. Using Manchester encoding only.

**Correct Answer:** B  
**Explanation:**  
Asynchronous transfer does not use a shared clock. Instead, each byte is preceded by a **Start Bit** (to wake up the receiver) and followed by **Stop Bits** (to mark the end), allowing the receiver to resynchronize for each character [web:334][web:373].  
**Difficulty Level:** Medium

---

**Q6. Match the technology to its Transfer Mode:**

| Technology | Transfer Mode |
| :--- | :--- |
| 1. Walkie-Talkie | P. Full-Duplex |
| 2. Telephone Network | Q. Simplex |
| 3. Television Broadcast | R. Half-Duplex |

A. 1-R, 2-P, 3-Q  
B. 1-P, 2-Q, 3-R  
C. 1-Q, 2-R, 3-P  
D. 1-R, 2-Q, 3-P

**Correct Answer:** A  
**Explanation:**  
*   **Walkie-Talkie:** Talk *or* Listen (Half-Duplex) (R).
*   **Telephone:** Talk *and* Listen simultaneously (Full-Duplex) (P).
*   **TV Broadcast:** Receiver only (Simplex) (Q) [web:113][web:372].  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: Modern high-speed interfaces (USB, SATA, PCIe) use Serial transmission rather than Parallel.**  
**Statement II: Serial transmission avoids clock skew and allows for much higher clock frequencies.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
Historically, Parallel was faster (sending 8 bits at once). However, Parallel suffers from **Skew** (bits arriving out of sync) which limits speed. Serial sends 1 bit at a time, eliminating skew. This allows the clock rate to be increased into the GHz range, making modern Serial (like PCIe) much faster than old Parallel busses (II explains I) [web:377][web:380].  
**Difficulty Level:** Hard

---

**Q8. Which condition must be met for "Synchronous" Data Transfer to work correctly?**

A. The sender and receiver must operate at exactly the same clock frequency and phase.  
B. The data must be sent in fixed-size blocks with Start/Stop bits.  
C. The receiver must send an Acknowledge after every bit.  
D. The cable must be fiber optic.

**Correct Answer:** A  
**Explanation:**  
In **Synchronous** transfer, the data stream is continuous without start/stop bits. To interpret the bits correctly, the receiver's clock must be perfectly locked to the sender's clock (often via a dedicated clock line or embedded clock signal) [web:334][web:373].  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): USB (Universal Serial Bus) uses a polling mechanism to manage bandwidth.**  
**Reason (R): This ensures that isochronous devices (like webcams) get guaranteed timeslots while preventing device conflicts.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
USB is a **host-controlled** bus. The host controller polls each device (asks if it has data) according to a schedule. This strict control prevents collisions and allows the host to reserve specific time slots (bandwidth) for isochronous transfers (audio/video), guaranteeing quality of service (R explains A) [web:378][web:384].  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 17 MCQs](Chapter_17_Exceptions.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 19 MCQs ➡️](Chapter_19_Synchronous_Communication.md)

</div>
