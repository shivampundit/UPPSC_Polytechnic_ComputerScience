
# Chapter 06: Symbol Tables and Runtime - MCQs

### 1. What is the primary purpose of a symbol table in a compiler?
A) To store machine code  
B) To keep track of identifiers and their attributes  
C) To generate tokens  
D) To optimize code  
**Answer:** B) To keep track of identifiers and their attributes

### 2. Which data structure is most commonly used for implementing symbol tables?
A) Stack  
B) Queue  
C) Hash table  
D) Linked list  
**Answer:** C) Hash table

### 3. What information is typically stored in a symbol table entry?
A) Only the variable name  
B) Variable name, type, scope, and address  
C) Only the variable type  
D) Only the memory address  
**Answer:** B) Variable name, type, scope, and address

### 4. What is an activation record?
A) A record of all errors in the program  
B) A data structure containing information about a function call  
C) A list of all tokens  
D) A table of machine instructions  
**Answer:** B) A data structure containing information about a function call

### 5. Which of the following is NOT a type of memory allocation in runtime environments?
A) Static allocation  
B) Stack allocation  
C) Heap allocation  
D) Register allocation  
**Answer:** D) Register allocation

### 6. The scope of a variable refers to:
A) The lifetime of the variable in memory  
B) The region of the program where the variable can be accessed  
C) The type of the variable  
D) The address of the variable  
**Answer:** B) The region of the program where the variable can be accessed

### 7. Which of the following is true about heap allocation?
A) Memory is allocated and deallocated in a last-in, first-out manner  
B) Memory is allocated at compile time  
C) Memory is allocated and deallocated dynamically at runtime  
D) Memory is never deallocated  
**Answer:** C) Memory is allocated and deallocated dynamically at runtime

### 8. What is the main function of the runtime environment in a compiler?
A) To generate tokens  
B) To manage memory and resources during program execution  
C) To parse the syntax tree  
D) To optimize code  
**Answer:** B) To manage memory and resources during program execution

### 9. Which of the following is NOT typically stored in an activation record?
A) Return address  
B) Local variables  
C) Machine code  
D) Parameters  
**Answer:** C) Machine code

### 10. Static allocation is best suited for:
A) Variables whose size and lifetime are known at compile time  
B) Dynamic arrays  
C) Recursive function calls  
D) Objects created at runtime  
**Answer:** A) Variables whose size and lifetime are known at compile time

### 11. Hash table collisions in symbol tables are typically handled using:
A) Ignoring collisions  
B) Chaining or open addressing  
C) Deleting entries  
D) Creating new tables  
**Answer:** B) Chaining or open addressing

### 12. Lexical scoping means that:
A) Variable binding is determined by runtime call stack  
B) Variable binding is determined by code structure  
C) All variables are global  
D) Variables have no scope  
**Answer:** B) Variable binding is determined by code structure

### 13. Dynamic scoping is used in languages like:
A) C and Java  
B) Lisp and Perl  
C) Python only  
D) Assembly language  
**Answer:** B) Lisp and Perl

### 14. Closures in programming languages require:
A) Stack-only allocation  
B) Heap-allocated activation records to capture environment  
C) No memory allocation  
D) Static variables only  
**Answer:** B) Heap-allocated activation records to capture environment

### 15. Tail call optimization allows:
A) Faster lexical analysis  
B) Reusing activation records for tail-recursive calls  
C) More memory usage  
D) Slower execution  
**Answer:** B) Reusing activation records for tail-recursive calls

### 16. Garbage collection is a technique for:
A) Manual memory management  
B) Automatic reclamation of unused heap memory  
C) Stack allocation  
D) Register allocation  
**Answer:** B) Automatic reclamation of unused heap memory

### 17. Mark-and-sweep is a:
A) Lexical analysis technique  
B) Garbage collection algorithm  
C) Parsing strategy  
D) Optimization method  
**Answer:** B) Garbage collection algorithm

### 18. Escape analysis determines:
A) Which variables escape from functions  
B) Whether objects can be stack-allocated instead of heap-allocated  
C) Syntax errors  
D) Token types  
**Answer:** B) Whether objects can be stack-allocated instead of heap-allocated

### 19. Reference counting is a memory management technique that:
A) Counts lines of code  
B) Tracks object references and deallocates when count is zero  
C) Optimizes loops  
D) Generates code  
**Answer:** B) Tracks object references and deallocates when count is zero

### 20. Calling conventions specify:
A) How to name functions  
B) How parameters are passed and who cleans up the stack  
C) Which variables to use  
D) Syntax rules  
**Answer:** B) How parameters are passed and who cleans up the stack
