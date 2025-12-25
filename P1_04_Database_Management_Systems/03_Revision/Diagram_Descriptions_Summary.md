# Diagram Descriptions Summary: DBMS

## 1. ER/EER
- Entities (rectangles), relationships (diamonds), attributes (ovals), keys (underlined), multivalued (double oval)
- Cardinalities (1:1, 1:N, M:N), participation (single/double line), weak entities (double rectangle)
- Specialization/generalization (ISA triangle), disjoint/overlapping, total/partial
- Categories (union) drawn as circle with multiple supers

## 2. Architecture
```
Client ──HTTP──▶ App Server (Controllers/Services) ──SQL──▶ DBMS
					     │
				     Connection Pool
					     │
				     Buffer/Storage/Index
```
- Internal: Parser→Rewriter→Optimizer→Executor; Transaction Manager; WAL/ARIES

## 3. Concurrency
- Waits-for Graph: nodes=txns; edge T1→T2 if T1 waits for lock held by T2
```
T1 → T2 → T3 → T1  (cycle ⇒ deadlock)
```
- Timeline of schedules showing conflicting operations and lock acquisitions

## 4. Recovery
```
WAL: [LSN][TXN][Page][Operation][UndoNext]
Checkpoint: Dirty Page Table, Active Txns
ARIES: Analysis → Redo → Undo
```

## 5. Indexing
```
B+ Tree (order m)
		[K1 | K2 | ...]
	     /      |        \
	   ...    ...        ...  (leaves linked for range)
```
- Clustered vs Non-clustered layouts; covering indexes; partial/expression indexes

## 6. Normalization Flow
```
FDs → Minimal Cover → Candidate Keys → 3NF/BCNF Decomposition → Lossless & Dependency Preservation Checks
```

## 7. Query Plans
```
Seq Scan → Filter → Hash Join( build: smaller ) → Aggregate → Sort
Index Scan → Nested Loop → Materialize → Window
```

## 8. Web Integration
```
Browser → API (validate/auth) → DAO/Repository → PreparedStmt → Result Mapping → JSON
```
