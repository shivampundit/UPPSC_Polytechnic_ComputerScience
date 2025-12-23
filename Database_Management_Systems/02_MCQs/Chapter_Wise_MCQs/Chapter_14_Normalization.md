# MCQs: Normalization

## Level 1 — Basic
1) BCNF requires:
	A. No partial dependency  B. All determinants are superkeys  C. No transitive dependency  D. Atomic attributes only
	Answer: B
	Explanation: In BCNF, every functional dependency X → Y has X as superkey.

2) Attribute closure helps find:
	A. Minimal cover  B. Candidate keys  C. MVDs  D. Joins only
	Answer: B
	Explanation: Compute X+ to test if X determines all attributes (is a key).

3) Lossless decomposition test uses:
	A. Precedence graph  B. Chase test or join dependency  C. Buffer manager  D. Catalog stats
	Answer: B
	Explanation: Chase algorithm or FD analysis verifies lossless join property.

4) Minimal cover removes:
	A. Redundant attributes and FDs  B. Keys  C. Indexes  D. Relations
	Answer: A
	Explanation: Minimal cover eliminates extraneous attributes and redundant dependencies.

5) 3NF allows dependencies where:
	A. RHS is prime attribute  B. LHS is prime attribute  C. Any dependency  D. No dependencies
	Answer: A
	Explanation: 3NF permits X → A if X is superkey or A is prime attribute.

## Level 2 — Intermediate
6) 1NF requires:
	A. Composite attributes  B. Atomic values, no repeating groups  C. Nested relations  D. Multivalued
	Answer: B
	Explanation: First Normal Form prohibits non-atomic and multivalued attributes.

7) 2NF eliminates:
	A. Transitive dependencies  B. Partial dependencies on candidate keys  C. All dependencies  D. No anomalies
	Answer: B
	Explanation: 2NF removes partial dependencies (non-prime attribute dependent on part of key).

8) Transitive dependency removed in:
	A. 1NF  B. 2NF  C. 3NF  D. 4NF
	Answer: C
	Explanation: 3NF eliminates transitive dependencies (A → B, B → C).

9) 4NF addresses:
	A. Functional dependencies  B. Multi-valued dependencies  C. Join dependencies  D. Partial dependencies
	Answer: B
	Explanation: 4NF removes non-trivial MVDs not implied by candidate keys.

10) Dependency preservation means:
	A. FDs lost  B. All FDs checkable on individual relations  C. Join required  D. No constraints
	Answer: B
	Explanation: Constraints enforceable without joins across decomposed tables.

## Level 3 — Advanced
11) Armstrong's Axioms include:
	A. No rules  B. Reflexivity, Augmentation, Transitivity  C. Joins only  D. Random
	Answer: B
	Explanation: Foundational inference rules for deriving FDs.

12) Decomposition into BCNF:
	A. Always dependency-preserving  B. Lossless but may lose dependency preservation  C. Never lossless  D. No decomposition
	Answer: B
	Explanation: BCNF decomposition guaranteed lossless but not always dependency-preserving.

13) 3NF synthesis algorithm:
	A. Cannot synthesize  B. Creates minimal 3NF schema with dependency preservation  C. BCNF only  D. No algorithm
	Answer: B
	Explanation: 3NF synthesis ensures lossless and dependency-preserving decomposition.

14) Spurious tuples result from:
	A. Lossless join  B. Lossy decomposition  C. Normalization  D. Keys
	Answer: B
	Explanation: Poor decomposition creates fake tuples on rejoining.

15) 5NF (PJNF) deals with:
	A. Functional dependencies  B. Join dependencies  C. MVDs  D. Keys only
	Answer: B
	Explanation: Fifth Normal Form eliminates join dependencies not implied by candidate keys.
