# Flowcharts Summary - Computer Organization & Architecture
## 📚 Navigation

<div align="center">

[⬅️ Previous: Tables Summary](Tables_Summary.md) | [🏠 Table of Contents](../README.md) | [Next: Diagram Descriptions Summary ➡️](Diagram_Descriptions_Summary.md)

</div>
### Contents
- 1. Instruction Cycle (Fetch–Decode–Execute)
- 2. Effective Address Evaluation
- 3. Operand Fetch / Execute / Store
- 4. Interrupt Handling Cycle
- 5. Next Instruction & Control Flow

# Flowcharts Summary - Computer Organization & Architecture
## 1. Instruction Cycle (Fetch-Decode-Execute)

```
                    [START]
                       ↓
    ┌──────────────────────────────────────┐
    │         FETCH PHASE (T0-T2)          │
    ├──────────────────────────────────────┤
    │  T0: MAR ← PC                        │
    │  T1: MDR ← M[MAR], PC ← PC + 1       │
    │  T2: IR ← MDR                        │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │         DECODE PHASE (T3)            │
    ├──────────────────────────────────────┤
    │  - Decode opcode from IR             │
    │  - Generate control signals          │
    │  - Identify addressing mode          │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │    EVALUATE ADDRESS (T4 - if needed) │
    ├──────────────────────────────────────┤
    │  Calculate Effective Address (EA)    │
    │  - For indirect/indexed modes        │
    │  - EA = Base + Offset (if indexed)   │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │      FETCH OPERANDS (T5)             │
    ├──────────────────────────────────────┤
    │  Read data from:                     │
    │  - Memory (if memory operand)        │
    │  - Registers (if register operand)   │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │         EXECUTE PHASE (T6)           │
    ├──────────────────────────────────────┤
    │  - ALU performs operation            │
    │  - Update flags (Z, C, S, V)         │
    │  - Result in accumulator/register    │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │      STORE RESULT (T7 - if needed)   │
    ├──────────────────────────────────────┤
    │  Write result to:                    │
    │  - Memory location                   │
    │  - Register                          │
    └──────────────┬───────────────────────┘
                   ↓
              ┌─────────┐
              │Interrupt│
              │Pending? │
              └────┬────┘
                   │
         ┌─────────┴─────────┐
         │ YES               │ NO
         ↓                   ↓
    [INTERRUPT           [Next
     CYCLE]              Instruction]
         ↓                   ↓
    [Service ISR]       [Back to
         ↓               FETCH]
    [Return to           
     Main Program]
```

---

## 2. DMA (Direct Memory Access) Transfer Process

```
                    [START]
                       ↓
    ┌──────────────────────────────────────┐
    │    CPU INITIALIZATION PHASE          │
    ├──────────────────────────────────────┤
    │  1. Write to DMA registers:          │
    │     - Source Address                 │
    │     - Destination Address            │
    │     - Byte Count                     │
    │     - Control (Read/Write, Mode)     │
    │  2. Start DMA                        │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │        DMA REQUEST PHASE             │
    ├──────────────────────────────────────┤
    │  DMA Controller:                     │
    │  - Sends Bus Request (BR) to CPU     │
    │  - Waits for Bus Grant (BG)          │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │         CPU RESPONSE                 │
    ├──────────────────────────────────────┤
    │  1. Finish current bus cycle         │
    │  2. Float (Hi-Z) address & data bus  │
    │  3. Send Bus Grant (BG) signal       │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │    DMA TAKES CONTROL OF BUS          │
    ├──────────────────────────────────────┤
    │  - DMA becomes bus master            │
    │  - CPU in wait state or continues    │
    │    (depending on mode)               │
    └──────────────┬───────────────────────┘
                   ↓
              ┌─────────┐
              │ Transfer│
              │  Mode?  │
              └────┬────┘
                   │
         ┌─────────┴──────────┬──────────────┐
         │                    │              │
    [BURST MODE]      [CYCLE STEALING]   [TRANSPARENT]
         ↓                    ↓              ↓
    Hold bus for       Transfer one      Use idle
    entire block       word, release     bus cycles
                       bus, repeat
         │                    │              │
         └─────────┬──────────┴──────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │         DATA TRANSFER LOOP           │
    ├──────────────────────────────────────┤
    │  1. Place address on address bus     │
    │  2. Assert control signals (R/W)     │
    │  3. Transfer data (Memory ↔ I/O)     │
    │  4. Increment/Decrement address      │
    │  5. Decrement byte count             │
    └──────────────┬───────────────────────┘
                   ↓
              ┌─────────┐
              │  Byte   │
              │Count=0? │
              └────┬────┘
                   │
         ┌─────────┴─────────┐
         │ NO                │ YES
         ↓                   ↓
    [Continue          ┌──────────────────┐
     Transfer]         │ TRANSFER COMPLETE│
                       ├──────────────────┤
                       │ 1. Release bus   │
                       │ 2. Deassert BR   │
                       │ 3. Send interrupt│
                       │    to CPU        │
                       └────────┬─────────┘
                                ↓
                           [CPU RESUMES]
                                ↓
                        [Service completion
                         in ISR if needed]
                                ↓
                              [END]
```

