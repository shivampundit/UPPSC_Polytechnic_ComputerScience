# Chapter 14: Input/Output Devices and Organization

## 1. Chapter Objective
To explain how external devices connect to the system and differentiate between Memory-Mapped I/O and Isolated I/O organization.

## 2. Syllabus Coverage
*   **Topic:** Input/output devices.
*   **Module:** 04 (IO and Interrupts).

## 3. Conceptual Introduction
A computer must communicate with the outside world. I/O devices (peripherals) vary widely in speed and data format—a keyboard types at 10 bytes/sec, while a disk drive reads at 500 MB/sec.
*   **Challenge:** How does the fast CPU talk to these diverse, slower devices without getting bogged down?
*   **Solution:** We use **Interface Modules** and specific addressing techniques to manage this communication.

## 4. Core Theory Explanation

### A. I/O Interface
Devices are not connected directly to the system bus. They are connected via an **I/O Interface** (or Controller).
*   **Why?**
    1.  **Speed Mismatch:** CPU is GHz, Keyboard is Hz.
    2.  **Data Format:** CPU uses binary; Disk uses magnetic pulses; Monitor uses pixels.
    3.  **Signal Levels:** Logic gates use 5V/3.3V; Motors use 12V/24V [web:95].

### B. Addressing I/O Devices
How does the CPU send data to a specific printer? It uses an address. There are two main methods:

#### 1. Memory-Mapped I/O
*   **Concept:** I/O devices are treated as memory locations.
*   **Address Space:** A single address space is shared between RAM and I/O.
*   **Instructions:** Standard instructions (`MOV`, `LOAD`, `STORE`) are used to talk to I/O.
*   **Example:** Address `0x2000` might be a variable in RAM, while `0xFFFF` might be the status register of a printer.
*   **Pros:** Rich instruction set (can use `AND`, `OR` directly on I/O ports).
*   **Cons:** Consumes valuable memory address space [web:81][web:83].

#### 2. Isolated I/O (I/O Mapped I/O)
*   **Concept:** Separate address spaces for Memory and I/O.
*   **Address Space:** Disjoint. Address `0x10` in Memory is different from Port `0x10` in I/O.
*   **Instructions:** Special instructions (`IN`, `OUT`) are required.
*   **Pros:** Does not use up memory addresses; safer separation.
*   **Cons:** Specialized instructions are needed; limited addressing modes [web:80][web:82].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Peripheral** | Any external device connected to the computer (Mouse, Disk, Screen). |
| **Port** | An endpoint for communication; a specific register within the I/O interface. |
| **Control Register** | A register in the I/O interface where the CPU writes commands (e.g., "Start Printing"). |
| **Status Register** | A register where the CPU reads the device state (e.g., "Paper Jam", "Ready"). |

## 6. Visual Learning 🎨

### 📊 Comparison Table: Memory-Mapped vs Isolated I/O

| Feature | 🔵 Memory-Mapped I/O | 🟢 Isolated I/O |
|:--------|:---------------------|:----------------|
| **Address Space** | Shared (RAM + I/O unified) | Separate (Distinct spaces) |
| **Instructions** | Standard (`MOV`, `LOAD`, `STORE`) | Special (`IN`, `OUT`) |
| **Control Lines** | Single set (Memory R/W) | Dual set (Mem R/W + IO R/W) |
| **Hardware Complexity** | ⭐ Simpler decoding | ⭐⭐ Complex decoding |
| **Memory Address Usage** | ⚠️ Uses address space | ✅ Preserves memory space |
| **Flexibility** | ✅ All memory instructions work | ❌ Limited to IO instructions |
| **Speed** | Same as memory access | May be optimized |
| **Protection** | Standard memory protection | Separate IO protection |
| **Example CPUs** | ARM, PowerPC, MIPS | Intel x86, 8051 |

---

### 📊 Diagram: Memory-Mapped I/O Architecture

> **Unified Address Space**
> 
> ```
>   Address Space (16-bit):
>   
>   0x0000  ┌────────────────┐
>           │                │
>           │   RAM          │
>           │   (Main        │
>           │   Memory)      │
>           │                │
>   0xF000  ├────────────────┤ ◄── I/O starts here
>           │ UART (Serial)  │  0xF000-0xF00F
>           ├────────────────┤
>           │ Timer          │  0xF010-0xF01F
>           ├────────────────┤
>           │ GPIO (Pins)    │  0xF020-0xF02F
>           ├────────────────┤
>           │ ADC            │  0xF030-0xF03F
>   0xFFFF  └────────────────┘
>   
>   CPU sees single address space!
>   Writing to 0xF000 = Writing to UART
>   
>   Example Code:
>   MOV 0xF000, #'A'   ; Send 'A' to UART
>   LOAD R1, 0xF010    ; Read Timer value
> ```

