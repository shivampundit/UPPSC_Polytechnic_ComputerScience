# Flowcharts Summary: DBMS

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
