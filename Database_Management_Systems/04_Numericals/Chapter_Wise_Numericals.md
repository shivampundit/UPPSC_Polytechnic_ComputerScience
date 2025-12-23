# Chapter-Wise Numericals: DBMS

## Module 02 — ER/EER
- Identify weak entities and derive primary keys with owner keys
- Decide disjoint/overlapping and total/partial; map to relational
- Aggregation/category mapping; triggers/constraints for enforcement

## Module 03 — Relational Model & Theory
- FDs & Closure: compute X+, find candidate keys, minimal cover
- Decomposition: 3NF/BCNF decompositions; lossless join and dependency preservation (chase)
- Algebra: write RA for queries; push selections/projections; count operators

## Module 04 — SQL & Design
- Write SQL (joins, subqueries, windows); reason about equivalence and performance
- Index selection: composite order; estimate selectivity and plan shape
- Normalization numericals: from FDs to final normalized schema

## Module 05 — NoSQL
- Partition key choices for Cassandra; bucketization to avoid hot partitions
- Document embedding vs referencing; design for product/order/review
- Graph traversal counts and path constraints in Cypher

## Module 06 — Transactions & Concurrency
- Build precedence graphs; test conflict-serializability
- Deadlock detection from lock table (waits-for graph construction)
- Isolation phenomena identification from schedules; design fixes
- OCC validation checks; MVCC snapshot visibility cases

## Module 07 — Interfaces & Case Studies
- Estimate pool size (connections) from DB limits and concurrency
- Keyset vs offset pagination calculations; boundary conditions
- Compare vendor features; pick platform for workload profile

## Sample Problem Templates
1) FDs: Given R(A,B,C,D,E) and F={A→B, B→C, CD→E}, find all candidate keys and minimal cover.
2) Normalization: Decompose R(StudentID,CourseID,Semester,Grade,Dept) with FDs {(StudentID,CourseID,Semester)→Grade, CourseID→Dept} to BCNF.
3) Serializability: For schedule S of T1/T2/T3, draw precedence graph and conclude.
4) Deadlock: From lock requests, build waits-for graph and pick victim.
5) Cost: Compare seq scan vs index seek for predicate selectivity s; estimate total I/O cost.
6) Keyset pagination: Given last_key and sort order, write predicate and prove no duplicates/skips.
