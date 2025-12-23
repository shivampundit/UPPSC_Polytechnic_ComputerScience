# Tricks, Tips, and Common Mistakes: DBMS

- Avoid transitive dependencies when targeting 3NF/BCNF.
- Prefer prepared statements; never concatenate user input.
- Push selections and projections early in RA and SQL.
- Check lossless decomposition; dependency preservation matters for enforcement.
- Understand isolation anomalies: dirty reads, non-repeatable, phantoms.
- Index design: choose selective columns; beware write-heavy workloads.
- NoSQL modeling: denormalize thoughtfully; choose partition keys carefully.
