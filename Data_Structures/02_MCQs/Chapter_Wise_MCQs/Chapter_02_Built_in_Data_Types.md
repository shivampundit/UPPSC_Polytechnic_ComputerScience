# Chapter 02: Built-in Data Types - MCQs

## Level 1: Basic / Conceptual

**Q1. In C/C++, which data type is used to store a single character?**

A. string  
B. char  
C. character  
D. byte

**Correct Answer:** B  
**Explanation:**  
The `char` data type in C/C++ is used to store a single character. It occupies 1 byte (8 bits) and can store ASCII values.  
**Difficulty Level:** Easy

---

**Q2. What is the size of the `int` data type in most modern 32-bit systems?**

A. 1 byte  
B. 2 bytes  
C. 4 bytes  
D. 8 bytes

**Correct Answer:** C  
**Explanation:**  
In most modern 32-bit systems, the `int` data type occupies 4 bytes (32 bits). However, this can be platform-dependent.  
**Difficulty Level:** Easy

---

**Q3. Which of the following is a floating-point data type in C?**

A. int  
B. float  
C. char  
D. bool

**Correct Answer:** B  
**Explanation:**  
`float` is a floating-point data type used to store decimal numbers. It typically occupies 4 bytes and provides about 6-7 decimal digits of precision.  
**Difficulty Level:** Easy

---

**Q4. In Java, which data type is used to represent true/false values?**

A. bool  
B. boolean  
C. bit  
D. flag

**Correct Answer:** B  
**Explanation:**  
Java uses the `boolean` data type (not `bool`) to represent true/false values. Unlike C/C++, Java's boolean is not numeric.  
**Difficulty Level:** Easy

---

**Q5. The range of a signed 8-bit integer is:**

A. 0 to 255  
B. -128 to 127  
C. -127 to 128  
D. 0 to 127

**Correct Answer:** B  
**Explanation:**  
A signed 8-bit integer can represent 2^8 = 256 different values. Using two's complement representation, the range is -128 to 127 (including 0).  
**Difficulty Level:** Easy

---

**Q6. What is the primary difference between `float` and `double` in C/C++?**

A. float stores integers, double stores decimals  
B. double provides more precision and range than float  
C. float is faster than double  
D. There is no difference

**Correct Answer:** B  
**Explanation:**  
`double` is a double-precision floating-point type (8 bytes) providing about 15-16 decimal digits of precision, while `float` is single-precision (4 bytes) with 6-7 digits.  
**Difficulty Level:** Easy

---

**Q7. In C, which keyword is used to declare an unsigned integer?**

A. uint  
B. unsigned  
C. positive  
D. natural

**Correct Answer:** B  
**Explanation:**  
The `unsigned` keyword is used in C/C++ to declare unsigned integers (e.g., `unsigned int`), which can only store non-negative values, effectively doubling the positive range.  
**Difficulty Level:** Easy

---

**Q8. The size of a char in Java is:**

A. 1 byte  
B. 2 bytes  
C. 4 bytes  
D. Platform-dependent

**Correct Answer:** B  
**Explanation:**  
In Java, `char` is 2 bytes (16 bits) to support Unicode characters, unlike C/C++ where char is 1 byte for ASCII.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. What is the output range of an unsigned 16-bit integer?**

A. 0 to 32,767  
B. -32,768 to 32,767  
C. 0 to 65,535  
D. -65,536 to 65,535

**Correct Answer:** C  
**Explanation:**  
An unsigned 16-bit integer uses all 16 bits for magnitude (no sign bit), giving a range of 0 to 2^16 - 1 = 0 to 65,535.  
**Difficulty Level:** Medium

---

**Q10. Which C data type would be most appropriate for storing a person's age?**

A. char  
B. short int  
C. long double  
D. unsigned long long

**Correct Answer:** B  
**Explanation:**  
Age (0-150 typically) fits well in `short int` (2 bytes, range -32,768 to 32,767). Using `char` might work but is less readable, while larger types waste memory.  
**Difficulty Level:** Medium

---

**Q11. In C, what happens when you assign a floating-point value to an integer variable?**

A. Compilation error  
B. The decimal part is truncated  
C. The value is rounded  
D. Runtime error

**Correct Answer:** B  
**Explanation:**  
When assigning float to int in C, the fractional part is truncated (not rounded). For example, `int x = 3.9;` results in x = 3.  
**Difficulty Level:** Medium

---

**Q12. What is the advantage of using `enum` in C/C++?**

A. Faster execution  
B. Less memory usage  
C. Better code readability and type safety  
D. Automatic memory management

**Correct Answer:** C  
**Explanation:**  
`enum` provides named constants that make code more readable and maintainable. It also provides some type safety compared to using raw integers.  
**Difficulty Level:** Medium

---

**Q13. In Java, which of the following statements about primitive types is FALSE?**

A. All primitive types have fixed sizes  
B. Primitive types are stored on the stack  
C. Primitive types can be null  
D. Primitive types are not objects

**Correct Answer:** C  
**Explanation:**  
Primitive types in Java cannot be null - they always have a value (default 0, false, etc.). Only reference types (objects) can be null.  
**Difficulty Level:** Medium

---

