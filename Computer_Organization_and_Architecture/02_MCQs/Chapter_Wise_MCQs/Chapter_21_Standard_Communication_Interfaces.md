# Chapter 21: Standard Communication Interfaces - MCQs

## Level 1: Basic / Conceptual

**Q1. In the RS-232 standard, a Logic "0" (Space) is represented by which voltage level?**

A. 0V  
B. +5V (TTL level)  
C. Negative Voltage (-3V to -15V)  
D. Positive Voltage (+3V to +15V)

**Correct Answer:** D  
**Explanation:**  
**RS-232** uses "Negative Logic" for voltage.
*   **Logic 0 (Space):** Positive Voltage (+3V to +15V, typically +12V).
*   **Logic 1 (Mark):** Negative Voltage (-3V to -15V, typically -12V).
This contrasts with standard TTL logic where 0 is 0V and 1 is +5V [web:421][web:434].  
**Difficulty Level:** Easy

---

**Q2. Which interface standard is officially known as IEEE 1394?**

A. USB  
B. FireWire  
C. Thunderbolt  
D. Ethernet

**Correct Answer:** B  
**Explanation:**  
**IEEE 1394** is the formal standard name for the high-speed serial bus interface developed primarily by Apple, commonly branded as **FireWire** (or i.LINK by Sony) [web:381][web:426].  
**Difficulty Level:** Easy

---

**Q3. The USB (Universal Serial Bus) architecture is based on a topology where all communication is controlled by:**

A. A single Host Controller (Master).  
B. Any device on the bus (Peer-to-Peer).  
C. A dedicated central arbiter chip.  
D. The peripheral with the highest ID.

**Correct Answer:** A  
**Explanation:**  
USB uses a **Tiered Star** topology controlled by a **Host**. No peripheral can initiate data transfer; it must wait to be polled by the Host. This centralized control simplifies peripheral hardware but puts the burden on the host [web:378].  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q4. What is the primary transfer type used by IEEE 1394 (FireWire) for real-time video data?**

A. Bulk Transfer  
B. Interrupt Transfer  
C. Isochronous Transfer  
D. Control Transfer

**Correct Answer:** C  
**Explanation:**  
FireWire guarantees bandwidth for time-sensitive data using **Isochronous Transfer**. It allocates fixed time slots (up to 80% of bus bandwidth) every 125 $\mu$s cycle, ensuring steady data flow without retries, perfect for camcorders and audio interfaces [web:426][web:430].  
**Difficulty Level:** Medium

---

**Q5. In a USB system, how are devices identified and configured when first connected?**

A. By setting manual DIP switches on the device.  
B. Through a process called Enumeration.  
C. By hardcoding the address in the device firmware.  
D. The user must install drivers before plugging in.

**Correct Answer:** B  
**Explanation:**  
When a device is plugged in, the Host detects the voltage change on data lines. It then initiates **Enumeration**: assigning a unique 7-bit address to the device, reading its descriptors (capabilities), and loading the appropriate driver [web:378].  
**Difficulty Level:** Medium

---

**Q6. Which pin on a standard DB-9 RS-232 connector carries the data transmitted **from** the computer (DTE) **to** the device (DCE)?**

A. Pin 2 (RXD)  
B. Pin 3 (TXD)  
C. Pin 5 (GND)  
D. Pin 9 (RI)

**Correct Answer:** B  
**Explanation:**  
On a standard PC (DTE - Data Terminal Equipment) DB-9 connector:
*   **Pin 3:** Transmit Data (TXD) - Output.
*   **Pin 2:** Receive Data (RXD) - Input.
*   **Pin 5:** Signal Ground (GND) [web:431].  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q7. Statement I: USB supports "Hot Swapping", allowing devices to be connected/disconnected without restarting.**  
**Statement II: FireWire supports Peer-to-Peer communication, allowing a camera to talk directly to a hard drive without a PC.**

A. Both Statement I and Statement II are true.  
B. Both Statement I and Statement II are false.  
C. Statement I is true, but Statement II is false.  
D. Statement I is false, but Statement II is true.

**Correct Answer:** A  
**Explanation:**  
*   **Statement I is True:** USB was designed for Hot Swapping.
*   **Statement II is True:** FireWire's architecture allows devices to negotiate mastership, enabling direct device-to-device transfers (like dubbing from one camcorder to another) without a computer host, a feature USB OTG later mimicked [web:426][web:428].  
**Difficulty Level:** Hard

---

**Q8. Why is the maximum cable length for RS-232 typically limited to about 15 meters (50 feet)?**

A. Due to high resistance of the copper wire.  
B. Due to signal degradation caused by cable capacitance.  
C. Because the voltage drops below 5V.  
D. Because light travels slower in copper.

**Correct Answer:** B  
**Explanation:**  
RS-232 is a single-ended (unbalanced) high-voltage signal. The **capacitance** of the cable limits the rate at which the voltage can slew (change) from +12V to -12V. Longer cables increase capacitance, distorting the square wave into a saw-tooth, causing bit errors at higher baud rates [web:432].  
**Difficulty Level:** Hard

---

**Q9. Assertion (A): PCIe (PCI Express) has largely replaced the legacy PCI bus in modern computers.**  
**Reason (R): PCIe uses a parallel bus architecture that allows transferring 32 or 64 bits simultaneously, providing higher throughput than serial buses.**

A. Both A and R are true, and R is the correct explanation of A.  
B. Both A and R are true, but R is NOT the correct explanation of A.  
C. A is true, but R is false.  
D. A is false, but R is true.

**Correct Answer:** C  
**Explanation:**  
*   **Assertion (A) is True:** PCIe is the standard expansion bus.
*   **Reason (R) is False:** PCIe uses a **Serial** point-to-point topology (lanes), not parallel. It achieves higher speed by using differential signaling at very high frequencies (GHz), avoiding the clock skew problems of the parallel PCI bus [web:429].  
**Difficulty Level:** Hard
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 20 MCQs](Chapter_20_Asynchronous_Communication.md) | [🏠 Table of Contents](../README.md) | Next: *None* ➡️

</div>
