# At a Glance — Database Management Systems

## Core Topics
- Normalization: keys, FDs, minimal cover; 3NF vs BCNF trade-offs.
- SQL Joins: INNER/LEFT/RIGHT/FULL/CROSS; anti-joins via LEFT + IS NULL.
- Transactions: ACID; isolation levels (RU/RC/RR/Serializable).
- Indexing: B+ trees, hash, bitmap; sargable predicates.
- Query Lifecycle: parse → rewrite → plan → execute.
- Recovery: ARIES phases (analysis, redo, undo); WAL.

## Exam Traps
- Read Committed still allows non-repeatable reads; don’t assume serializable.
- Dependency preservation: BCNF may break it; 3NF often safer.
- Misusing joins → dropped rows; confirm semantics.
- WAL must flush before commit; ensure durability ordering.

## Quick Navigation
- 🗺 Flowcharts: [Flowcharts Summary](Flowcharts_Summary.md)
- 📊 Tables: [Tables Summary](Tables_Summary.md)
- 🧾 Quick Notes: [Quick Revision Notes](Quick_Revision_Notes.md)
- 🏠 Home: [README](../README.md)