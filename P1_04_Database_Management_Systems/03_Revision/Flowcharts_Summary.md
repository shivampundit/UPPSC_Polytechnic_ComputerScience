# Flowcharts Summary: DBMS

## 📚 Navigation

<div align="center">

[⬅️ Previous: Tables Summary](Tables_Summary.md) | [🏠 Table of Contents](../README.md) | [Next: Diagram Descriptions Summary ➡️](Diagram_Descriptions_Summary.md)

</div>

### Contents
- 1. Query Lifecycle
- 2. Normalization Workflow
- 3. Transaction Processing
- 4. Recovery (ARIES)
- 5. Web Request to DB

## 1. Query Lifecycle
```
Parse → Validate → Rewrite (heuristics) → Plan (cost-based) → Execute → Return
```

## 2. Normalization Workflow
```
Collect FDs → Minimal Cover → Candidate Keys → Choose 3NF/BCNF → Decompose →
Check Lossless (chase/test) → Verify Dependency Preservation → Finalize Schema
```

## 3. Transaction Processing
```
BEGIN → Acquire Locks/Read Snapshot → Read/Write → Validate (OCC only) →
Commit (WAL flush) / Rollback → Release Locks → End
```

## 4. Recovery (ARIES)
```
Crash → Analysis (DPT, Active TX) → Redo (from LSN) → Undo (losers) → Online
```

## 5. Web Request to DB
```
HTTP In → Authn/Z → Validate Input → Acquire Pooled Conn →
BEGIN (if needed) → Prepared Query → Map Results → Commit/Release → JSON Out
```

### Exam Traps
- Forgetting dependency preservation in normalization; 3NF often safer than BCNF.
- Misusing `INNER JOIN` when `LEFT JOIN` is needed; losing unmatched rows.
- Confusing isolation levels: Read Committed still allows non-repeatable reads.
- Indexing low-selectivity columns; prefer leading columns with high selectivity.
- Ignoring write-ahead logging (WAL) order; commits must flush log before data.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Tables Summary](Tables_Summary.md) | [🏠 Table of Contents](../README.md) | [Next: Diagram Descriptions Summary ➡️](Diagram_Descriptions_Summary.md)

</div>
