# MCQs: ER/EER Modeling

## Level 1 — Basic
1) A weak entity requires:
	A. Composite attributes  B. Identifying relationship  C. Surrogate key  D. Disjoint specialization
	Answer: B
	Explanation: Weak entities depend on an owner via identifying relationship.

2) Cardinality M:N means:
	A. One-to-many  B. Many-to-many  C. Many-to-one  D. One-to-one
	Answer: B
	Explanation: Each entity can relate to many of the other and vice versa.

3) Total participation indicates:
	A. Optional membership  B. Mandatory membership  C. Overlapping categories  D. Composite keys only
	Answer: B
	Explanation: Every instance of the entity participates in the relationship.

4) Derived attribute example:
	A. DateOfBirth  B. Age  C. Name  D. RollNo
	Answer: B
	Explanation: Age can be computed from DateOfBirth and current date.

5) ER diamonds represent:
	A. Entities  B. Attributes  C. Relationships  D. Keys
	Answer: C
	Explanation: Entities are rectangles; relationships are diamonds.

6) Multivalued attributes are drawn as:
	A. Double oval  B. Dashed oval  C. Rectangle  D. Diamond
	Answer: A
	Explanation: Double ovals denote multivalued attributes.

7) Key attribute in ER is:
	A. Underlined  B. Bold  C. Dashed  D. Double rectangle
	Answer: A
	Explanation: Underline indicates key attribute.

8) Participation constraint notations include:
	A. Single/double line  B. Arrow  C. Double rectangle  D. Triangle
	Answer: A
	Explanation: Double line for total, single for partial.

## Level 2 — Intermediate
9) EER specialization disjointness means:
	A. Instance can be in multiple subclasses  B. Instance in at most one subclass  C. Total participation only  D. Overlap only
	Answer: B
	Explanation: Disjoint prohibits overlapping membership.

10) Overlapping specialization allows:
	A. Multiple subclass membership  B. No subclass membership  C. Exactly one subclass  D. Weak entities only
	Answer: A
	Explanation: An entity may appear in multiple subclasses.

11) Total specialization implies:
	A. Every superclass instance appears in ≥1 subclass  B. Only some appear  C. Disjointness  D. Weakness
	Answer: A
	Explanation: Total = mandatory coverage by subclasses.

12) Mapping M:N to relational schema produces:
	A. Two tables only  B. An associative (bridge) table with FKs  C. One merged table  D. No table
	Answer: B
	Explanation: Junction table holds pairs and relationship attributes.

13) Aggregation models:
	A. Relationship as an entity  B. Attribute as a relationship  C. Weak entity  D. Surrogate key
	Answer: A
	Explanation: Treat a relationship as higher-level entity.

14) Category (union) subtype is a subclass of:
	A. One superclass  B. Two or more superclasses from different entity sets  C. Attributes  D. Weak entities only
	Answer: B
	Explanation: Category combines superclasses from distinct sets.

15) Weak entity identification requires:
	A. Partial key + owner key  B. Surrogate only  C. Composite attributes only  D. No key
	Answer: A
	Explanation: Weak entity’s primary key includes owner’s key.

16) To enforce disjointness in relational mapping:
	A. Single table with discriminator  B. Multiple tables with triggers/checks  C. Both possible  D. Not enforceable
	Answer: C
	Explanation: Either pattern can encode disjointness.

## Level 3 — Advanced
17) Choose mapping for {partial, overlapping} specialization to minimize NULLs:
	A. Single-table inheritance  B. Class-table inheritance  C. Concrete table only  D. EAV model
	Answer: B
	Explanation: Class-table avoids NULLs and supports overlaps via multiple rows.

18) Aggregation relational mapping often requires:
	A. No new keys  B. Surrogate key for the relationship instance  C. Single-table only  D. No FKs
	Answer: B
	Explanation: Treat relationship instance as identifiable row.

19) For category Owner = Person ∪ Company, you enforce membership by:
	A. One FK  B. Two conditional FKs via checks/triggers  C. No FK  D. Composite key only
	Answer: B
	Explanation: Type-based FK to appropriate table enforces union semantics.

20) Total specialization enforcement without triggers:
	A. Impossible  B. Use deferred unique indexes/constraints across subclass tables  C. Only with views  D. Only with procedures
	Answer: B
	Explanation: Deferrable constraints can ensure at least one subclass row.

21) Mapping M:N with attributes requires:
	A. Add columns to either side  B. Associative table including attributes  C. Ignore attributes  D. Weak entity only
	Answer: B
	Explanation: Relationship attributes live in the bridge table.

22) EER with multiple inheritance needs:
	A. Careful name resolution and shared keys  B. Only surrogate keys  C. No keys  D. Natural keys only
	Answer: A
	Explanation: Attributes overlap and identity must be handled.

23) Derived attributes in relational mapping should be:
	A. Stored always  B. Never stored  C. Stored when expensive to compute and consistent  D. Random
	Answer: C
	Explanation: Trade storage vs compute; maintain consistency.

24) To prevent orphan weak entities:
	A. ON DELETE CASCADE from owner  B. No FKs  C. READ UNCOMMITTED  D. Triggers only
	Answer: A
	Explanation: Cascading delete maintains referential integrity.