---

## 3. Interrupt Handling Mechanism

```
                    [START]
                       ↓
            [Main Program Executing]
                       ↓
    ┌──────────────────────────────────────┐
    │    INTERRUPT REQUEST (IRQ)           │
    ├──────────────────────────────────────┤
    │  Device sends interrupt signal       │
    │  (via interrupt line)                │
    └──────────────┬───────────────────────┘
                   ↓
              ┌─────────┐
              │Interrupts│
              │Enabled? │
              └────┬────┘
                   │
         ┌─────────┴─────────┐
         │ NO                │ YES
         ↓                   ↓
    [Ignore, Continue]  ┌──────────────────┐
                        │ INTERRUPT DETECT │
                        └────────┬─────────┘
                                 ↓
                        ┌──────────────────┐
                        │Complete current  │
                        │instruction       │
                        └────────┬─────────┘
                                 ↓
              ┌──────────────────────────┐
              │  Interrupt Priority?     │
              └─────────┬────────────────┘
                        │
         ┌──────────────┼──────────────┐
         │              │              │
    [MASKABLE]     [NON-MASKABLE]  [Higher
         │              │           Priority?]
         ↓              ↓              │
    Check mask     Always serve    ┌──┴──┐
         │              │           │ YES │ NO
         ↓              │           ↓     ↓
         └──────────────┴───────>[ACCEPT] [Queue/Ignore]
                                    │
                                    ↓
    ┌──────────────────────────────────────┐
    │         SAVE CONTEXT                 │
    ├──────────────────────────────────────┤
    │  1. Push PC to stack (return addr)   │
    │  2. Push PSW/Flags to stack          │
    │  3. Disable further interrupts (IF=0)│
    │  4. Save registers (if needed)       │
    └──────────────┬───────────────────────┘
                   ↓
              ┌─────────┐
              │Vectored │
              │   or    │
              │Non-Vec? │
              └────┬────┘
                   │
         ┌─────────┴─────────┐
         │                   │
    [VECTORED]         [NON-VECTORED]
         │                   │
    Device provides      CPU polls each
    ISR address         device to find
    (vector number)     interrupt source
         │                   │
         └─────────┬─────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │    LOAD ISR ADDRESS                  │
    ├──────────────────────────────────────┤
    │  PC ← ISR_Address                    │
    │  (from interrupt vector table)       │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │      EXECUTE ISR                     │
    ├──────────────────────────────────────┤
    │  1. Service the device               │
    │  2. Read/Write I/O registers         │
    │  3. Acknowledge interrupt            │
    │  4. Perform required operations      │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │      RESTORE CONTEXT                 │
    ├──────────────────────────────────────┤
    │  1. Restore registers (if saved)     │
    │  2. Pop PSW/Flags from stack         │
    │  3. Pop PC from stack                │
    │  4. Enable interrupts (IF=1)         │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │         RETURN (IRET/RTI)            │
    └──────────────┬───────────────────────┘
                   ↓
            [Resume Main Program]
                   ↓
                  [END]
```

---

## 4. Cache Memory Access Flow