---

### 📊 Diagram: Isolated I/O Architecture

> **Separate Address Spaces**
> 
> ```
>   Memory Address Space:        I/O Address Space:
>   
>   0x0000  ┌───────────┐       0x00  ┌────────────┐
>           │           │             │ UART       │
>           │   RAM     │             ├────────────┤
>           │   64KB    │       0x01  │ Timer      │
>           │           │             ├────────────┤
>           │           │       0x02  │ GPIO       │
>   0xFFFF  └───────────┘             ├────────────┤
>                               0x03  │ ADC        │
>                                     └────────────┘
>   
>   Same address can exist in BOTH spaces!
>   Address 0x10 in Memory ≠ Port 0x10 in I/O
>   
>   Example Code:
>   IN AL, 0x10     ; Read from I/O port 0x10
>   MOV [0x10], AL  ; Write to memory address 0x10
>   OUT 0x10, AL    ; Write to I/O port 0x10
> ```

---

### 🔄 Device Categories Diagram

> **Classification by Function**
> 
> ```
>   ┌────────────────── I/O DEVICES ──────────────────┐
>   │                                                  │
>   ├──────────────┬──────────────┬──────────────────┤
>   │              │              │                  │
>   ▼              ▼              ▼                  ▼
> INPUT         OUTPUT          STORAGE         COMMUNICATION
> 
> ⌨️ Keyboard     🖥️ Monitor      💾 HDD           🌐 Network Card
> 🖱️ Mouse        🖨️ Printer      💿 SSD           📡 Wi-Fi Module
> 🎤 Microphone   🔊 Speaker      💽 USB Flash     🔌 Serial Port
> 📷 Camera       💡 LED          📀 Optical       📶 Bluetooth
> 🕹️ Joystick     🖼️ Display      ☁️ Cloud          🔗 Ethernet
> 
>   Characteristics:
>   • Speed varies (KB/s to GB/s)
>   • Data format varies (bit, byte, block)
>   • Operating mode (synchronous/asynchronous)
> ```

**DIAGRAM DESCRIPTION: Connection Structure**
*   **Bus:** Draw Address, Data, and Control buses horizontally.
*   **Memory Unit:** Connects to all three buses.
*   **I/O Interface:** Connects to all three buses.
*   **Peripheral:** Connects *only* to the I/O Interface (not the bus directly).
*   **Label:** "Interface handles signal conversion and buffering."

## 7. Working / Operation
**Example: Reading a Keyboard (Memory-Mapped)**
1.  CPU executes `LOAD R1, 0xFF00` (assuming 0xFF00 is the keyboard data register).
2.  Address `0xFF00` goes on the bus.
3.  Memory ignores it (it's out of range).
4.  Keyboard Interface recognizes `0xFF00`.
5.  Interface places the ASCII code of the pressed key on the Data Bus.
6.  R1 receives the value.

## 8. Examples
*   **ARM/Motorola Processors:** Typically use Memory-Mapped I/O.
*   **Intel x86 Processors:** Support both, but historically famous for Isolated I/O (using `IN` and `OUT` opcodes).

## 9. Lecturer Notes
*   **Analogy:**
    *   **Memory-Mapped:** Houses and Businesses share the same zip codes. You send a letter to a House (RAM) or a Shop (I/O) using the same mail system.
    *   **Isolated:** Houses have Zip Codes; Businesses have PO Box numbers. You need a different form (instruction) to send to a PO Box.

## 10. Exam-Oriented Highlights
*   **Q:** Why do we need an I/O Interface? **A:** To handle speed, format, and electrical mismatches [web:95].
*   **Q:** Advantage of Memory-Mapped I/O? **A:** The CPU can use complex addressing modes and arithmetic instructions directly on I/O ports.

## 11. Summary
I/O devices connect via **Interfaces** to bridge the speed/format gap. **Memory-Mapped I/O** unifies communication under standard memory instructions, while **Isolated I/O** keeps them separate using specialized `IN`/`OUT` commands.
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 13: Memory Organization](../Module_03_CPU_Internal_Units/Chapter_13_Memory_Organization.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 15: Interfaces and Ports ➡️](Chapter_15_Interfaces_and_Ports.md)

</div>
