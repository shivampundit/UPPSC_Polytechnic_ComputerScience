# Chapter 02: Syntax & Semantics — MCQs

**Q1.** In a lexer, tokens are typically defined by:
A. Context-free grammars  
B. Regular expressions  
C. Axioms  
D. Hoare triples

Correct Answer: B  
Explanation: Lexical structure is usually regular.

**Q2.** A context-free grammar (CFG) is used for:
A. Tokenization  
B. Parsing structure of programs  
C. Type checking  
D. Garbage collection

Correct Answer: B  
Explanation: CFGs specify syntactic structure.

**Q3.** Ambiguity in a grammar means:
A. Tokens cannot be recognized  
B. Multiple parse trees for the same string  
C. No start symbol exists  
D. The language is empty

Correct Answer: B  
Explanation: Ambiguous grammars permit different parses.

**Q4.** LL parsing is primarily:
A. Bottom-up  
B. Top-down with predictive techniques  
C. Uses operator precedence only  
D. Not suitable for programming languages

Correct Answer: B  
Explanation: LL is top-down.

**Q5.** LR parsing is primarily:
A. Top-down  
B. Bottom-up using shift-reduce methods  
C. Only for regular languages  
D. Unrelated to parse tables

Correct Answer: B  
Explanation: LR constructs rightmost derivations in reverse.

**Q6.** Short-circuit evaluation affects:
A. Grammar ambiguity  
B. Lexical tokenization  
C. Expression semantics/side effects  
D. Type inference only

Correct Answer: C  
Explanation: Impacts runtime behavior of logical operators.

**Q7.** Operational semantics describe:
A. Mathematical meaning via functions  
B. Program behavior via machine-like steps  
C. Correctness via pre/postconditions  
D. Token classes via regex

Correct Answer: B  
Explanation: Operational semantics model execution steps.

**Q8.** Denotational semantics map constructs to:
A. Machine states  
B. Mathematical domains/functions  
C. Parse tables  
D. Stack frames

Correct Answer: B  
Explanation: Abstract meaning via mathematical objects.

**Q9.** Axiomatic semantics use:
A. Hoare logic triples {P} C {Q}  
B. DFA state transitions  
C. Parse forests  
D. Heap allocation tables

Correct Answer: A  
Explanation: Correctness proofs through assertions.

**Q10.** Precedence and associativity rules primarily resolve:
A. Type coercions  
B. Parsing conflicts for expressions  
C. Linking order  
D. VM bytecode formats

Correct Answer: B  
Explanation: Disambiguate expression parses.

**Q11.** Left recursion in LL grammars must be:
A. Kept  
B. Eliminated or factored  
C. Added to avoid ambiguity  
D. Converted to right recursion only for LR

Correct Answer: B  
Explanation: LL parsers can’t handle left recursion directly.

**Q12.** FIRST/FOLLOW sets are used in:
A. LR(1) item construction  
B. LL(1) parsing table construction  
C. NFA to DFA conversion  
D. Register allocation

Correct Answer: B  
Explanation: Predictive parsing needs FIRST/FOLLOW to choose productions.

**Q13.** Shift/reduce conflicts arise when parser must:
A. Choose between two shifts  
B. Choose shift vs reduce  
C. Choose between two reduces  
D. None; LR never conflicts

Correct Answer: B  
Explanation: Conflicts resolved via precedence/associativity.

**Q14.** Attribute grammars support:
A. Inherited and synthesized attributes  
B. Only synthesized attributes  
C. Only inherited attributes  
D. Neither

Correct Answer: A  
Explanation: Attributes flow up and down the parse tree.

**Q15.** Denotational compositionality means:
A. Meaning of a whole is built from meanings of parts  
B. Grammar is left-factored  
C. Parser is recursive  
D. SSA is used

Correct Answer: A  
Explanation: Central property for modular semantics.

**Q16.** Big-step semantics relates:
A. Initial to final states in one relation  
B. Tokens to lexemes  
C. Types to values  
D. CFGs to DFAs

Correct Answer: A  
Explanation: Big-step evaluates to a result directly.

**Q17.** Context sensitivity often required for:
A. Matching parentheses  
B. Typedef vs variable disambiguation  
C. Tokenizing numbers  
D. Operator precedence

Correct Answer: B  
Explanation: Semantic phase uses symbol tables to resolve.

**Q18.** Parser generators (Yacc/Bison) primarily build:
A. LL parsers  
B. LR-family parsers  
C. NFA matchers  
D. Abstract interpreters

Correct Answer: B  
Explanation: Yacc-style tools produce LALR(1)/LR parsers.

**Q19.** A grammar is LL(1) if:
A. It has at most one token of lookahead for decisions  
B. It is left-recursive  
C. It has no nullable productions  
D. It is ambiguous

Correct Answer: A  
Explanation: LL(1) uses single lookahead to pick productions.

**Q20.** Operator-precedence parsing handles:
A. General CFGs  
B. Expression grammars with precedence tables  
C. Regular languages only  
D. Type inference rules

Correct Answer: B  
Explanation: Good for arithmetic/boolean expression parsing.
