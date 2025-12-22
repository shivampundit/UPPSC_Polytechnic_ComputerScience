# Chapter 21: Standard Communication Interfaces

## 1. Chapter Objective
To review standard industry interfaces (RS-232, USB, I2C, SPI) used for connecting peripherals.

## 2. Syllabus Coverage
*   **Topic:** Standard communication interfaces.
*   **Module:** 05 (Data Transfer Modes and Communication).

## 3. Conceptual Introduction
Standards ensure that a mouse from Company A works with a computer from Company B.
*   **Serial Standards:** RS-232 (Old), USB (Current), SPI/I2C (Chip-level).
*   **Parallel Standards:** IEEE-488 (GPIB), SCSI (Obsolete).

## 4. Core Theory Explanation

### A. RS-232 (Recommended Standard 232)
*   **Type:** Asynchronous Serial.
*   **Voltage:** Uses high voltages (+12V for 0, -12V for 1) for noise immunity.
*   **Connector:** DB-9 (9 pins).
*   **Usage:** Old modems, industrial equipment, console ports.
*   **Limitation:** Slow speed (20 kbps), point-to-point only [web:106][web:116].

### B. USB (Universal Serial Bus)
*   **Type:** Polled, Differential Serial.
*   **Architecture:** Tiered Star (Host + Hubs + Devices).
*   **Features:** Hot-swappable (Plug & Play), Power transmission (5V).
*   **Speed:** USB 2.0 (480 Mbps) to USB 4.0 (40 Gbps).
*   **Usage:** Everything (Keyboards, Disks, Cameras) [web:106].

### C. Embedded Interfaces (SPI vs I2C)
1.  **SPI (Serial Peripheral Interface):**
    *   4 Wires (MOSI, MISO, SCK, CS).
    *   Full-Duplex. Fast. One Master, one selected Slave.
2.  **I2C (Inter-Integrated Circuit):**
    *   2 Wires (SDA, SCL).
    *   Half-Duplex. Addressed (Each slave has a unique ID).
    *   Multiple Masters possible [web:107][web:112].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Differential Signaling** | Sending a signal on two wires with opposite voltages ($D+, D-$). Noise affects both equally and cancels out. Used in USB. |
| **Hot-Swappable** | Ability to connect/disconnect devices without turning off the computer. |
| **Master/Slave** | Control hierarchy. Master initiates; Slave responds. |

## 6. Visual Learning 🎨

### 📊 Standard Interface Comparison Matrix

**Quick Reference Guide:**

**TABLE: Interface Comparison**
| Feature | RS-232 | USB | I2C | SPI |
| :--- | :--- | :--- | :--- | :--- |
| **Wires** | 3+ (Tx, Rx, Gnd) | 4 (Vcc, D+, D-, Gnd) | 2 (SDA, SCL) | 4 (MOSI, MISO, SCK, CS) |
| **Topology** | Point-to-Point | Tree/Star | Bus | Bus (with separate CS) |
| **Speed** | Slow (Kbps) | Fast (Mbps/Gbps) | Medium (Kbps/Mbps) | Fast (Mbps) |
| **Duplex** | Full | Half (mostly) | Half | Full |

## 7. Working / Operation
*   **I2C Addressing:** Master sends Start Bit $\rightarrow$ Sends 7-bit Address of Target $\rightarrow$ Target sends ACK $\rightarrow$ Data transfer begins.
*   **USB Polling:** Host Controller asks Device 1: "Do you have data?" $\rightarrow$ Device 1: "No" $\rightarrow$ Host asks Device 2... (Round Robin).

## 8. Examples
*   **Project Choice:**
    *   Building a Robot? Use **I2C** to connect 5 distinct sensors (light, temp, gyro) using just 2 wires total.
    *   Saving data to an SD Card? Use **SPI** for speed.

## 9. Lecturer Notes
*   **Evolution:** Contrast RS-232 (Voltage based, simple but slow) with USB (Packet based, complex but fast and versatile).
*   **Exam Tip:** Students often confuse SPI and I2C.
    *   **I2C:** 2 wires, Address-based (Phone number).
    *   **SPI:** 4 wires, Chip-Select based (Tapping on shoulder).

## 10. Exam-Oriented Highlights
*   **Q:** Which interface supports multiple masters? **A:** I2C [web:117].
*   **Q:** What is the main advantage of USB over RS-232? **A:** Higher speed and ability to power devices.

## 11. Summary
**RS-232** is the legacy standard for simple serial links. **USB** dominates external peripherals with high speed and power. **I2C** and **SPI** are essential for internal chip-to-chip communication in embedded systems.
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 20: Asynchronous Communication](Chapter_20_Asynchronous_Communication.md) | [🏠 Table of Contents](../../README.md) | Next: *None* ➡️

</div>
