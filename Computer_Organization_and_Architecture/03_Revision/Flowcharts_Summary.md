# Flowcharts Summary (Text-Based)

## 1. Instruction Cycle (Basic)
[Start]
   ↓
[Fetch] -> (PC -> MAR -> Memory -> MDR -> IR, PC++)
   ↓
[Decode] -> (Decode Opcode, Generate Control Signals)
   ↓
[Evaluate Address] -> (Calculate Effective Address if Indirect/Indexed)
   ↓
[Fetch Operands] -> (Read data from Memory/Register)
   ↓
[Execute] -> (ALU Operation)
   ↓
[Store Result] -> (Write back to Register/Memory)
   ↓
[Check Interrupt] --(Yes)--> [Interrupt Cycle]
   |
   (No)
   ↓
[Next Instruction]

## 2. DMA Transfer Process
[CPU initializes DMA] -> (Source Addr, Dest Addr, Count, Control)
   ↓
[CPU grants Bus] -> (Bus Grant Signal)
   ↓
[DMA takes Control]
   ↓
[Transfer Data] -> (Memory <-> I/O directly)
   ↓
[Decrement Count]
   ↓
[Is Count = 0?] --(No)--> [Continue Transfer]
   |
   (Yes)
   ↓
[DMA releases Bus]
   ↓
[DMA Interrupts CPU] -> (Signal "Transfer Complete")

## 3. Interrupt Handling Cycle
[Interrupt Request (IRQ)]
   ↓
[Finish Current Instruction]
   ↓
[Push PSW & PC to Stack] -> (Save Context)
   ↓
[Load Vector Address] -> (PC <- ISR Address)
   ↓
[Execute ISR] -> (Service the Device)
   ↓
[Restore Context] -> (Pop PC & PSW)
   ↓
[Enable Interrupts]
   ↓
[Return to Main Program]
---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Tables Summary](Tables_Summary.md) | [🏠 Table of Contents](../README.md) | [Next: Diagram Descriptions Summary ➡️](Diagram_Descriptions_Summary.md)

</div>
