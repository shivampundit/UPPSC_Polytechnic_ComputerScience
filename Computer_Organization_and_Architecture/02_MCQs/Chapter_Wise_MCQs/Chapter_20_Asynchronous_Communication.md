# Chapter 20: Asynchronous Communication - MCQs

## Level 1: Basic / Conceptual

**Q1. In Asynchronous Communication, which bit signals the beginning of a data frame?**

A. Stop Bit (Logic 1)  
B. Start Bit (Logic 0)  
C. Parity Bit  
D. Synch Character

**Correct Answer:** B  
**Explanation:**  
The idle state of an asynchronous line is usually Logic 1. When transmission begins, the transmitter pulls the line to **Logic 0** for one bit period. This "Start Bit" wakes up the receiver and synchronizes its internal clock for the incoming data byte [web:403][web:409].  
**Difficulty Level:** Easy

---

**Q2. What does "UART" stand for?**

A. Universal Asynchronous Receiver Transmitter  
B. Uniform Asynchronous Reception Transmission  
C. Universal Address Register Transfer  
D. Unique Asynchronous Remote Terminal

**Correct Answer:** A  
**Explanation:**  
**UART** (Universal Asynchronous Receiver Transmitter) is the physical hardware circuit (or IC) responsible for converting parallel data from the CPU into serial form (and vice versa) for asynchronous transmission [web:410][web:416].  
**Difficulty Level:** Easy

---

**Q3. If an asynchronous link uses "8N1" configuration, what does it mean?**

A. 8 Start bits, No data, 1 Stop bit.  
B. 8 Data bits, No Parity, 1 Stop bit.  
C. 8 Baud rate, Normal mode, 1 Start bit.  
D. 8 Stop bits, No Parity, 1 Data bit.

**Correct Answer:** B  
**Explanation:**  
**8N1** is a standard shorthand:
*   **8:** Data bits per character.
*   **N:** No Parity bit.
*   **1:** One Stop bit.
This is the most common setting for serial ports [web:412].  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. A "Framing Error" occurs in a UART receiver when:**

A. The Parity bit is incorrect.  
B. The Stop bit is read as Logic 0 instead of Logic 1.  
C. The FIFO buffer is full and new data arrives (Overrun).  
D. The cable is disconnected.

**Correct Answer:** B  
**Explanation:**  
After reading the data bits and parity, the receiver expects to see the line return to the idle state (Logic 1) during the **Stop Bit** time slot. If the line is Low (0) at that moment, it indicates that the receiver has lost synchronization with the frame boundaries, causing a **Framing Error** [web:414][web:419].  
**Difficulty Level:** Medium

---

**Q5. Calculate the efficiency of an asynchronous transmission sending 7-bit ASCII characters with 1 Start bit, 1 Parity bit, and 2 Stop bits.**

A. 70%  
B. 63.6%  
C. 80%  
D. 50%

**Correct Answer:** B  
**Explanation:**  
*   **Data Bits:** 7
*   **Overhead Bits:** 1 (Start) + 1 (Parity) + 2 (Stop) = 4 bits.
*   **Total Bits per Frame:** $7 + 4 = 11$ bits.
*   **Efficiency:** $\frac{\text{Useful Data}}{\text{Total Bits}} = \frac{7}{11} \approx 63.6\%$ [web:403].  
**Difficulty Level:** Medium

---

**Q6. Which signal line is used for hardware flow control (Handshaking) to stop the sender when the receiver's buffer is full?**

A. TXD (Transmit Data)  
B. RXD (Receive Data)  
C. RTS/CTS (Request to Send / Clear to Send)  
D. GND (Ground)

**Correct Answer:** C  
**Explanation:**  
**RTS/CTS** are handshake lines. When the receiver is ready, it asserts CTS. If its buffer fills up, it de-asserts CTS, telling the sender to pause transmission until space becomes available, preventing data loss (Overrun) [web:405].  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: The Baud Rate is always equal to the Bit Rate in asynchronous communication.**  
**Statement II: Baud Rate represents the number of signal changes per second, while Bit Rate represents the number of information bits per second.**

A. Both Statement I and Statement II are true, and II explains I.  
B. Both Statement I and Statement II are true, but II does NOT explain I.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** D  
**Explanation:**  
*   **Statement I is False:** They are only equal if 1 signal change carries exactly 1 bit (Binary signaling). If modulation (like QAM) is used, 1 Baud can carry multiple bits, making Bit Rate > Baud Rate.
*   **Statement II is True:** This is the correct definition. Baud is the symbol rate; Bit rate is the data throughput [web:403].  
**Difficulty Level:** Hard

---

**Q8. Why is it recommended that the receiver's clock frequency be 16 times (16x) the Baud rate?**

A. To allow the receiver to sample the Start Bit at the exact center of the pulse.  
B. To transmit data 16 times faster.  
C. To reduce power consumption.  
D. To support 16 data bits.

**Correct Answer:** A  
**Explanation:**  
Using a 16x oversampling clock allows the UART to detect the falling edge of the Start Bit and then count 8 clocks to sample the **center** of the start bit, and then 16 clocks for the center of subsequent bits. This ensures reliable sampling even if there is slight clock drift or noise [web:407][web:410].  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): Asynchronous communication is sensitive to clock drift between sender and receiver.**  
**Reason (R): Since there is no common clock signal, the receiver relies on its internal clock to sample bits at predicted intervals. If the clocks differ by more than ~2-5%, the sampling point will drift into the next/previous bit slot by the end of the byte.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** A  
**Explanation:**  
Without a shared clock wire, the receiver restarts its timing on the Start Bit edge. It must blindly estimate where the subsequent bits are based on its own baud rate setting. If the sender is slightly faster/slower, the error accumulates with each bit. By the 8th or 10th bit (Stop bit), the drift must remain less than half a bit width to avoid a Framing Error (R explains A) [web:407][web:414].  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 19 MCQs](Chapter_19_Synchronous_Communication.md) | [🏠 Table of Contents](../README.md) | [Next: Chapter 21 MCQs ➡️](Chapter_21_Standard_Communication_Interfaces.md)

</div>
