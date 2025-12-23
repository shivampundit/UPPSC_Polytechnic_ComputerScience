# MCQs: Data Models, Schema, and Instances

## Level 1 — Basic
1) A schema defines:
	A. Current data values  B. Database structure  C. Transactions  D. Queries
	Answer: B
	Explanation: Schema describes the design and structure, while instances hold actual data.

2) An instance represents:
	A. Database structure  B. Data at a specific time  C. Constraints only  D. Schema evolution
	Answer: B
	Explanation: Instance is the collection of data stored in the database at a particular moment.

3) The relational model organizes data as:
	A. Trees  B. Graphs  C. Tables  D. Lists
	Answer: C
	Explanation: Relational model uses tables (relations) with rows and columns.

4) In hierarchical model, each record has:
	A. Multiple parents  B. Single parent  C. No parent  D. Circular references
	Answer: B
	Explanation: Hierarchical model enforces tree structure with one parent per child.

5) Network model allows:
	A. Only 1:1 relationships  B. Tree structure only  C. Many-to-many relationships  D. No relationships
	Answer: C
	Explanation: Network model uses DBTG set construct to support M:N relationships.

## Level 2 — Intermediate
6) Three-schema architecture includes:
	A. Physical, Logical, View  B. External, Conceptual, Internal  C. File, Table, Query  D. Client, Server, Network
	Answer: B
	Explanation: Three levels are external (views), conceptual (logical), and internal (physical).

7) Schema evolution allows:
	A. Changing data values  B. Modifying structure without losing data  C. Query optimization  D. Transaction rollback
	Answer: B
	Explanation: Schema can be updated (e.g., add column) while preserving existing data.

8) A domain in relational model specifies:
	A. Table name  B. Set of allowable values for attribute  C. Primary key  D. Foreign key
	Answer: B
	Explanation: Domain defines the data type and valid value range for an attribute.

9) Object-oriented model extends relational by adding:
	A. Only tables  B. Classes, inheritance, methods  C. Hierarchies only  D. Network pointers
	Answer: B
	Explanation: OO model incorporates encapsulation, inheritance, and complex types.

10) Semi-structured data model is used in:
	A. Strict schemas only  B. XML, JSON documents  C. Hierarchical only  D. Network model
	Answer: B
	Explanation: Semi-structured allows flexible, self-describing data without rigid schema.

## Level 3 — Advanced
11) Data independence means:
	A. No constraints  B. Schema changes don't affect applications  C. No relationships  D. Manual queries only
	Answer: B
	Explanation: Physical/logical independence isolates schema levels from each other.

12) Entity integrity constraint requires:
	A. Foreign keys not null  B. Primary key not null and unique  C. All attributes unique  D. No constraints
	Answer: B
	Explanation: Primary key must uniquely identify tuples and cannot be null.

13) Referential integrity ensures:
	A. Uniqueness  B. Foreign key references valid primary key  C. No duplicates  D. Null allowed everywhere
	Answer: B
	Explanation: FK values must exist in referenced table's PK or be null (if allowed).

14) In hierarchical model, accessing child without parent requires:
	A. Direct access  B. Root-to-leaf traversal  C. Join operation  D. Hash lookup
	Answer: B
	Explanation: Must navigate from root down the tree hierarchy.

15) Network model advantage over hierarchical:
	A. Simpler structure  B. Supports many-to-many directly  C. Faster always  D. No pointers
	Answer: B
	Explanation: Network model handles M:N relationships without duplication.

16) Conceptual schema describes:
	A. Storage details  B. Logical structure of entire database  C. User views only  D. Physical files
	Answer: B
	Explanation: Conceptual level defines entities, relationships, constraints.

17) Internal schema specifies:
	A. User views  B. Logical design  C. Physical storage structures  D. SQL queries
	Answer: C
	Explanation: Internal schema describes how data is physically stored (files, indexes).

18) Schema modification that adds attribute with default:
	A. Requires table rebuild  B. Can be done efficiently  C. Loses all data  D. Not possible
	Answer: B
	Explanation: Most DBMS support adding nullable or defaulted columns without full rebuild.

19) Temporal data model adds:
	A. Spatial coordinates  B. Time dimensions to track history  C. Network topology  D. Hierarchies
	Answer: B
	Explanation: Temporal models maintain valid-time and transaction-time for historical queries.

20) NoSQL document stores use schema:
	A. Strict relational  B. Hierarchical trees  C. Flexible/schema-on-read  D. Network only
	Answer: C
	Explanation: Document databases allow schema flexibility, validating on read or write as needed.

21) Logical data independence protects:
	A. Physical changes from applications  B. Conceptual changes from external views  C. Queries from indexes  D. Nothing
	Answer: B
	Explanation: Views abstract away conceptual schema modifications.

22) Physical data independence allows changing:
	A. Table definitions  B. Storage layout without logical changes  C. Constraints  D. Data values
	Answer: B
	Explanation: Index/storage alterations don't affect conceptual or external schemas.

23) A surrogate key is:
	A. Natural key  B. System-generated identifier  C. Foreign key  D. Composite key
	Answer: B
	Explanation: Surrogate keys (e.g., auto-increment IDs) are artificial, not derived from data.

24) In ER model, schema is represented by:
	A. Instances  B. Entities, relationships, attributes  C. SQL queries  D. Transactions
	Answer: B
	Explanation: ER diagram captures conceptual schema as entities and relationships.

25) A weak entity requires:
	A. Own primary key  B. Identifying relationship with owner  C. No foreign keys  D. Multiple parents
	Answer: B
	Explanation: Weak entity depends on owner entity for identification.
