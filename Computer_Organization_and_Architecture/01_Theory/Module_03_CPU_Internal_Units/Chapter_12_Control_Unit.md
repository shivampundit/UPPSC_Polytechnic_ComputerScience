# Chapter 12: Control Unit

## 1. Chapter Objective
To compare and contrast the two primary methods of designing a Control Unit (Hardwired vs. Microprogrammed) and explain how control signals are generated.

## 2. Syllabus Coverage
*   **Topic:** Control Unit.
*   **Module:** 03 (CPU Internal Units).

## 3. Conceptual Introduction
The Control Unit (CU) is the "conductor" of the CPU orchestra. It doesn't process data but tells the ALU, Memory, and Registers *when* to process it.
*   **Challenge:** How do we translate a binary pattern like `101100` (ADD instruction) into electrical signals that open specific gates and trigger specific registers? [web:65].

## 4. Core Theory Explanation
There are two design philosophies:

### A. Hardwired Control Unit
*   **Mechanism:** Uses fixed combinatorial logic circuits (Gates, Flip-Flops, Decoders).
*   **Logic:** $Control Signal = f(Instruction Register, Step Counter, Flags)$.
*   **Pros:** Extremely Fast (Speed of light through gates).
*   **Cons:** Inflexible. Changing the instruction set requires physically rewiring the chip (RISC uses this) [web:65][web:68].

### B. Microprogrammed Control Unit
*   **Mechanism:** Uses a "control memory" inside the CPU.
*   **Logic:** Every machine instruction (e.g., ADD) is a pointer to a subroutine of "micro-instructions" stored in ROM.
*   **Pros:** Flexible. New instructions can be added by updating the firmware (ROM). Complex instructions (CISC) are easier to implement.
*   **Cons:** Slower (requires ROM access time) [web:68][web:71].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Control Word** | A set of bits that defines the state of all control lines for one clock cycle. |
| **Micro-instruction** | A low-level instruction controlling the hardware directly (e.g., "Open MUX A"). |
| **Micro-program** | A sequence of micro-instructions that implements a single machine instruction. |
| **Control Store** | The fast internal memory (ROM) holding the micro-programs. |

## 6. Visual Learning

**TABLE: Hardwired vs. Microprogrammed**
| Feature | Hardwired Control | Microprogrammed Control |
| :--- | :--- | :--- |
| **Speed** | Fast | Slow |
| **Flexibility** | Rigid (Fixed Logic) | Flexible (Software/Firmware) |
| **Complexity** | Complex Wiring | Systematic / Structured |
| **Application** | RISC Processors | CISC Processors (e.g., Intel x86) |

**FLOWCHART: Microprogrammed Execution**
Fetch Machine Instruction → Map Opcode to Address in Control Store → Fetch Micro-instruction 1 → Execute Control Signals → Fetch Micro-instruction 2 ... → End

## 7. Working / Operation
**Microprogrammed Example:**
1.  **Instruction:** `ADD R1, R2`
2.  **Mapping:** Opcode for `ADD` points to address `0x50` in Control Store.
3.  **Micro-step 1 (0x50):** `Enable R1 output`, `Enable ALU Input A`.
4.  **Micro-step 2 (0x51):** `Enable R2 output`, `Enable ALU Input B`, `Set ALU Mode=ADD`.
5.  **Micro-step 3 (0x52):** `Latch ALU Result`, `Write to R1`.

## 8. Examples
*   **Hardwired:** A light switch. The wiring is fixed; flipping the switch directly connects power.
*   **Microprogrammed:** A smart home hub. You press "Party Mode" (Instruction), and the software looks up a list of actions (Micro-program): dim lights, play music, lock door.

## 9. Lecturer Notes
*   **Teaching Aid:** Use the "Translator" analogy.
    *   **Hardwired:** A machine that instantly translates logical inputs to outputs.
    *   **Microprogrammed:** A human translator looking up words in a dictionary (Control Store) one by one.
*   **Vertical vs. Horizontal:** Briefly mention that Micro-instructions can be wide (Horizontal - parallel control) or narrow (Vertical - encoded control) [web:65].

## 10. Exam-Oriented Highlights
*   **Q:** Why is Hardwired control faster? **A:** It generates signals using logic gates without the latency of memory access.
*   **Q:** What is the "Control Store"? **A:** It is the memory within the Control Unit that holds the micro-code.

## 11. Summary
The Control Unit decodes instructions to drive the hardware. **Hardwired** units use fast, fixed logic (RISC). **Microprogrammed** units use flexible, stored micro-code (CISC), trading speed for ease of design and complex instruction support.
