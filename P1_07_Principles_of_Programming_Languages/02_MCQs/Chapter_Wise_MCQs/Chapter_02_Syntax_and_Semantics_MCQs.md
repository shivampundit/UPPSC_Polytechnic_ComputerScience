# Chapter 02: Syntax & Semantics — MCQs

1) In a lexer, tokens are typically defined by:
- A. Context-free grammars
- B. Regular expressions
- C. Axioms
- D. Hoare triples
- Answer: B — Lexical structure is usually regular.

2) A context-free grammar (CFG) is used for:
- A. Tokenization
- B. Parsing structure of programs
- C. Type checking
- D. Garbage collection
- Answer: B — CFGs specify syntactic structure.

3) Ambiguity in a grammar means:
- A. Tokens cannot be recognized
- B. Multiple parse trees for the same string
- C. No start symbol exists
- D. The language is empty
- Answer: B — Ambiguous grammars permit different parses.

4) LL parsing is primarily:
- A. Bottom-up
- B. Top-down with predictive techniques
- C. Uses operator precedence only
- D. Not suitable for programming languages
- Answer: B — LL is top-down.

5) LR parsing is primarily:
- A. Top-down
- B. Bottom-up using shift-reduce methods
- C. Only for regular languages
- D. Unrelated to parse tables
- Answer: B — LR constructs rightmost derivations in reverse.

6) Short-circuit evaluation affects:
- A. Grammar ambiguity
- B. Lexical tokenization
- C. Expression semantics/side effects
- D. Type inference only
- Answer: C — Impacts runtime behavior of logical operators.

7) Operational semantics describe:
- A. Mathematical meaning via functions
- B. Program behavior via machine-like steps
- C. Correctness via pre/postconditions
- D. Token classes via regex
- Answer: B — Operational semantics model execution steps.

8) Denotational semantics map constructs to:
- A. Machine states
- B. Mathematical domains/functions
- C. Parse tables
- D. Stack frames
- Answer: B — Abstract meaning via mathematical objects.

9) Axiomatic semantics use:
- A. Hoare logic triples {P} C {Q}
- B. DFA state transitions
- C. Parse forests
- D. Heap allocation tables
- Answer: A — Correctness proofs through assertions.

10) Precedence and associativity rules primarily resolve:
- A. Type coercions
- B. Parsing conflicts for expressions
- C. Linking order
- D. VM bytecode formats
- Answer: B — Disambiguate expression parses.

11) Attribute grammars are useful for:
- A. Code generation only
- B. Decorating parse trees with semantic info (types/scopes)
- C. Tokenizing identifiers
- D. Choosing JIT strategies
- Answer: B — Attributes enrich syntactic trees with semantics.

12) A recursive-descent parser is:
- A. Table-driven LR parser
- B. Handwritten top-down parser using mutually recursive functions
- C. NFA-based token recognizer
- D. SSA-based IR builder
- Answer: B — Common for simple LL grammars.