```
                    [START]
                       ↓
              [CPU Needs Data]
                       ↓
    ┌──────────────────────────────────────┐
    │    GENERATE MEMORY ADDRESS           │
    ├──────────────────────────────────────┤
    │  Address = [Tag | Index/Line | Offset]│
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │       ACCESS CACHE                   │
    ├──────────────────────────────────────┤
    │  1. Use Index to select cache line   │
    │  2. Compare Tag with stored tag      │
    │  3. Check Valid bit                  │
    └──────────────┬───────────────────────┘
                   ↓
              ┌─────────┐
              │  Cache  │
              │  Hit?   │
              └────┬────┘
                   │
         ┌─────────┴─────────┐
         │ YES               │ NO
         ↓                   ↓
    ┌──────────┐        ┌──────────────┐
    │ CACHE HIT│        │  CACHE MISS  │
    ├──────────┤        ├──────────────┤
    │1. Read   │        │1. Access     │
    │  data    │        │  main memory │
    │  from    │        │              │
    │  cache   │        │2. Fetch      │
    │          │        │  block       │
    │2. Return │        │              │
    │  to CPU  │        │3. Load into  │
    │          │        │  cache       │
    │Time: ~5ns│        │              │
    └────┬─────┘        └──────┬───────┘
         │                     │
         │                     ↓
         │              ┌──────────────┐
         │              │Is cache full?│
         │              └──────┬───────┘
         │                     │
         │           ┌─────────┴─────────┐
         │           │ NO                │ YES
         │           ↓                   ↓
         │      [Place in         [REPLACEMENT
         │       empty line]       POLICY]
         │                              │
         │                   ┌──────────┼──────────┐
         │                   │          │          │
         │               [LRU]      [FIFO]    [RANDOM]
         │                   │          │          │
         │                   └──────────┴──────────┘
         │                              ↓
         │              ┌──────────────────────────┐
         │              │  Evict selected block    │
         │              ├──────────────────────────┤
         │              │ If dirty (write-back):   │
         │              │   Write to memory first  │
         │              └──────────┬───────────────┘
         │                         ↓
         │              ┌──────────────────────────┐
         │              │ Load new block in cache  │
         │              └──────────┬───────────────┘
         │                         ↓
         │              ┌──────────────────────────┐
         │              │  Return data to CPU      │
         │              │  Time: ~100ns (miss)     │
         │              └──────────┬───────────────┘
         │                         │
         └─────────────────────────┘
                                   ↓
                              [DATA READY]
                                   ↓
                                 [END]
```

---

## 5. Pipeline Execution Flow (5-Stage)

```
    Time: T1    T2    T3    T4    T5    T6    T7    T8
           │     │     │     │     │     │     │     │
    Inst1: IF -> ID -> EX -> MEM-> WB
           │     │     │     │     │
    Inst2: ─────>IF -> ID -> EX -> MEM-> WB
           │     │     │     │     │     │
    Inst3: ──────────>IF -> ID -> EX -> MEM-> WB
           │     │     │     │     │     │     │
    Inst4: ───────────────>IF -> ID -> EX -> MEM-> WB
           │     │     │     │     │     │     │     │
    Inst5: ────────────────────>IF -> ID -> EX -> MEM

Legend:
  IF  = Instruction Fetch
  ID  = Instruction Decode
  EX  = Execute
  MEM = Memory Access
  WB  = Write Back

Ideal: 1 instruction completes per cycle (after pipeline fills)
```

**With Hazard (Data Dependency):**

```
    Time: T1    T2    T3    T4    T5    T6    T7
           │     │     │     │     │     │     │
    ADD:   IF -> ID -> EX -> MEM-> WB
           │     │     │     │     │
    SUB:   ─────>IF -> ID -> STALL STALL EX -> MEM
    (needs ADD result) │     │     │     │     │
                       STALL STALL │     │     │
                                   ↓     │     │
                              [Forwarding if available]

Solution: Data Forwarding/Bypassing from EX/MEM to ID/EX
```

---

## 6. Virtual Memory Address Translation

