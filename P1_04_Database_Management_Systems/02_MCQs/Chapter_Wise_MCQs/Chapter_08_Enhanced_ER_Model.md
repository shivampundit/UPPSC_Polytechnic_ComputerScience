# MCQs: Enhanced ER Model

## Level 1 — Basic
1) Specialization represents:
	A. Merging entities  B. Top-down refinement into subtypes  C. Relationships only  D. Attributes
	Answer: B
	Explanation: Specialization defines subclasses from superclass (e.g., Person → Student, Employee).

2) Generalization is:
	A. Bottom-up abstraction  B. Top-down  C. No inheritance  D. Relationship type
	Answer: A
	Explanation: Generalization combines similar entities into common superclass.

3) ISA relationship denotes:
	A. Association  B. "Is-a" inheritance  C. Many-to-many  D. Weak entity
	Answer: B
	Explanation: ISA connects subclass to superclass (Student ISA Person).

4) Disjoint specialization means:
	A. Overlap allowed  B. Entity belongs to at most one subclass  C. Multiple inheritance  D. No subclasses
	Answer: B
	Explanation: Disjoint (exclusive) enforces mutually exclusive subtypes.

5) Overlapping specialization allows:
	A. No overlap  B. Entity in multiple subclasses  C. Single inheritance only  D. No attributes
	Answer: B
	Explanation: Overlapping permits entity to belong to multiple subtypes simultaneously.

## Level 2 — Intermediate
6) Total specialization requires:
	A. Some entities not in subclasses  B. Every superclass entity in at least one subclass  C. No participation  D. Partial only
	Answer: B
	Explanation: Total (mandatory) participation means all superclass instances specialized.

7) Partial specialization allows:
	A. All in subclasses  B. Some superclass entities not specialized  C. Total only  D. No inheritance
	Answer: B
	Explanation: Partial permits superclass entities without subclass membership.

8) Category (union type) differs from specialization:
	A. No difference  B. Category has multiple superclasses  C. One superclass only  D. No inheritance
	Answer: B
	Explanation: Category represents union of different entity types (e.g., Owner = Person U Organization).

9) Attribute inheritance means:
	A. No sharing  B. Subclass inherits superclass attributes  C. New attributes only  D. No relationships
	Answer: B
	Explanation: Subclasses automatically have all superclass attributes plus their own.

10) Shared subclass (multiple inheritance):
	A. One parent  B. Inherits from multiple superclasses  C. No parents  D. Categories only
	Answer: B
	Explanation: Subclass can specialize from multiple superclasses (e.g., Teaching_Assistant from Student and Employee).

## Level 3 — Advanced
11) Mapping disjoint specialization to tables:
	A. Single table  B. One table per subclass + superclass OR one table per subclass only  C. No tables  D. Many-to-many
	Answer: B
	Explanation: Options include superclass table + subclass tables, or subclass tables with duplicated inherited attributes.

12) Notation for total disjoint specialization:
	A. Single line, d  B. Double line, d  C. No notation  D. Overlapping symbol
	Answer: B
	Explanation: Double line (total) with 'd' (disjoint) indicates mandatory exclusive participation.

13) Overlapping total specialization mapped as:
	A. Cannot map  B. Flags in superclass or type table  C. One table only  D. No mapping
	Answer: B
	Explanation: Boolean flags or separate type association table handle overlapping types.

14) Category key is:
	A. Surrogate key  B. Key of defining superclasses  C. No key  D. Foreign key only
	Answer: A
	Explanation: Category often uses surrogate key since union types may have different keys.

15) Aggregation treats:
	A. Entity only  B. Relationship as higher-level entity  C. Attribute  D. No abstraction
	Answer: B
	Explanation: Aggregation allows relationships to participate in other relationships.

16) Ternary relationship in EER can be:
	A. Binary only  B. Involves three entity types  C. No participation  D. Specialization
	Answer: B
	Explanation: Ternary relates three entities (e.g., Supplier-Part-Project).

17) Role names disambiguate:
	A. Nothing  B. Same entity in multiple capacities in relationship  C. Attributes  D. Keys
	Answer: B
	Explanation: Roles clarify when entity appears multiple times (e.g., Employee as Manager and Supervisee).

18) Derived attribute in EER:
	A. Stored  B. Computed from other attributes  C. Primary key  D. Foreign key
	Answer: B
	Explanation: Derived attributes are not stored but calculated (e.g., age from birthdate).

19) Mapping specialization single-table approach:
	A. No NULLs  B. One table with type discriminator and NULLs  C. Multiple tables  D. No mapping
	Answer: B
	Explanation: Single table includes all attributes; subclass-specific columns are NULL for others.

20) Mapping shared subclass (multiple inheritance):
	A. Simple  B. Complex; may duplicate inherited attributes or use multiple references  C. Not possible  D. One table
	Answer: B
	Explanation: Multiple inheritance requires careful design to avoid redundancy and maintain consistency.

21) Constraints in EER include:
	A. Disjoint/overlapping, total/partial  B. No constraints  C. Keys only  D. Relationships only
	Answer: A
	Explanation: EER adds specialization/generalization constraints beyond basic ER.

22) Union constraint on category ensures:
	A. No rule  B. Category entity comes from exactly one superclass  C. All superclasses  D. No participation
	Answer: B
	Explanation: Entity in category must be related to one defining superclass at a time.

23) EER diagram uses triangle for:
	A. Entity  B. Specialization/generalization hierarchy  C. Relationship  D. Attribute
	Answer: B
	Explanation: Triangle (ISA) symbol connects superclass to subclasses.

24) Composite attribute represented as:
	A. Simple  B. Hierarchy of sub-attributes  C. Key  D. Relationship
	Answer: B
	Explanation: Composite attributes decompose into constituent parts (e.g., Address → Street, City, Zip).

25) Weak entity in EER requires:
	A. Own key  B. Identifying relationship with owner  C. No attributes  D. Multiple owners always
	Answer: B
	Explanation: Weak entity depends on strong entity for identification; partial key + owner key forms full key.
