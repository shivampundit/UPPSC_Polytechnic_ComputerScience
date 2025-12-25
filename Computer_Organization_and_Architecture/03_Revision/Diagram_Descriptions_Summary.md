# Diagram Descriptions Summary - Computer Organization & Architecture
## 📚 Navigation

<div align="center">

[⬅️ Previous: Flowcharts Summary](Flowcharts_Summary.md) | [🏠 Table of Contents](../README.md) | Next: *None* ➡️

</div>

> **Note:** These are textual descriptions and ASCII representations of key diagrams for quick understanding.

---

## 1. Bus System using Multiplexers

**Purpose:** Connect multiple registers to a common bus using multiplexers for efficient data transfer.

**Structure:**
```
Register R0 ───┐
Register R1 ───┤
Register R2 ───┼──> [MUX] ───> Common Bus ───┬──> All Register Inputs
Register R3 ───┤                               │
    ...        │                               └──> Memory/IO
Register R7 ───┘
               ↑
         Selection Lines
         (S0, S1, S2)
```

**Components:**
*   **Multiplexer (MUX):** k-to-1 MUX for k registers. Selection lines determine which register output goes to bus.
*   **Selection Lines:** $\log_2(k)$ bits needed. Example: 8 registers need 3 selection lines.
*   **Bus:** Common data path shared by all registers.
*   **Decoder:** Activates load signal for destination register.

**Operation:**
1. Selection lines choose source register
2. Source register data appears on bus
3. Decoder enables destination register's load signal
4. Destination register captures data on clock edge

**Advantages:** Reduces wiring, efficient data transfer, flexible routing

---

## 2. Three-State Buffer Bus Connection

**Purpose:** Allow multiple devices to share a bus without short circuits.

**Structure:**
```
Register A ─┬─[Tri-State Buffer]─┬─> Common Bus
            │   Enable A          │
            │                     │
Register B ─┼─[Tri-State Buffer]─┤
            │   Enable B          │
            │                     │
Register C ─┴─[Tri-State Buffer]─┘
                Enable C
```

**Three States:**
*   **Logic 0:** Output driven to 0V (Low)
*   **Logic 1:** Output driven to 5V (High)
*   **High-Impedance (Hi-Z):** Output disconnected (floating)

