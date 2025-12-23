# Tables Summary: DBMS

## 1. DBMS vs File System
| Aspect | File System | DBMS |
|---|---|---|
| Concurrency | File locks, ad-hoc | Transaction manager (2PL/MVCC) |
| Integrity | Manual checks | Constraints (PK/FK/CHECK/UNIQUE) |
| Recovery | Journaling only | WAL, checkpoints, ARIES |
| Queries | Manual parsing | Declarative SQL, optimizer |
| Security | OS-level ACLs | GRANT/REVOKE roles, row-level security |

## 2. Architecture Layers
| Layer | Responsibilities |
|---|---|
| Storage Manager | Files, pages, extents, record layout |
| Buffer Manager | Page cache, replacement, dirty flushing |
| Query Processor | Parse, rewrite, optimize, execute |
| Index Manager | B+ tree, hash, bitmap, GIN/GiST/BRIN |
| Transaction Manager | ACID, CC (locks/MVCC), logging |
| Catalog | Schemas, stats, permissions |

## 3. Relational Algebra Operators
| Operator | Symbol | Purpose | Notes |
|---|---|---|---|
| Selection | σ | Filter rows | Push down early |
| Projection | π | Choose columns | Remove duplicates (set) |
| Rename | ρ | Rename rel/attrs | For disambiguation |
| Join | ⨝ | Combine by predicate | Theta/equi/natural |
| Union | ∪ | Combine sets | Union-compatible |
| Difference | − | Set minus | |
| Intersection | ∩ | Common tuples | |
| Product | × | All pairs | Often followed by σ |
| Division | ÷ | Universal condition | Rare in practice |

## 4. Calculus vs Algebra
| Aspect | Algebra | Calculus |
|---|---|---|
| Style | Procedural | Declarative |
| Safety | N/A | Range-restricted for finiteness |
| Equivalence | colspan=2 | Equivalent expressive power (safe RC) |

## 5. Keys and FDs
| Term | Meaning |
|---|---|
| Superkey | Attributes uniquely identifying tuples |
| Candidate Key | Minimal superkey |
| Primary Key | Chosen candidate key |
| Alternate Key | Other candidate keys |
| FD X→Y | X functionally determines Y |

## 6. Normal Forms
| NF | Condition | Removes |
|---|---|---|
| 1NF | Atomic attributes | Repeating groups |
| 2NF | No partial dependency on key | Partial dependencies |
| 3NF | No transitive dependency on key (allow prime attrs) | Transitives |
| BCNF | Every determinant is a key | All anomalies |
| 4NF | No non-trivial MVD except by key | Multivalued dependencies |
| 5NF | Lossless decomposition by join dependencies | Join anomalies |

## 7. Isolation Levels
| Level | Dirty Read | Non-repeatable | Phantom |
|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | DB-dependent |
| Serializable | Prevented | Prevented | Prevented |

## 8. Index Types (Selected)
| DBMS | Types |
|---|---|
| PostgreSQL | B-Tree, Hash, GIN, GiST, BRIN, SP-GiST, partial, expression |
| MySQL/InnoDB | B+Tree, Fulltext, Spatial |
| SQL Server | Clustered/non-clustered, Columnstore, Filtered |

## 9. SQL vs RA Mapping
| SQL | RA |
|---|---|
| SELECT ... FROM R WHERE p | σ_p(R) |
| SELECT a,b FROM R | π_{a,b}(R) |
| R JOIN S ON R.x=S.y | R ⨝_{R.x=S.y} S |
| R EXCEPT S | R − S |
| COUNT DISTINCT | δ + γ (dedup + aggregate) |

## 10. NoSQL Types
| Type | Examples | Best for |
|---|---|---|
| Key-Value | Redis, Dynamo | Cache, sessions |
| Document | MongoDB | Flexible records, nested data |
| Column-family | Cassandra | Time-series, wide rows |
| Graph | Neo4j | Multi-hop traversals |

## 11. EER Mapping Strategies
| Strategy | Pros | Cons |
|---|---|---|
| Single-table inheritance | Simple, fewer joins | NULLs, constraints harder |
| Class-table inheritance | Clean constraints, no NULLs | Extra joins |
| Concrete-table inheritance | Simple when subclass known | Duplication |

## 12. Recovery (ARIES)
| Phase | Purpose |
|---|---|
| Analysis | Identify dirty pages, active txns |
| Redo | Reapply all from last checkpoint |
| Undo | Roll back losers |

## 13. Web DB Patterns
| Concern | Best Practice |
|---|---|
| SQL injection | Prepared statements |
| Pooling | Cap connections, health checks |
| Pagination | Keyset for large offsets |
| Caching | ETag/Redis; invalidate carefully |
| Least-privilege | Narrow DB roles per service |
