
# Chapter 07: Error Handling and Optimization - MCQs

### 1. Which of the following is NOT a type of error detected by a compiler?
A) Lexical error  
B) Syntax error  
C) Semantic error  
D) Logical error  
**Answer:** D) Logical error

### 2. What is the main goal of error recovery in a compiler?
A) To stop compilation immediately after an error  
B) To continue parsing and report as many errors as possible  
C) To optimize code  
D) To generate machine code  
**Answer:** B) To continue parsing and report as many errors as possible

### 3. In panic mode error recovery, the parser:
A) Tries to correct the error by inserting symbols  
B) Skips input symbols until a synchronizing token is found  
C) Replaces the erroneous input with a default value  
D) Terminates immediately  
**Answer:** B) Skips input symbols until a synchronizing token is found

### 4. Which of the following is a local code optimization technique?
A) Loop unrolling  
B) Dead code elimination  
C) Peephole optimization  
D) Constant folding  
**Answer:** C) Peephole optimization

### 5. What is the purpose of register allocation in code generation?
A) To assign variables to memory addresses  
B) To assign variables to CPU registers for faster access  
C) To allocate space for arrays  
D) To optimize loops  
**Answer:** B) To assign variables to CPU registers for faster access

### 6. Which of the following optimizations is used to remove code that does not affect the program output?
A) Loop invariant code motion  
B) Dead code elimination  
C) Constant propagation  
D) Strength reduction  
**Answer:** B) Dead code elimination

### 7. What is constant folding?
A) Replacing variables with constants  
B) Evaluating constant expressions at compile time  
C) Removing unused variables  
D) Allocating constants in registers  
**Answer:** B) Evaluating constant expressions at compile time

### 8. Which of the following is NOT a phase of code optimization?
A) Machine-independent optimization  
B) Machine-dependent optimization  
C) Syntax analysis  
D) Loop optimization  
**Answer:** C) Syntax analysis

### 9. What is the main advantage of global code optimization over local code optimization?
A) It is faster to implement  
B) It considers the entire program for optimization  
C) It only optimizes small code sequences  
D) It is less complex  
**Answer:** B) It considers the entire program for optimization

### 10. Which of the following is an example of a machine-dependent optimization?
A) Instruction scheduling  
B) Constant folding  
C) Common subexpression elimination  
D) Dead code elimination  
**Answer:** A) Instruction scheduling

### 11. In phrase-level error recovery, the parser:
A) Skips the rest of the input  
B) Replaces or inserts symbols to correct the error  
C) Ignores all errors  
D) Terminates immediately  
**Answer:** B) Replaces or inserts symbols to correct the error

### 12. Which of the following is a global code optimization technique?
A) Loop unrolling  
B) Peephole optimization  
C) Register allocation  
D) Constant folding  
**Answer:** A) Loop unrolling

### 13. What is the role of instruction selection in code generation?
A) To choose the best machine instructions for each IR operation  
B) To allocate memory for variables  
C) To parse the syntax tree  
D) To handle errors  
**Answer:** A) To choose the best machine instructions for each IR operation

### 14. Which of the following is NOT a valid error recovery strategy?
A) Panic mode recovery  
B) Phrase-level recovery  
C) Error productions  
D) Code generation  
**Answer:** D) Code generation

### 15. What is loop invariant code motion?
A) Moving code outside the loop if it does not change within the loop  
B) Unrolling loops for speed  
C) Removing loops  
D) Allocating registers for loop variables  
**Answer:** A) Moving code outside the loop if it does not change within the loop

### 16. Constant propagation is an optimization that:
A) Removes constants  
B) Replaces variables with known constant values  
C) Generates new variables  
D) Handles errors  
**Answer:** B) Replaces variables with known constant values

### 17. Copy propagation involves:
A) Copying files  
B) Replacing copied variables with their source  
C) Duplicating code  
D) Creating backups  
**Answer:** B) Replacing copied variables with their source

### 18. Common Subexpression Elimination (CSE) aims to:
A) Remove all expressions  
B) Reuse computed values instead of recomputing  
C) Add more computations  
D) Simplify syntax  
**Answer:** B) Reuse computed values instead of recomputing

### 19. Profile-Guided Optimization (PGO) uses:
A) Static analysis only  
B) Runtime profiling data to guide optimization decisions  
C) No data  
D) Random decisions  
**Answer:** B) Runtime profiling data to guide optimization decisions

### 20. Link-Time Optimization (LTO) performs optimizations:
A) During lexical analysis  
B) At link time across compilation units  
C) Only within single functions  
D) During parsing  
**Answer:** B) At link time across compilation units