**Operation:**
- Only ONE buffer enabled at a time
- Enabled buffer drives the bus
- Other buffers in Hi-Z state (don't interfere)
- Prevents bus contention and short circuits

---

## 3. Memory Hierarchy Pyramid

**Visual Representation:**
```
                    [CPU Registers]
                   (Fastest, Smallest)
                         ▲
                    ┌────┴────┐
                    │ L1 Cache│ (~32-128 KB)
                    └────┬────┘
                         │
                    ┌────┴────┐
                    │ L2 Cache│ (~256 KB - 2 MB)
                    └────┬────┘
                         │
                    ┌────┴────┐
                    │ L3 Cache│ (~4-32 MB)
                    └────┬────┘
                         │
                    ┌────┴─────┐
                    │Main Memory│ (4-64 GB)
                    │   (RAM)   │
                    └────┬──────┘
                         │
                    ┌────┴─────┐
                    │   SSD    │ (128 GB - 4 TB)
                    └────┬─────┘
                         │
                    ┌────┴─────┐
                    │Hard Disk │ (500 GB - 16 TB)
                    │ (HDD)    │
                    └──────────┘
                   (Slowest, Largest)
```

**Key Properties:**
- **Speed decreases** going down
- **Capacity increases** going down
- **Cost per byte decreases** going down
- **Locality of reference** makes this hierarchy efficient

---

## 4. DMA Controller Architecture

**Purpose:** Enable direct data transfer between memory and I/O without CPU intervention.

**Block Diagram:**
```
         ┌─────────────────────────────────────┐
         │        DMA CONTROLLER               │
         ├─────────────────────────────────────┤
         │                                     │
         │  ┌──────────────────────────────┐  │
         │  │  Address Register (AR)       │  │
         │  │  (Current transfer address)  │  │
         │  └──────────────────────────────┘  │
         │                                     │
         │  ┌──────────────────────────────┐  │
         │  │  Word Count Register (WC)    │  │
         │  │  (Remaining words to transfer)│  │
         │  └──────────────────────────────┘  │
         │                                     │
         │  ┌──────────────────────────────┐  │
         │  │  Control Register (CR)       │  │
         │  │  (Mode, Direction, Status)   │  │
         │  └──────────────────────────────┘  │
         │                                     │
         │  ┌──────────────────────────────┐  │
         │  │  Data Register (DR)          │  │
         │  │  (Temporary buffer)          │  │
         │  └──────────────────────────────┘  │
         │                                     │
         └─────────┬───────────────────┬───────┘
                   │                   │
          Bus Request (BR)      Bus Grant (BG)
                   │                   │
                   ↓                   ↑
         ┌─────────────────────────────────┐
         │            CPU                  │
         └─────────────────────────────────┘
```

**Operation Steps:**
1. **Initialization:** CPU writes AR, WC, CR
2. **Request:** DMA asserts BR
3. **Grant:** CPU finishes current cycle, asserts BG
4. **Transfer:** DMA reads/writes data directly
5. **Completion:** WC = 0, DMA interrupts CPU

---

## 5. Cache Organization - Direct Mapping

**Structure:**
```
Main Memory Address: [Tag | Line | Block Offset]
                      ├─┤  ├──┤  ├───────────┤
                       │    │         │
                       │    └─────────┼────> Select Cache Line
                       │              │
                       └──────────────┼────> Compare with stored Tag
                                      │
                                      └────> Select byte within block

Cache Structure:
┌──────┬─────┬──────┬────────────────────────┐
│ Line │Valid│ Tag  │     Data Block         │
├──────┼─────┼──────┼────────────────────────┤
│  0   │  1  │ 101  │ [word0][word1]...[wordn]│
│  1   │  0  │  -   │ [...........]           │
│  2   │  1  │ 010  │ [word0][word1]...[wordn]│
│ ...  │ ... │ ...  │ ...                     │
│  n   │  1  │ 111  │ [word0][word1]...[wordn]│
└──────┴─────┴──────┴────────────────────────┘
```

**Mapping Formula:**
- Cache Line = (Block Number) mod (Number of Cache Lines)
- Example: Block 37 with 32 cache lines → Line 37 mod 32 = Line 5

**Hit/Miss Determination:**
1. Extract Line number from address
2. Check Valid bit of that line
3. If Valid = 1, compare Tag
4. If Tag matches → HIT, else → MISS

---

## 6. Daisy Chain Priority Interrupt

**Purpose:** Hardware priority arbitration with simple serial connection.

**Structure:**
```
                    Interrupt Request (Common Line)
    ┌──────────┬──────────┬──────────┬──────────┐
    │          │          │          │          │
    ▼          ▼          ▼          ▼          ▼
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│Device 1│ │Device 2│ │Device 3│ │Device 4│ │Device N│
│(High   │ │        │ │        │ │        │ │ (Low   │
│Priority│ │        │ │        │ │        │ │Priority)│
└───┬────┘ └───┬────┘ └───┬────┘ └───┬────┘ └────────┘
    │ INTA     │ INTA     │ INTA     │ INTA
    └──────────┴──────────┴──────────┴──────────
              Interrupt Acknowledge (Daisy Chain)
              From CPU ────────────────────────>
```

**Operation:**
1. Any device can assert common interrupt request line
2. CPU sends INTA (Interrupt Acknowledge) to Device 1
3. **If Device 1 requested:** Take control, block INTA propagation, send vector
4. **If Device 1 didn't request:** Pass INTA to Device 2
5. Process repeats down the chain
6. Device closest to CPU has highest priority

**Advantages:** Simple hardware, automatic priority
**Disadvantages:** Priority fixed by position, propagation delay

---

## 7. Stack Organization

**Purpose:** LIFO (Last In First Out) data structure for function calls, expression evaluation.

**Memory Layout:**
```
High Address
    ┌──────────────┐
    │              │ ← Bottom of Stack (Base)
    ├──────────────┤
    │   Data n-1   │
    ├──────────────┤
    │   Data n-2   │
    ├──────────────┤
    │     ...      │
    ├──────────────┤
    │   Data 2     │
    ├──────────────┤
    │   Data 1     │
    ├──────────────┤
    │   Data 0     │ ← Stack Pointer (SP)
    ├──────────────┤
    │   Empty      │
    ├──────────────┤
    │   Empty      │
Low Address
```

**Operations:**
- **PUSH:** SP ← SP - 1; M[SP] ← Data (Stack grows down)
- **POP:** Data ← M[SP]; SP ← SP + 1

**Applications:**
- Function call/return (save PC, parameters)
- Expression evaluation (postfix notation)
- Temporary variable storage
- Interrupt handling (save context)

---

## 8. Pipelining Concept

**Purpose:** Overlap execution of multiple instructions to improve throughput.

**5-Stage Pipeline:**
```
Stage 1: IF  (Instruction Fetch)
Stage 2: ID  (Instruction Decode)
Stage 3: EX  (Execute)
Stage 4: MEM (Memory Access)
Stage 5: WB  (Write Back)

Time →
Clock: 1    2    3    4    5    6    7    8
       │    │    │    │    │    │    │    │
Inst1: IF | ID | EX |MEM | WB |
Inst2:     | IF | ID | EX |MEM | WB |
Inst3:          | IF | ID | EX |MEM | WB |
Inst4:               | IF | ID | EX |MEM | WB
Inst5:                    | IF | ID | EX |MEM

Throughput: 1 instruction per clock (after pipeline fills)
Latency: 5 clocks per instruction
Speedup: ~5x (ideal, no hazards)
```

---

## 9. Virtual Memory Translation

**Purpose:** Map virtual addresses to physical addresses using page tables.

**Address Translation:**
```
Virtual Address: [Page Number | Page Offset]
                      │              │
                      ↓              │
              ┌───────────────┐     │
              │  Page Table   │     │
              ├───────────────┤     │
              │ Page 0 → Frame│     │
              │ Page 1 → Frame│     │
              │ Page 2 → Frame│     │
              │    ...        │     │
              └───────┬───────┘     │
                      ↓              │
              Frame Number           │
                      │              │
                      └──────┬───────┘
                             ↓
Physical Address: [Frame Number | Page Offset]
```

**With TLB (Fast Path):**
```
Virtual Address
       │
       ↓
   ┌───────┐
   │  TLB  │ (Fast cache of page table entries)
   └───┬───┘
       │
    Hit? ─── Yes ──> Frame Number
       │
       No
       ↓
  Page Table (Memory)
       ↓
  Frame Number
```

---

## 10. Microprogrammed Control Unit

**Purpose:** Use stored micro-instructions to generate control signals.

**Architecture:**
```
Instruction Register (IR)
         │
         └─────> [Mapping Logic]
                       │
                       ↓
         ┌─────────────────────────┐
         │ Control Address Register│
         │        (CAR)            │
         └───────────┬─────────────┘
                     │
                     ↓
         ┌──────────────────────────┐
         │   Control Memory (ROM)   │
         │  (Micro-instruction seq) │
         ├──────────────────────────┤
         │ Addr 0: [Micro-inst]     │
         │ Addr 1: [Micro-inst]     │
         │ Addr 2: [Micro-inst]     │
         │   ...                    │
         └───────────┬──────────────┘
                     │
                     ↓
         ┌──────────────────────────┐
         │ Control Data Register    │
         │        (CDR)             │
         └───────────┬──────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
   Control       Condition    Next Address
   Signals       Bits         Logic
        │            │            │
        ↓            ↓            ↓
    [Datapath]   [Flags]      [CAR]
                              (Feedback)
```

**Micro-instruction Format:**
`[Control Field | Branch Condition | Next Address]`

**Execution:**
1. Map opcode to starting CAR
2. Fetch micro-instruction from control memory
3. Execute micro-operations (assert control signals)
4. Determine next CAR (sequential or branch)
5. Repeat until instruction complete

---

## 11. Associative Memory (CAM)

**Purpose:** Search by content rather than address. Used in TLB, cache tags.

**Structure:**
```
Input: Argument (search key) + Mask (which bits to compare)

┌─────────────────────────────────────────────┐
│          Associative Memory                 │
├──────┬──────────┬─────┬───────┬────────────┤
│ Word │   Data   │Valid│ Match │ Match Logic│
├──────┼──────────┼─────┼───────┼────────────┤
│  0   │ 10110101 │  1  │   0   │ Comparator │
│  1   │ 11001010 │  1  │   1   │ Comparator │ ← Match!
│  2   │ 00111100 │  0  │   0   │ Comparator │
│ ...  │   ...    │ ... │  ...  │    ...     │
└──────┴──────────┴─────┴───────┴────────────┘
                             │
                             └─────> Match Output
                                    (Word 1 matched)
```

**Components:**
- **Argument Register:** Holds search key
- **Mask Register:** Selects bits for comparison (1 = compare, 0 = ignore)
- **Comparators:** Parallel comparison hardware in each word
- **Match Logic:** OR gate to indicate any match

**Advantage:** Parallel search, O(1) time
**Disadvantage:** Expensive hardware (comparator per bit per word)

---

## 12. Bus Arbitration - Independent Request

**Purpose:** Fast, parallel priority arbitration with dedicated lines.

**Structure:**
```
        ┌──────────────────────────┐
        │    Bus Arbiter           │
        │   (Priority Logic)       │
        └────┬─────┬─────┬─────┬───┘
             │     │     │     │
    Request ─┼─────┼─────┼─────┼─── Request Lines (n lines)
             │     │     │     │
    Grant ───┼─────┼─────┼─────┼─── Grant Lines (n lines)
             │     │     │     │
         ┌───┴─┐ ┌─┴──┐ ┌─┴──┐ ┌┴───┐
         │Dev 1│ │Dev2│ │Dev3│ │DevN│
         └─────┘ └────┘ └────┘ └────┘
```

**Operation:**
1. Each device has dedicated request and grant lines
2. Multiple devices can request simultaneously
3. Arbiter uses priority logic (fixed or rotating)
4. Asserts grant to highest priority requester
5. Fastest method but most expensive (2n wires)

**Priority Schemes:**
- **Fixed Priority:** Device priorities hardwired
- **Rotating Priority:** Fair arbitration, prevents starvation

---

 