**Q14. What is the result of: `int x = 200; char c = x;` in C (assuming char is signed)?**

A. c = 200  
B. c = -56  
C. Compilation error  
D. c = 0

**Correct Answer:** B  
**Explanation:**  
200 in binary is 11001000. When stored in signed char (8 bits), this is interpreted as a negative number using two's complement: -56. This is called integer overflow/truncation.  
**Difficulty Level:** Medium

---

**Q15. Which C++ data type would you use for a variable that should never change after initialization?**

A. static  
B. const  
C. final  
D. readonly

**Correct Answer:** B  
**Explanation:**  
The `const` keyword in C++ declares a constant variable whose value cannot be modified after initialization. Java uses `final` for this purpose.  
**Difficulty Level:** Medium

---

**Q16. In C, what is the size relationship between short, int, and long?**

A. short < int < long (always)  
B. short ≤ int ≤ long  
C. All are equal  
D. Platform-dependent with no guarantee

**Correct Answer:** B  
**Explanation:**  
C standard guarantees: sizeof(short) ≤ sizeof(int) ≤ sizeof(long). Typically: short=2, int=4, long=4 or 8 bytes, but the exact sizes are platform-dependent.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q17. Consider the following C code:**
```c
unsigned int x = -1;
printf("%u", x);
```
**What will be printed?**

A. -1  
B. 0  
C. 4294967295 (on 32-bit system)  
D. Undefined behavior

**Correct Answer:** C  
**Explanation:**  
When -1 (all bits set in two's complement) is assigned to unsigned int, it's interpreted as the maximum unsigned value. On a 32-bit system, this is 2^32 - 1 = 4,294,967,295.  
**Difficulty Level:** Hard

---

**Q18. What is the IEEE 754 representation primarily used for?**

A. Integer storage  
B. Floating-point storage  
C. Character encoding  
D. Boolean values

**Correct Answer:** B  
**Explanation:**  
IEEE 754 is the standard for floating-point arithmetic, defining how float and double values are represented in memory (sign bit, exponent, mantissa).  
**Difficulty Level:** Hard

---

**Q19. In a system where `int` is 4 bytes, what is the maximum positive value of a signed int?**

A. 2,147,483,647  
B. 2,147,483,648  
C. 4,294,967,295  
D. 4,294,967,296

**Correct Answer:** A  
**Explanation:**  
Signed 32-bit int: 1 sign bit + 31 value bits. Maximum = 2^31 - 1 = 2,147,483,647. (The -1 accounts for zero taking one of the positive representations).  
**Difficulty Level:** Hard

---

**Q20. What phenomenon occurs when an arithmetic operation produces a result too large for the data type?**

A. Underflow  
B. Overflow  
C. Truncation  
D. Rounding

**Correct Answer:** B  
**Explanation:**  
Overflow occurs when a calculation produces a result that exceeds the maximum representable value for a data type. Underflow is for values too small (near zero in floating-point).  
**Difficulty Level:** Hard

---

**Q21. In C++, what is the purpose of the `long long` data type?**

A. To store very precise decimals  
B. To store integers larger than long  
C. To store strings  
D. To store multiple values

**Correct Answer:** B  
**Explanation:**  
`long long` (introduced in C99/C++11) guarantees at least 64 bits, allowing representation of very large integers (at least ±9 quintillion).  
**Difficulty Level:** Hard

---

**Q22. Which of the following best describes type coercion?**

A. Converting one data type to another explicitly  
B. Automatic type conversion by the compiler  
C. A compile-time error  
D. Checking type compatibility

**Correct Answer:** B  
**Explanation:**  
Type coercion (implicit type conversion) is automatic conversion performed by the compiler, e.g., `int + float` where int is coerced to float. Explicit conversion is type casting.  
**Difficulty Level:** Hard

---

**Q23. In Java, wrapper classes (Integer, Double, etc.) are used because:**

A. They are faster than primitives  
B. They allow primitives to be used in collections and provide utility methods  
C. They use less memory  
D. They are required by the language

**Correct Answer:** B  
**Explanation:**  
Wrapper classes allow primitives to be treated as objects (needed for generics/collections), provide utility methods (parseInt, etc.), and allow null values.  
**Difficulty Level:** Hard

---

**Q24. What is the primary reason for using typedef in C?**

A. To create new data types  
B. To improve code readability and portability  
C. To increase performance  
D. To save memory

**Correct Answer:** B  
**Explanation:**  
`typedef` creates type aliases, making code more readable (e.g., `typedef unsigned long ulong;`) and portable (can change underlying type in one place).  
**Difficulty Level:** Hard

---

**Q25. Consider precision loss in floating-point arithmetic. Which operation is most likely to lose precision?**

A. Adding two large numbers  
B. Adding a very large and very small number  
C. Multiplying two small numbers  
D. Dividing two equal numbers

**Correct Answer:** B  
**Explanation:**  
Adding numbers with vastly different magnitudes causes precision loss because the small number may be beyond the precision of the floating-point representation relative to the large number (absorption/cancellation error).  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 01 MCQs](Chapter_01_Elementary_Data_Organization.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 03 MCQs ➡️](Chapter_03_Algorithms_and_Efficiency.md)

</div>
