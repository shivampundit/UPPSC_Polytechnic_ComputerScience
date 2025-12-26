
# Chapter 02: Lexical Analysis - MCQs

### 1. The output of the lexical analyzer is:
A) Syntax tree  
B) Intermediate code  
C) Sequence of tokens  
D) Machine code  
**Answer:** C) Sequence of tokens

### 2. Which of the following is used to define the lexical structure of tokens?
A) Context-free grammar  
B) Regular expressions  
C) Assembly language  
D) Machine instructions  
**Answer:** B) Regular expressions

### 3. Which data structure is commonly used to implement a symbol table in lexical analysis?
A) Stack  
B) Queue  
C) Hash table  
D) Array  
**Answer:** C) Hash table

### 4. DFA stands for:
A) Deterministic Finite Automaton  
B) Data Flow Analysis  
C) Direct Function Application  
D) Dynamic Function Allocation  
**Answer:** A) Deterministic Finite Automaton

### 5. Which of the following is NOT a function of the lexical analyzer?
A) Removing whitespace  
B) Generating tokens  
C) Parsing expressions  
D) Removing comments  
**Answer:** C) Parsing expressions

### 6. What is a finite automaton used for in lexical analysis?
A) Code generation  
B) Pattern recognition for tokens  
C) Symbol table management  
D) Error recovery  
**Answer:** B) Pattern recognition for tokens

### 7. Which tool is commonly used to generate lexical analyzers?
A) YACC  
B) Lex/Flex  
C) GCC  
D) LLVM  
**Answer:** B) Lex/Flex

### 8. An NFA (Non-deterministic Finite Automaton) differs from a DFA in that:
A) NFA can have multiple transitions for the same input  
B) NFA is faster  
C) NFA requires more memory  
D) NFA cannot recognize patterns  
**Answer:** A) NFA can have multiple transitions for the same input

### 9. State minimization in DFA is performed to:
A) Increase the number of states  
B) Reduce the number of states while preserving functionality  
C) Add more transitions  
D) Remove all accepting states  
**Answer:** B) Reduce the number of states while preserving functionality

### 10. Which of the following is a valid regular expression for an identifier in most programming languages?
A) [0-9]+  
B) [a-zA-Z_][a-zA-Z0-9_]*  
C) [0-9][a-zA-Z]*  
D) [\t\n\r]+  
**Answer:** B) [a-zA-Z_][a-zA-Z0-9_]*

### 11. What is the main advantage of using a DFA over an NFA for lexical analysis?
A) DFA is simpler to construct  
B) DFA provides faster and deterministic pattern matching  
C) DFA uses less memory  
D) DFA can handle more complex patterns  
**Answer:** B) DFA provides faster and deterministic pattern matching

### 12. Unicode handling in lexical analysis involves:
A) Ignoring multibyte characters  
B) Treating UTF-8 and UTF-16 encodings correctly  
C) Converting all characters to ASCII  
D) Removing non-English characters  
**Answer:** B) Treating UTF-8 and UTF-16 encodings correctly

### 13. A grapheme cluster refers to:
A) A single machine instruction  
B) A group of characters treated as a single unit (e.g., emoji)  
C) A collection of tokens  
D) A syntax tree node  
**Answer:** B) A group of characters treated as a single unit (e.g., emoji)

### 14. Context-sensitive lexing is needed when:
A) The same character sequence can be tokenized differently based on context  
B) All tokens are uniquely determined  
C) The language has no keywords  
D) Comments are not present  
**Answer:** A) The same character sequence can be tokenized differently based on context

### 15. SIMD instructions in lexical analysis are used to:
A) Optimize memory allocation  
B) Perform parallel character classification and scanning  
C) Generate parse trees  
D) Handle errors  
**Answer:** B) Perform parallel character classification and scanning

### 16. Which of the following is a challenge in tokenizing nested comments?
A) They can be recognized by regular expressions  
B) They require stack-based tracking  
C) They are always single-line  
D) They do not affect lexical analysis  
**Answer:** B) They require stack-based tracking

### 17. String interpolation in lexical analysis refers to:
A) Concatenating multiple strings  
B) Embedded expressions within strings  
C) Converting strings to integers  
D) Removing escape sequences  
**Answer:** B) Embedded expressions within strings

### 18. A sentinel character in buffering is used to:
A) Mark the end of input efficiently  
B) Indicate syntax errors  
C) Represent keywords  
D) Store variable names  
**Answer:** A) Mark the end of input efficiently

### 19. Direct-coded DFA optimization involves:
A) Using hash tables for transitions  
B) Generating inline code for DFA transitions  
C) Converting DFA to NFA  
D) Adding more states  
**Answer:** B) Generating inline code for DFA transitions

### 20. Which of the following is NOT typically removed by the lexical analyzer?
A) Whitespace  
B) Comments  
C) Semantic errors  
D) Preprocessor directives (in some languages)  
**Answer:** C) Semantic errors
