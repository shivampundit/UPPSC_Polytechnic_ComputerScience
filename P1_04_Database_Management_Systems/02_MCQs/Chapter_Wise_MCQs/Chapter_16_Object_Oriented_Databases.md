# MCQs: Object-Oriented Databases

## Level 1 — Basic
1) Object-Oriented Database (OODB) extends relational with:
	A. Only tables  B. Classes, inheritance, methods  C. Hierarchies  D. No extensions
	Answer: B
	Explanation: OODB adds OOP concepts like encapsulation, inheritance, polymorphism.

2) Encapsulation in OODB means:
	A. No data hiding  B. Data and methods bundled in objects  C. Tables only  D. No objects
	Answer: B
	Explanation: Objects hide internal state, exposing behavior through methods.

3) Object Identity (OID) provides:
	A. Primary key  B. Unique system-generated identifier  C. Foreign key  D. Attribute
	Answer: B
	Explanation: OID distinguishes objects independent of attribute values.

4) Inheritance allows:
	A. No sharing  B. Subclass to inherit attributes and methods from superclass  C. Composition only  D. No hierarchy
	Answer: B
	Explanation: Subclasses extend or override superclass behavior.

5) Polymorphism enables:
	A. Single method signature  B. Method overriding, same interface different implementations  C. No methods  D. Static only
	Answer: B
	Explanation: Subclasses can provide specialized implementations of inherited methods.

## Level 2 — Intermediate
6) Complex types in OODB include:
	A. Integers only  B. Sets, lists, structs, nested objects  C. Primitives only  D. No types
	Answer: B
	Explanation: OODB supports rich type systems beyond relational atomic values.

7) Object Database Management Group (ODMG) defined:
	A. Relational standard  B. Standard for OODB (ODL, OQL)  C. NoSQL  D. No standards
	Answer: B
	Explanation: ODMG created Object Definition Language and Object Query Language.

8) ODL (Object Definition Language) is analogous to:
	A. DML  B. DDL for defining object schemas  C. DQL  D. TCL
	Answer: B
	Explanation: ODL specifies classes, attributes, relationships, methods.

9) OQL (Object Query Language) resembles:
	A. Procedural code  B. SQL with object extensions  C. Assembly  D. No queries
	Answer: B
	Explanation: OQL is declarative, supports path expressions and method invocations.

10) Impedance mismatch addressed by OODB:
	A. Exacerbated  B. Reduced by aligning database and application object models  C. No change  D. Irrelevant
	Answer: B
	Explanation: Direct object persistence reduces translation overhead.

## Level 3 — Advanced
11) Object-Relational Database (ORDB):
	A. Pure OO  B. Relational extended with OO features (user-defined types, inheritance)  C. NoSQL  D. Hierarchical
	Answer: B
	Explanation: ORDB (e.g., PostgreSQL) adds objects to relational foundation.

12) ORDB advantages over pure OODB:
	A. No advantages  B. Leverages mature relational engines, SQL compatibility  C. Weaker  D. No objects
	Answer: B
	Explanation: ORDB preserves relational strengths while adding OO capabilities.

13) User-Defined Types (UDT) in ORDB:
	A. Built-in only  B. Custom complex types with attributes and methods  C. No types  D. Primitives only
	Answer: B
	Explanation: UDTs allow defining rich domain-specific types (e.g., Address, GeoPoint).

14) Table inheritance in PostgreSQL:
	A. Not supported  B. Child tables inherit parent columns  C. Only views  D. No hierarchy
	Answer: B
	Explanation: CREATE TABLE child () INHERITS (parent) creates subclass tables.

15) Nested tables/collections in ORDB:
	A. Not allowed  B. Attributes can be sets or arrays of complex types  C. Flat only  D. No nesting
	Answer: B
	Explanation: Allows multivalued attributes beyond 1NF.

16) Method invocation in OQL:
	A. No methods  B. objectName.method() within queries  C. SQL only  D. Not supported
	Answer: B
	Explanation: OQL permits calling object methods directly in query expressions.

17) Path expressions in OQL navigate:
	A. No navigation  B. Object references and compositions  C. Tables only  D. No paths
	Answer: B
	Explanation: Example: person.address.city traverses nested objects.

18) OODB persistence strategies include:
	A. Manual only  B. Automatic (transparent), explicit (manual save)  C. No persistence  D. Memory only
	Answer: B
	Explanation: Transparent persistence handles saving automatically; explicit requires commit.

19) Object versioning in OODB:
	A. Not supported  B. Maintains multiple versions of objects for history  C. Single version  D. No changes
	Answer: B
	Explanation: Useful for configuration management and auditing.

20) Complex object retrieval cost:
	A. Always fast  B. Can be expensive due to deep graph traversals  C. No cost  D. Constant
	Answer: B
	Explanation: Following object references may require multiple I/Os; clustering helps.

21) ORM (Object-Relational Mapping) tools like Hibernate:
	A. OODB only  B. Map objects to relational tables transparently  C. NoSQL  D. No mapping
	Answer: B
	Explanation: ORM bridges application objects and relational database tables.

22) Lazy loading in ORM:
	A. Loads all data  B. Defers loading related objects until accessed  C. No loading  D. Eager always
	Answer: B
	Explanation: Lazy loading reduces initial query overhead but may cause N+1 problems.

23) N+1 query problem occurs when:
	A. Single query  B. One query for list, N queries for related objects  C. No issue  D. Optimized
	Answer: B
	Explanation: Naive lazy loading executes many queries; eager fetch or joins fix it.

24) OODB standards adoption:
	A. Universal  B. Limited; relational and ORM dominate  C. Mandatory  D. No relational use
	Answer: B
	Explanation: OODB niche; most systems use RDBMS with ORM or ORDB features.

25) Object caching in OODB:
	A. Not possible  B. Maintains in-memory cache of objects across transactions  C. No benefit  D. Disk only
	Answer: B
	Explanation: Caching reduces database round-trips, improving performance.
