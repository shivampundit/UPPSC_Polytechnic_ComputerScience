# MCQs: Relational Data Model and Language

## Level 1 — Basic
1) A relation is:
	A. Function  B. Table with rows and columns  C. Hierarchy  D. Graph
	Answer: B
	Explanation: Relation is mathematical term for table in relational model.

2) Tuple refers to:
	A. Column  B. Row in a relation  C. Table  D. Key
	Answer: B
	Explanation: Tuple is ordered set of attribute values representing one record.

3) Attribute represents:
	A. Row  B. Column in a relation  C. Table  D. Database
	Answer: B
	Explanation: Attribute is named property with domain of allowable values.

4) Domain defines:
	A. Table name  B. Set of allowable values for attribute  C. Relationship  D. Transaction
	Answer: B
	Explanation: Domain specifies data type and valid range (e.g., integers 1-100).

5) Cardinality of relation is:
	A. Number of attributes  B. Number of tuples  C. Number of tables  D. Key size
	Answer: B
	Explanation: Cardinality counts rows; degree counts columns.

## Level 2 — Intermediate
6) Degree of relation indicates:
	A. Number of tuples  B. Number of attributes  C. Key count  D. Database size
	Answer: B
	Explanation: Degree is arity—number of columns in relation.

7) Candidate key is:
	A. Any attributes  B. Minimal superkey  C. Foreign key  D. Non-unique
	Answer: B
	Explanation: Candidate key uniquely identifies tuples with no redundant attributes.

8) Primary key constraint enforces:
	A. Duplicates allowed  B. Uniqueness and NOT NULL  C. Any values  D. Foreign keys
	Answer: B
	Explanation: Primary key must be unique and non-null for each tuple.

9) Alternate key is:
	A. Primary key  B. Candidate key not chosen as primary  C. Foreign key  D. No constraint
	Answer: B
	Explanation: Other candidate keys become alternate keys.

10) Foreign key references:
	A. Any attribute  B. Primary key of another relation  C. No relation  D. Self only
	Answer: B
	Explanation: Foreign key establishes referential integrity by linking to primary key.

## Level 3 — Advanced
11) Superkey is:
	A. Minimal key  B. Any set of attributes uniquely identifying tuples  C. Foreign key  D. No uniqueness
	Answer: B
	Explanation: Superkey may contain extra attributes beyond minimal candidate key.

12) Entity integrity rule states:
	A. Foreign keys not null  B. Primary key attributes cannot be NULL  C. All unique  D. No constraints
	Answer: B
	Explanation: Primary key must identify each tuple; NULLs disallowed.

13) Referential integrity requires:
	A. Uniqueness  B. Foreign key value exists in referenced primary key or is NULL  C. No NULLs  D. No relationships
	Answer: B
	Explanation: Ensures consistency across related tables.

14) Atomic values in 1NF mean:
	A. Composite attributes allowed  B. Each attribute contains single value  C. Sets allowed  D. Nested relations
	Answer: B
	Explanation: First Normal Form prohibits multivalued and composite attributes.

15) Relational algebra is:
	A. Declarative  B. Procedural, operations on relations  C. GUI-based  D. No operations
	Answer: B
	Explanation: Algebra defines operations (σ, π, ⨝) specifying how to derive results.

16) Relational calculus is:
	A. Procedural  B. Declarative, specifies what, not how  C. Assembly language  D. No queries
	Answer: B
	Explanation: Calculus (TRC, DRC) describes desired result; optimizer determines execution.

17) Codd's rules for relational model include:
	A. No rules  B. Information rule (all data in tables), access rule (via key), etc.  C. Only SQL  D. No constraints
	Answer: B
	Explanation: Codd defined 12 rules characterizing true relational systems.

18) Closure of attributes X+ includes:
	A. X only  B. All attributes functionally determined by X  C. No attributes  D. Primary key only
	Answer: B
	Explanation: Closure finds all attributes derivable from X using functional dependencies.

19) Functional dependency X → Y means:
	A. Y determines X  B. X uniquely determines Y  C. No relationship  D. Many-to-many
	Answer: B
	Explanation: Given X value, Y value is uniquely determined.

20) Anomalies in poor design include:
	A. None  B. Insertion, deletion, update anomalies  C. Efficiency only  D. No issues
	Answer: B
	Explanation: Redundancy causes anomalies; normalization reduces them.

21) Lossless join decomposition ensures:
	A. Data loss  B. Natural join reconstructs original relation  C. No joins  D. Information loss
	Answer: B
	Explanation: Decomposition preserves all information; no spurious tuples.

22) Dependency preservation means:
	A. FDs lost  B. All FDs enforceable on decomposed relations  C. No constraints  D. Join required
	Answer: B
	Explanation: Constraints can be checked within individual relations, not requiring joins.

23) Inclusion dependency is:
	A. Functional dependency  B. Constraint that one relation's attributes subset of another's  C. No relation  D. Join condition
	Answer: B
	Explanation: Example: Foreign key inclusion in referenced primary key.

24) Multi-valued dependency X →→ Y means:
	A. Functional dependency  B. Y values independent of other attributes given X  C. No dependency  D. Single value
	Answer: B
	Explanation: MVD indicates independent multi-valued facts about X.

25) Natural join implicitly joins on:
	A. No attributes  B. All common attribute names  C. Primary keys only  D. Foreign keys only
	Answer: B
	Explanation: Natural join equates attributes with same name and projects out duplicates.
