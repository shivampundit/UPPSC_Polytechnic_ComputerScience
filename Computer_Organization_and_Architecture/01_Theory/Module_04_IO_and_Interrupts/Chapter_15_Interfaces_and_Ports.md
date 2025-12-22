# Chapter 15: Interfaces and Ports

## 1. Chapter Objective
To detail the methods of data transfer between the CPU and I/O interfaces, focusing on Programmed I/O vs. DMA, and synchronous vs. asynchronous protocols.

## 2. Syllabus Coverage
*   **Topic:** Interfaces and ports.
*   **Module:** 04 (IO and Interrupts).

## 3. Conceptual Introduction
Once connected, how is data actually moved? Does the CPU stare at the printer waiting for it to finish (Polling), or does it do other work?
*   **Goal:** Maximize CPU utilization while ensuring data integrity.

## 4. Core Theory Explanation

### A. Modes of Transfer
1.  **Programmed I/O (Polling/Busy-Wait):**
    *   **Process:** CPU stays in a loop, repeatedly checking the device's "Status Register" (Ready bit).
    *   **Drawback:** Huge waste of CPU time. The fast CPU waits for the slow device [web:90].
2.  **Interrupt-Driven I/O:**
    *   **Process:** CPU issues a command and goes back to other work. When the device is ready, it sends an **Interrupt** signal to the CPU.
    *   **Benefit:** CPU is efficient.
    *   **Drawback:** Overhead of context switching for every byte transferred [web:85].
3.  **Direct Memory Access (DMA):**
    *   **Process:** A dedicated **DMA Controller** takes over the bus. It moves large blocks of data directly from Disk to Memory without CPU intervention.
    *   **Benefit:** Highest speed for bulk data (Video, Disk, Network) [web:90].

### B. Interface Communication Protocols
1.  **Strobe Control:**
    *   **Mechanism:** One "Strobe" line tells the receiver "Data is valid".
    *   **Risk:** Sender doesn't know if Receiver got the data. No confirmation [web:88][web:98].
2.  **Handshaking:**
    *   **Mechanism:** Two lines.
        1.  Sender asserts `Strobe` ("Here is data").
        2.  Receiver asserts `Ack` ("I got it").
    *   **Benefit:** Reliable. Synchronizes devices of different speeds [web:88].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Polling** | Periodically checking the status of a device to see if it needs service. |
| **DMA Controller (DMAC)** | A specialized processor that manages data transfers between I/O and Memory. |
| **Handshake** | A 2-way protocol: Request $\rightarrow$ Acknowledge. |
| **Cycle Stealing** | DMA "steals" a bus cycle from the CPU to transfer one word of data. |

## 6. Visual Learning

**FLOWCHART: Programmed I/O vs. DMA**
*   **Programmed:** Read Status → Is Ready? (No: Loop back) → (Yes: Read Data) → Write to Memory → Next Byte.
*   **DMA:** CPU programs DMA → CPU does other work ... (DMA transfers Block) ... → DMA Interrupts CPU ("Done").

**DIAGRAM DESCRIPTION: Handshaking Timing**
*   **Line 1 (Data Bus):** Shows valid data.
*   **Line 2 (Strobe/Valid):** Goes High after data is stable.
*   **Line 3 (Ack/Ready):** Goes High after Receiver accepts data.
*   **Sequence:** Strobe High $\rightarrow$ Ack High $\rightarrow$ Strobe Low $\rightarrow$ Ack Low.

## 7. Working / Operation
**DMA Transfer Steps:**
1.  CPU initializes DMA (Source Address, Dest Address, Count, Control).
2.  CPU grants Bus Request (BR) to DMA.
3.  DMA becomes Bus Master.
4.  DMA transfers data directly to RAM.
5.  DMA releases bus and sends Interrupt to CPU.

## 8. Examples
*   **Polling:** You checking your mailbox every 5 minutes (Waste of time).
*   **Interrupt:** The mailman ringing your doorbell (Efficient).
*   **DMA:** A moving company loading all boxes into your house while you sit and drink coffee (Bulk transfer).

## 9. Lecturer Notes
*   **Performance Hierarchy:** Programmed I/O (Worst) < Interrupt I/O (Better for slow devices) < DMA (Best for fast/bulk devices).
*   **Context:** Explain "Cycle Stealing"—DMA doesn't stop the CPU completely; it just pauses it for one nanosecond to use the bus.

## 10. Exam-Oriented Highlights
*   **Q:** What is the main disadvantage of Programmed I/O? **A:** It wastes CPU cycles in a "busy-wait" loop.
*   **Q:** Why is DMA faster? **A:** It bypasses the CPU registers, moving data directly Memory $\leftrightarrow$ Device.

## 11. Summary
Data transfer evolves from **Polling** (CPU waits), to **Interrupts** (CPU notified), to **DMA** (CPU bypassed). Protocols like **Handshaking** ensure these transfers are reliable by confirming receipt of data.
