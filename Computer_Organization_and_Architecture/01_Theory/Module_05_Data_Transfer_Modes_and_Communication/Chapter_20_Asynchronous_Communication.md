# Chapter 20: Asynchronous Communication

## 1. Chapter Objective
To describe data transfer without a shared clock, utilizing Start/Stop bits (UART) for coordination.

## 2. Syllabus Coverage
*   **Topic:** Asynchronous communication.
*   **Module:** 05 (Data Transfer Modes and Communication).

## 3. Conceptual Introduction
In Asynchronous communication, the Sender and Receiver have *independent* clocks. They don't know when the other will speak.
*   **Analogy:** Sending a letter. You don't know when it will arrive. The reader knows a letter has started because they see the envelope (Start Bit) and knows it ended because of the signature (Stop Bit).
*   **Key:** Synchronization happens *per character* [web:115].

## 4. Core Theory Explanation

### A. The UART Protocol (Universal Asynchronous Receiver Transmitter)
Since there is no clock wire, the data line must carry synchronization info.
1.  **Idle State:** Line is High (1).
2.  **Start Bit:** Sender pulls line Low (0) for 1 bit duration. Receiver wakes up.
3.  **Data Bits:** 8 bits of data follow (e.g., ASCII 'A').
4.  **Parity Bit:** (Optional) For error checking.
5.  **Stop Bit:** Line goes High (1) for 1 or 2 bit durations. This resets the line for the next character [web:107][web:116].

### B. Baud Rate
*   Since they share no clock, both sides must agree on a speed **beforehand** (e.g., 9600 bps).
*   If Sender talks at 9600 and Receiver listens at 115200, the data will be garbage.

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Baud Rate** | The speed of transmission (Symbols per second). |
| **Framing Error** | When the Receiver doesn't see a Stop Bit where it expects one. |
| **Start Bit** | Always 0 (Space). Signals the beginning of a byte. |
| **Stop Bit** | Always 1 (Mark). Signals the end of a byte. |

## 6. Visual Learning 🎨

### 📊 Asynchronous Data Frame Structure

> **UART Frame Format (8N1: 8 data bits, No parity, 1 stop bit)**
> 
> ```
> Idle    Start  D0   D1   D2   D3   D4   D5   D6   D7  Stop  Idle
> ════╗   ╔════╗ ╔═╗ ╔═╗ ╔══╗ ╔══╗ ╔═╗ ╔══╗ ╔══╗ ╔══╗ ╔════╗ ════
>     ╚═══╝    ╚═╝ ╚═╝ ╚══╝  ╚══╝ ╚═╝ ╚══╝ ╚══╝ ╚══╝ ╚════╝
>  
> Bit timing determined by Baud Rate (e.g., 9600 bps)
> ```

**📝 Frame Overhead:**
- Data: 8 bits
- Start: 1 bit
- Stop: 1 bit  
- Total: 10 bits → 20% overhead ⚠️

---

**DIAGRAM DESCRIPTION: Asynchronous Frame**
*   **Timeline:** Idle (High) $\rightarrow$ Drop to Low (Start) $\rightarrow$ D0 $\rightarrow$ D1 ... $\rightarrow$ D7 $\rightarrow$ Parity $\rightarrow$ Rise to High (Stop).
*   **Duration:** The width of every bit must be equal (determined by Baud Rate).

**TABLE: Sync vs. Async**
| Feature | Synchronous | Asynchronous |
| :--- | :--- | :--- |
| **Clock Line** | Yes | No |
| **Efficiency** | High (No gaps) | Lower (20% overhead for Start/Stop) |
| **Complexity** | High | Low (Simple hardware) |
| **Usage** | High-speed, Block transfer | Low-speed, Keyboard, Mouse |

## 7. Working / Operation
**Scenario:** Sending 'A' (01000001) at 9600 baud.
1.  Sender waits for line idle.
2.  Sender drives line Low (Start).
3.  Sender drives 1, 0, 0, 0, 0, 0, 1, 0 sequentially.
4.  Sender drives line High (Stop).
5.  Receiver detects the initial drop, waits 1.5 bit periods to sample the first data bit, then samples every 1 bit period.

## 8. Examples
*   **Keyboard:** When you type, the keystrokes are sent asynchronously. You don't type to a metronome.
*   **Arduino Serial Monitor:** Uses UART to talk to the PC over USB.

## 9. Lecturer Notes
*   **Math:** Calculate overhead. For 8 data bits, we add 1 Start + 1 Stop = 10 bits total. Efficiency = $8/10 = 80\%$. 20% is wasted.
*   **Critical:** Emphasize that "Asynchronous" doesn't mean "No timing". It means "No *Shared* Clock". Each side has its own internal clock that must match the agreed Baud Rate.

## 10. Exam-Oriented Highlights
*   **Q:** What is the function of the Start Bit? **A:** To synchronize the receiver's internal clock with the incoming data stream [web:107].
*   **Q:** What happens if Baud Rates mismatch? **A:** Framing Errors (Garbage data).

## 11. Summary
Asynchronous communication uses **Start and Stop bits** to frame data bytes, allowing devices with independent clocks to communicate. It is simple and requires fewer wires (only Transmit, Receive, Ground) but is less efficient than synchronous methods due to overhead.
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 19: Synchronous Communication](Chapter_19_Synchronous_Communication.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 21: Standard Communication Interfaces ➡️](Chapter_21_Standard_Communication_Interfaces.md)

</div>
