# Diagram Descriptions Summary

## 1. Bus System using Multiplexers
*   **Structure:** Common bus line constructed using `k` Multiplexers (MUX) for `k` registers.
*   **Inputs:** Outputs of all registers connect to the inputs of the MUX.
*   **Selection:** Selection lines ($S_0, S_1...$) of MUX choose which register places data on the bus.
*   **Destination:** Bus connects to inputs of all registers; specific register loads data via "Load" control signal (via Decoder).

## 2. DMA Controller Architecture
*   **Address Register:** Holds the current memory address for read/write.
*   **Word Count Register:** Holds number of words remaining to transfer.
*   **Control Register:** Stores command (Read/Write, Burst/Cycle steal).
*   **Data Register:** Temporary buffer for data being transferred.
*   **Bus Request (BR) / Bus Grant (BG):** Handshake signals with CPU.

## 3. Daisy Chain Priority Interrupt
*   **Setup:** Devices connected in serial chain.
*   **Line:** Common "Interrupt Request" line to CPU.
*   **Grant:** CPU sends "Interrupt Acknowledge" (INTA) to Device 1.
*   **Logic:**
    *   If Device 1 requested $\to$ Take vector, block INTA.
    *   If Device 1 didn't request $\to$ Pass INTA to Device 2.
*   **Result:** Device electrically closest to CPU has highest priority.

## 4. Associative Memory (Content Addressable)
*   **Argument Register (A):** Holds the data to search for.
*   **Key Register (K):** Mask to select specific bits for comparison.
*   **Match Logic:** Hardware comparison logic in *every* memory cell.
*   **Output:** Returns "Match" signal if data is found, often identifying the address.
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Quick Revision Notes](Quick_Revision_Notes.md) | [🏠 Table of Contents](../README.md) | [Next: Flowcharts Summary ➡️](Flowcharts_Summary.md)

</div>
