# Quick Revision: DBMS

- Advantages: integrity (constraints), concurrency (2PL/MVCC), recovery (WAL/ARIES), declarative SQL
- Architecture: storage/buffer/index managers; parser→rewriter→optimizer→executor; txn manager; catalog
- ER/EER: entities/relationships/attributes; weak entities; specialization {disjoint/overlap, total/partial}; categories; aggregation
- Relational: keys (super/candidate/primary/alternate), FDs, referential integrity
- Algebra: σ selection, π projection, ⨝ join, ∪ union, − diff, × prod, ÷ division; push down σ/π
- Calculus: TRC/DRC; safety via range restriction; equivalence to RA (under safety)
- SQL: DDL/DML/DQL/DCL/TCL; joins; subqueries; windows; views; constraints; indexes
- Normalization: minimal cover, keys; 1NF→3NF/BCNF; 4NF/5NF when needed; check lossless & preservation
- Transactions: ACID; 2PL (strict/rigorous), deadlocks (WFG); TO; OCC; MVCC (SI, SSI)
- Isolation: RU/RC/RR/SER and phenomena; next-key/predicate locks; write skew under SI
- Recovery: WAL; checkpoint; ARIES (analysis/redo/undo)
- NoSQL: KV/document/column/graph; CAP/BASE; modeling (embed vs reference, partition keys)
- Web: 3-tier; pooling; prepared statements; pagination; least-privilege; caching strategies
