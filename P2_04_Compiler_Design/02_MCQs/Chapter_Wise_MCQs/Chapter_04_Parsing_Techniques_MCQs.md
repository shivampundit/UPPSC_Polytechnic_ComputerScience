
# Chapter 04: Parsing Techniques - MCQs

### 1. Which of the following is a top-down parsing technique?
A) LR parsing  
B) SLR parsing  
C) LL parsing  
D) LALR parsing  
**Answer:** C) LL parsing

### 2. In recursive descent parsing, which of the following is true?
A) It can handle left-recursive grammars easily  
B) It uses a set of recursive procedures for each non-terminal  
C) It is a bottom-up parser  
D) It always requires backtracking  
**Answer:** B) It uses a set of recursive procedures for each non-terminal

### 3. Which parser reads input from left to right and constructs a rightmost derivation in reverse?
A) LL parser  
B) LR parser  
C) Recursive descent parser  
D) Operator precedence parser  
**Answer:** B) LR parser

### 4. What is the main advantage of LALR parsers over SLR parsers?
A) Simpler implementation  
B) Can handle a larger class of grammars  
C) Faster parsing speed  
D) Less memory usage  
**Answer:** B) Can handle a larger class of grammars

### 5. Which of the following is NOT a bottom-up parsing technique?
A) Shift-reduce parsing  
B) Operator precedence parsing  
C) Recursive descent parsing  
D) LR parsing  
**Answer:** C) Recursive descent parsing

### 6. In panic mode error recovery, the parser:
A) Tries to correct the error by inserting symbols  
B) Skips input symbols until a synchronizing token is found  
C) Replaces the erroneous input with a default value  
D) Terminates immediately  
**Answer:** B) Skips input symbols until a synchronizing token is found

### 7. Which parsing technique is most commonly used in compiler construction tools like YACC?
A) LL(1) parsing  
B) SLR parsing  
C) LALR parsing  
D) Recursive descent parsing  
**Answer:** C) LALR parsing

### 8. What is the main advantage of LL(*) parsing over LL(1)?
A) Simpler implementation  
B) Adaptive lookahead for more powerful parsing  
C) Requires no lookahead  
D) Only works for regular grammars  
**Answer:** B) Adaptive lookahead for more powerful parsing

### 9. FIRST and FOLLOW sets are used in:
A) Lexical analysis  
B) Constructing predictive parsing tables for LL parsers  
C) Code generation  
D) Symbol table management  
**Answer:** B) Constructing predictive parsing tables for LL parsers

### 10. What are item sets in LR parsing?
A) Collections of tokens  
B) States tracking parser progress through grammar productions  
C) Symbol table entries  
D) Error messages  
**Answer:** B) States tracking parser progress through grammar productions

### 11. Shift-reduce conflicts in LR parsing indicate:
A) The grammar is unambiguous  
B) The parser cannot decide whether to shift or reduce  
C) Lexical errors  
D) Memory overflow  
**Answer:** B) The parser cannot decide whether to shift or reduce

### 12. Reduce-reduce conflicts occur when:
A) Multiple reductions are possible for the same input  
B) No shifts are possible  
C) The grammar has no ambiguity  
D) Lexical analysis fails  
**Answer:** A) Multiple reductions are possible for the same input

### 13. GLR (Generalized LR) parsing can handle:
A) Only unambiguous grammars  
B) Ambiguous grammars by maintaining multiple parse stacks  
C) Only regular languages  
D) Lexical analysis  
**Answer:** B) Ambiguous grammars by maintaining multiple parse stacks

### 14. The Earley parser is notable for:
A) Handling any context-free grammar  
B) Being limited to LL grammars  
C) Requiring no memory  
D) Working only for regular expressions  
**Answer:** A) Handling any context-free grammar

### 15. Operator precedence parsing is best suited for:
A) General-purpose parsing  
B) Expression grammars with operator precedence  
C) Lexical analysis  
D) Natural language processing  
**Answer:** B) Expression grammars with operator precedence

### 16. Burke-Fisher error recovery involves:
A) Skipping to synchronizing tokens  
B) Inserting, deleting, or replacing tokens to find valid parse  
C) Terminating compilation  
D) Ignoring all errors  
**Answer:** B) Inserting, deleting, or replacing tokens to find valid parse

### 17. The CYK algorithm requires grammars in:
A) BNF  
B) Chomsky Normal Form  
C) Extended BNF  
D) Regular form  
**Answer:** B) Chomsky Normal Form

### 18. Parser combinators are:
A) Tools for combining multiple parsers  
B) Functional programming constructs composing small parsers  
C) Hardware devices  
D) Error recovery strategies  
**Answer:** B) Functional programming constructs composing small parsers

### 19. Minimum distance error correction finds:
A) The fastest parse  
B) The smallest edit distance to a valid input  
C) The largest parse tree  
D) All possible parses  
**Answer:** B) The smallest edit distance to a valid input

### 20. Parallel parsing techniques involve:
A) Parsing multiple files simultaneously  
B) Splitting input and parsing sections concurrently  
C) Using multiple lexers  
D) Sequential processing only  
**Answer:** B) Splitting input and parsing sections concurrently
