# At a Glance — Computer Organization & Architecture

## Core Topics
- Instruction Cycle: fetch → decode → EA → operand → execute → store.
- Addressing Modes: immediate, direct/indirect, register, indexed, PC-relative.
- Caches: direct, associative, set-associative; write policies and TLB.
- Pipelines: structural/data/control hazards; forwarding and prediction.
- Virtual Memory: page tables (multi-level), TLB, page faults.
- Interrupts & DMA: IRQ/NMI, ISR flow; burst vs cycle-stealing vs transparent.

## Exam Traps
- PC update timing in fetch; carry vs overflow flags.
- EA formula mistakes across modes; verify base/offset.
- TLB miss costs dominate; multi-level page walks.
- DMA bus control stalls; expect performance impact.

## Quick Navigation
- 🗺 Flowcharts: [Flowcharts Summary](Flowcharts_Summary.md)
- 📊 Tables: [Tables Summary](Tables_Summary.md)
- 🧾 Quick Notes: [Quick Revision Notes](Quick_Revision_Notes.md)
- 🏠 Home: [README](../README.md)