```
                [START]
                   ↓
        [CPU generates Virtual Address]
                   ↓
    ┌──────────────────────────────────────┐
    │  Parse Virtual Address               │
    ├──────────────────────────────────────┤
    │  VA = [Page Number | Page Offset]    │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │         CHECK TLB                    │
    ├──────────────────────────────────────┤
    │  Search for Page Number in TLB       │
    └──────────────┬───────────────────────┘
                   ↓
              ┌─────────┐
              │   TLB   │
              │   Hit?  │
              └────┬────┘
                   │
         ┌─────────┴─────────┐
         │ YES               │ NO
         ↓                   ↓
    ┌──────────┐        ┌──────────────┐
    │ TLB HIT  │        │   TLB MISS   │
    ├──────────┤        ├──────────────┤
    │Get Frame │        │Access Page   │
    │Number    │        │Table in      │
    │from TLB  │        │Memory        │
    │          │        │              │
    │Fast: ~5ns│        └──────┬───────┘
    └────┬─────┘               ↓
         │            ┌──────────────────┐
         │            │  Check Valid Bit │
         │            └────────┬─────────┘
         │                     │
         │           ┌─────────┴─────────┐
         │           │ Valid=1           │ Valid=0
         │           ↓                   ↓
         │      ┌──────────┐      ┌─────────────┐
         │      │Get Frame │      │ PAGE FAULT  │
         │      │Number    │      ├─────────────┤
         │      │          │      │1. Interrupt │
         │      │Update TLB│      │   to OS     │
         │      └────┬─────┘      │             │
         │           │            │2. Swap page │
         │           │            │   from disk │
         │           │            │             │
         │           │            │3. Update    │
         │           │            │   page table│
         │           │            │             │
         │           │            │4. Update TLB│
         │           │            │             │
         │           │            │Slow: ~10ms  │
         │           │            └──────┬──────┘
         │           │                   │
         └───────────┴───────────────────┘
                     ↓
    ┌──────────────────────────────────────┐
    │  COMPUTE PHYSICAL ADDRESS            │
    ├──────────────────────────────────────┤
    │  PA = [Frame Number | Page Offset]   │
    └──────────────┬───────────────────────┘
                   ↓
            [Access Physical Memory]
                   ↓
              [Return Data]
                   ↓
                 [END]
```

---

## 7. Microprogrammed Control Unit Execution

```
                    [START]
                       ↓
    ┌──────────────────────────────────────┐
    │       INSTRUCTION FETCH              │
    ├──────────────────────────────────────┤
    │  IR ← Instruction from memory        │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │    MAP OPCODE TO STARTING ADDRESS    │
    ├──────────────────────────────────────┤
    │  CAR ← Mapping Logic(Opcode)         │
    │  (Control Address Register)          │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │  FETCH MICRO-INSTRUCTION             │
    ├──────────────────────────────────────┤
    │  CDR ← Control_Memory[CAR]           │
    │  (Control Data Register)             │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │  PARSE MICRO-INSTRUCTION             │
    ├──────────────────────────────────────┤
    │  [Control Bits | Branch | Next Addr] │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │  EXECUTE MICRO-OPERATIONS            │
    ├──────────────────────────────────────┤
    │  Assert control signals:             │
    │  - Register enables                  │
    │  - ALU operation                     │
    │  - Memory read/write                 │
    └──────────────┬───────────────────────┘
                   ↓
    ┌──────────────────────────────────────┐
    │  DETERMINE NEXT MICRO-INSTRUCTION    │
    └──────────────┬───────────────────────┘
                   ↓
              ┌─────────┐
              │Branch   │
              │Condition│
              │ Met?    │
              └────┬────┘
                   │
         ┌─────────┴─────────┐
         │ YES               │ NO
         ↓                   ↓
    CAR ← Branch      CAR ← CAR + 1
    Address           (Sequential)
         │                   │
         └─────────┬─────────┘
                   ↓
              ┌─────────┐
              │   End   │
              │  of     │
              │Sequence?│
              └────┬────┘
                   │
         ┌─────────┴─────────┐
         │ NO                │ YES
         ↓                   ↓
    [Continue with      [Instruction
     next micro-         Complete]
     instruction]            ↓
         │              [Fetch next
         │               instruction]
         └────────────────────↓
                          [END]
```

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Tables Summary](Tables_Summary.md) | [🏠 Table of Contents](../README.md) | [Next: Diagram Descriptions Summary ➡️](Diagram_Descriptions_Summary.md)

</div>

### Exam Traps
- Program Counter (PC) update timing: increment in fetch before decode.
- Addressing mode confusion (direct vs indirect vs indexed): verify EA formula.
- ALU flags: carry vs overflow semantics differ; do not interchange.
- Interrupt service order: save context → ISR → restore → return; maskable vs NMI.
- DMA coordination: CPU may be stalled (burst); expect cycle stealing effects.

