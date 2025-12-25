# Syllabus Mapping: Database Management Systems

## 1. Objective
Map learning outcomes to modules, chapters, skills, and assessments to ensure comprehensive coverage and measurable mastery aligned with UPPSC Polytechnic Lecturer CS requirements.

## 2. Module → Chapter Coverage
| Module | Chapters | Topics |
|---|---|---|
| 01 | 01–06 | DBMS vs File System, Concepts & Architecture, Data Models, Schemas, Independence, DDL/DML, Interfaces, Overall Structure |
| 02 | 07–08 | ER Modeling, Enhanced EER (specialization/generalization, aggregation), mapping to relational |
| 03 | 09–12 | Relational Model, Algebra, Relational Calculus, Tuple/Domain Calculus |
| 04 | 13–14 | SQL (DDL/DML/DQL/DCL/TCL), Views, Indexes, Normalization & Design |
| 05 | 15–16 | NoSQL (KV, Document, Column, Graph), Object-Oriented Databases |
| 06 | 17–18 | Transaction Processing, Concurrency Control (2PL/MVCC/Timestamps), Recovery |
| 07 | 19–20 | Web Interfaces to DBMS, Commercial DBMS Case Studies |

## 3. Chapter → Learning Outcomes (LOs)
- Chapter 01–06: Explain DBMS motivations; differentiate schemas/instances; classify data models; describe storage/buffer/indexing basics; use DDL vs DML appropriately.
- Chapter 07–08: Draw ER/EER diagrams with correct participation/cardinality; map EER to relational tables; reason about specialization strategies.
- Chapter 09–12: Formalize queries in Algebra and Calculus; prove safety; translate between Algebra and (T|D)RC; understand equivalence.
- Chapter 13–14: Write SQL with joins, subqueries, aggregation; define constraints; create views; design schemas using FDs and normalize to (B)CNF.
- Chapter 15–16: Select suitable NoSQL models; design document/graph/column schemas; articulate CAP/BASE; compare OODBMS vs ORDBMS.
- Chapter 17–18: Analyze schedules; detect anomalies; apply 2PL/MVCC/timestamp ordering; outline ARIES phases; design for isolation and performance.
- Chapter 19–20: Build secure DB-backed endpoints; use ORMs/JDBC; evaluate vendor features; recommend DBMS for OLTP vs OLAP vs graph workloads.

## 4. Skills Matrix
| Skill | Chapters | Proficiency |
|---|---|---|
| Conceptual Modeling (ER/EER) | 07–08 | Draw, validate, map |
| Relational Theory | 09–12 | RA/RC fluency, safety, equivalence |
| SQL Programming | 13–14 | DDL/DML, joins, views, indexes |
| Schema Design | 14 | FDs, closure, minimal cover, BCNF/3NF |
| Transactions & CC | 17–18 | ACID, 2PL, MVCC, deadlocks |
| Recovery | 17 | WAL, checkpoints, ARIES phases |
| NoSQL Modeling | 15 | Partitioning, denormalization, CAP |
| Web Integration | 19 | JDBC/ORM, prepared statements, security |

## 5. Assessment Plan
- MCQs (Chapter-wise): Foundational recall and conceptual clarity
- Numericals: FDs/closure, normal forms, schedule graphs, cost estimates
- Short Answers: Design trade-offs, CC strategies, index selection
- Mini-Project: Small CRUD web app with SQL schema, indexes, and testing

## 6. Mapping to Assessments
| Chapter Group | Assessment Types |
|---|---|
| 01–06 | MCQs, short answers on DBMS vs files, architecture |
| 07–08 | ER/EER drawing + mapping exercises |
| 09–12 | Algebra/Calculus translation and safety proofs (short) |
| 13–14 | SQL coding tasks, normalization numericals |
| 15–16 | Case-based selection of NoSQL/OODBMS |
| 17–18 | Serializability graphs, deadlock detection, ARIES outline |
| 19–20 | Endpoint design, secure query patterns, vendor features |

## 7. Cross-links to Revision & Practice
- Each chapter produces: definitions list, diagram description, flowchart, and table rows for summaries
- Practice sets: progressive questions (basic → advanced), matching the three MCQ levels
- Numericals: consolidated scenarios spanning design, CC, and cost estimation

## 8. Notes
- All SQL examples use parameterized queries; avoid string concatenation
- Prefer standard SQL where possible; call out vendor specifics explicitly
- Include ASCII diagrams and minimal runnable snippets for clarity

## 9. Outcome
By the end, students can model, design, implement, and tune transactional applications backed by robust database systems while evaluating modern alternatives for specific use cases.
