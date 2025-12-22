# Chapter 03: Buses and Bus Architecture

## 1. Chapter Objective
To dissect the "Bus" into its constituent lines (Address, Data, Control) and compare Single vs. Multiple bus organizations.

## 2. Syllabus Coverage
*   **Topic:** Buses, bus architecture, types of buses.
*   **Module:** 01 (Functional Units and Buses).

## 3. Conceptual Introduction
A "System Bus" is not just one wire; it is a ribbon of 50 to 100+ parallel wires. To organize traffic, these wires are grouped by function.
*   **Why split them?** So the system knows *what* the data is (Data Bus), *where* it goes (Address Bus), and *when* to move it (Control Bus) [web:26].

## 4. Core Theory Explanation

### A. The Three Functional Groups (Bus Lines)
1.  **Data Bus:**
    *   **Function:** Carries the actual information (instructions, integers, characters).
    *   **Direction:** **Bi-directional** (Data flows in and out of CPU).
    *   **Width:** Determines system performance (e.g., 64-bit data bus = 8 bytes per transfer).
2.  **Address Bus:**
    *   **Function:** Identifies the source or destination of data (e.g., memory cell address 0x4F).
    *   **Direction:** **Uni-directional** (CPU generates address → Memory/IO receives it).
    *   **Width:** Determines maximum memory capacity (e.g., 32-bit address bus = $2^{32}$ = 4GB memory) [web:21].
3.  **Control Bus:**
    *   **Function:** Carries command and timing signals (e.g., Memory Read, Memory Write, Interrupt Request, Clock).
    *   **Direction:** Mixed (mostly CPU → System, some System → CPU).

### B. Bus Architecture Types

#### 1. Single Bus Architecture
*   All units (CPU, Memory, I/O) share **one common bus**.
*   **Pros:** Low cost, simple design.
*   **Cons:** Slow. Only one transfer at a time. The CPU must wait for slow I/O devices [web:32].

#### 2. Multiple Bus Architecture (Double/Hierarchical)
*   Uses separate buses for different speeds.
*   **System Bus:** Connects CPU and fast Memory.
*   **I/O Bus (Expansion Bus):** Connects slow I/O devices.
*   **Bridge:** Connects the System Bus to the I/O Bus.
*   **Pros:** High performance; CPU isn't slowed down by the printer or mouse [web:29][web:37].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Bus Width** | The number of parallel lines in a bus (e.g., 32 lines). |
| **Bandwidth** | The data transfer rate of the bus (Bytes/second). |
| **Multiplexed Bus** | Using the same lines for Address and Data at different times (saves space, slower speed). |

## 6. Visual Learning

**TABLE: Single Bus vs. Multiple Bus**
| Feature | Single Bus Architecture | Multiple Bus Architecture |
| :--- | :--- | :--- |
| **Complexity** | Low | High |
| **Cost** | Low | Higher |
| **Speed** | Slow (Bottleneck) | Fast (Parallelism) |
| **Concurrency** | No (Serial transfers) | Yes (CPU-Memory & I/O can work simultaneously) |

**DIAGRAM DESCRIPTION: Bus Lines**
*   Draw a CPU connected to Memory.
*   **Address Bus:** Arrow points FROM CPU TO Memory (1-way).
*   **Data Bus:** Double-headed arrow between CPU and Memory (2-way).
*   **Control Bus:** Double-headed arrow (mostly OUT from CPU).

## 7. Working / Operation
*   **Write Operation:** CPU puts `Address` on Address Bus → Puts `Data` on Data Bus → Asserts `Write` signal on Control Bus.
*   **Read Operation:** CPU puts `Address` on Address Bus → Asserts `Read` signal → Memory puts `Data` on Data Bus.

## 8. Examples
*   **Address Space Calculation:** If Address Bus = 16 bits, Memory Space = $2^{16} = 65,536$ locations (64KB).

## 9. Lecturer Notes
*   **Analogy:**
    *   **Data Bus:** The highway lanes (width = lanes).
    *   **Address Bus:** The GPS coordinates (destination).
    *   **Control Bus:** Traffic lights and signs (stop, go, turn).
*   **Math Tip:** Always teach the relationship: $Memory Space = 2^{Address Bus Width}$.

## 10. Exam-Oriented Highlights
*   **Q:** Why is the Address Bus unidirectional? **A:** Because the CPU is the master that requests data; memory is a passive slave that only responds.
*   **Q:** Difference between internal bus and external bus? **A:** Internal connects ALU/Registers (inside CPU); External connects CPU to Memory/IO.

## 11. Summary
A Bus is composed of Data, Address, and Control lines. Modern computers use **Multiple Bus Architectures** to isolate fast memory traffic from slow I/O traffic, solving the bottleneck of the Single Bus design.
