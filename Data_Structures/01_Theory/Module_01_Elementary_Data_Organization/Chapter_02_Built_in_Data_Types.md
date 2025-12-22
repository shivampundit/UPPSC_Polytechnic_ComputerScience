# Chapter 02: Built-in Data Types in C/C++/Java

## 1. Chapter Objective
To understand the fundamental data types provided by C, C++, and Java programming languages, their characteristics, memory requirements, and appropriate usage scenarios.

## 2. Syllabus Coverage
* **Topic:** Built in Data Types in C / C++/JAVA
* **Module:** 01 (Elementary Data Organization)

## 3. Conceptual Introduction
Every programming language provides built-in data types that serve as building blocks for creating more complex data structures. Understanding these primitive types is essential because:
* They determine how much memory is allocated
* They define what operations are allowed
* They affect program performance and precision
* They form the foundation for user-defined types

**The Big Picture:** Built-in data types are like LEGO blocks—simple, standardized pieces that can be combined to build complex structures.

## 4. Core Theory Explanation

### A. Categories of Built-in Data Types

**1. Primitive/Basic Types:**
   - Integer types
   - Floating-point types
   - Character types
   - Boolean types

**2. Derived Types:**
   - Arrays
   - Pointers (C/C++)
   - References (C++/Java)

### B. Data Types in C/C++

#### Integer Types

| Type | Size (bytes) | Range | Usage |
|:-----|:-------------|:------|:------|
| `char` | 1 | -128 to 127 | Single character, small integers |
| `unsigned char` | 1 | 0 to 255 | Small positive numbers |
| `short` | 2 | -32,768 to 32,767 | Small integers |
| `unsigned short` | 2 | 0 to 65,535 | Small positive integers |
| `int` | 4 | -2,147,483,648 to 2,147,483,647 | Standard integers |
| `unsigned int` | 4 | 0 to 4,294,967,295 | Large positive integers |
| `long` | 4/8 | Platform dependent | Large integers |
| `long long` | 8 | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | Very large integers |

#### Floating-Point Types

| Type | Size (bytes) | Precision | Range (approx.) |
|:-----|:-------------|:----------|:----------------|
| `float` | 4 | 6-7 decimal digits | ±3.4 × 10³⁸ |
| `double` | 8 | 15-16 decimal digits | ±1.7 × 10³⁰⁸ |
| `long double` | 10/12/16 | 18+ decimal digits | Platform dependent |

#### Other Types in C/C++

```cpp
bool    // Boolean (C++): true or false (1 byte)
void    // No type/No value
wchar_t // Wide character (C++): Unicode characters (2-4 bytes)
```

### C. Data Types in Java

#### Primitive Types in Java

| Type | Size (bytes) | Range | Default Value |
|:-----|:-------------|:------|:--------------|
| `byte` | 1 | -128 to 127 | 0 |
| `short` | 2 | -32,768 to 32,767 | 0 |
| `int` | 4 | -2,147,483,648 to 2,147,483,647 | 0 |
| `long` | 8 | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | 0L |
| `float` | 4 | ±3.4 × 10³⁸ | 0.0f |
| `double` | 8 | ±1.7 × 10³⁰⁸ | 0.0d |
| `char` | 2 | 0 to 65,535 (Unicode) | '\u0000' |
| `boolean` | 1 bit (implementation dependent) | true or false | false |

**Key Difference:** Java guarantees consistent sizes across all platforms, while C/C++ sizes can vary.

### D. Type Modifiers (C/C++)

**Signed vs. Unsigned:**
- `signed`: Can store negative and positive values (default for integers)
- `unsigned`: Only positive values, doubles the positive range

**Size Modifiers:**
- `short`: Reduces size (typically 2 bytes)
- `long`: Increases size (4 or 8 bytes)

**Examples:**
```cpp
signed int x = -100;        // Can be negative
unsigned int y = 100;       // Only positive
short int a = 1000;         // Smaller range
long int b = 1000000000;    // Larger range
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Primitive Type** | Basic data type provided by the language, not composed of other types. |
| **Range** | The minimum and maximum values a data type can hold. |
| **Precision** | The number of significant digits a floating-point type can represent accurately. |
| **Overflow** | When a value exceeds the maximum limit of a data type. |
| **Underflow** | When a floating-point value is too small to be represented. |
| **Type Casting** | Converting a value from one data type to another. |
| **Literal** | A constant value written directly in code (e.g., 42, 3.14, 'A'). |

## 6. Visual Learning 🎨

### 📊 Diagram 1: Memory Representation

```
Integer (int): 4 bytes = 32 bits
┌───┬───┬───┬───┬───┬───┬───┬───┐───┬───┬───┬───┐
│ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │...│ 1 │ 0 │ 1 │
└───┴───┴───┴───┴───┴───┴───┴───┘───┴───┴───┴───┘
  ↑                                             ↑
  Sign bit (0=positive, 1=negative)    LSB

Character (char): 1 byte = 8 bits
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 0 │ 1 │ 0 │ 0 │ 0 │ 0 │ 0 │ 1 │  = 65 = 'A'
└───┴───┴───┴───┴───┴───┴───┴───┘

Boolean (bool): 1 byte
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 1 │  = true
└───┴───┴───┴───┴───┴───┴───┴───┘
```

### 🔄 Flowchart: Choosing the Right Data Type

```
          Start: What data to store?
                    │
        ┌───────────┼───────────┐
        │           │           │
    Text/Char?   Number?    True/False?
        │           │           │
       YES         YES         YES
        │           │           │
        ▼           ▼           ▼
   char/string  Integer?    boolean/bool
              Floating-point?
                    │
            ┌───────┼───────┐
            │               │
       Whole number?   Decimal number?
            │               │
            ▼               ▼
    Range < 32767?      float (6 digits)
         │              or
    Use short          double (15 digits)
         │
    Range normal?
         │
    Use int
         │
    Range > 2 billion?
         │
    Use long/long long
```

### 📊 Table: Language Comparison

| Feature | C | C++ | Java |
|:--------|:--|:----|:-----|
| **Boolean type** | No (use int) | Yes (`bool`) | Yes (`boolean`) |
| **String type** | No (use char array) | Yes (`string` class) | Yes (`String` class) |
| **char size** | 1 byte | 1 byte | 2 bytes (Unicode) |
| **Size guarantee** | Platform dependent | Platform dependent | Fixed across platforms |
| **Unsigned types** | Yes | Yes | No (except char) |
| **Reference type** | No | Yes | Yes |

## 7. Code Examples

### C Example:
```c
#include <stdio.h>

int main() {
    char grade = 'A';
    int age = 25;
    float height = 5.9;
    
    printf("Grade: %c\n", grade);
    printf("Age: %d\n", age);
    printf("Height: %.1f\n", height);
    
    // Size of types
    printf("Size of int: %lu bytes\n", sizeof(int));
    printf("Size of float: %lu bytes\n", sizeof(float));
    
    return 0;
}
```

### C++ Example:
```cpp
#include <iostream>
using namespace std;

int main() {
    bool isPassed = true;
    char grade = 'A';
    int score = 95;
    double percentage = 95.5;
    
    cout << "Passed: " << isPassed << endl;
    cout << "Grade: " << grade << endl;
    cout << "Score: " << score << endl;
    cout << "Percentage: " << percentage << endl;
    
    // Type limits
    cout << "Max int: " << INT_MAX << endl;
    cout << "Min int: " << INT_MIN << endl;
    
    return 0;
}
```

### Java Example:
```java
public class DataTypesDemo {
    public static void main(String[] args) {
        boolean isPassed = true;
        char grade = 'A';
        int score = 95;
        double percentage = 95.5;
        
        System.out.println("Passed: " + isPassed);
        System.out.println("Grade: " + grade);
        System.out.println("Score: " + score);
        System.out.println("Percentage: " + percentage);
        
        // Type limits
        System.out.println("Max int: " + Integer.MAX_VALUE);
        System.out.println("Min int: " + Integer.MIN_VALUE);
    }
}
```

## 8. Type Conversion and Casting

### Implicit Conversion (Widening)
```cpp
int i = 100;
long l = i;      // OK: int to long (no data loss)
float f = i;     // OK: int to float (possible precision loss)
```

### Explicit Conversion (Narrowing)
```cpp
double d = 9.7;
int i = (int)d;  // i = 9 (truncation occurs)
```

### Java Type Promotion in Expressions
```java
byte b = 50;
b = b * 2;  // Error: result is int
b = (byte)(b * 2);  // OK: explicit cast
```

## 9. Lecturer Notes

* **Analogy:** Data types are like containers:
  - `char`: Small box for single item (letter)
  - `int`: Medium box for numbers
  - `double`: Larger box for precise decimal numbers
  - `boolean`: Tiny box with only YES/NO

* **Common Mistake:** Using `float` when `double` is needed. Most C/C++ math functions return `double`.

* **Teaching Tip:** Show actual memory dumps to visualize how different types are stored.

## 10. Exam-Oriented Highlights

* **V. Imp:** Know the size and range of each data type.
* **V. Imp:** Understand difference between `float` and `double` precision.
* **Q:** What happens when you assign 300 to a `char` variable?
  **A:** Overflow - only lower 8 bits stored, results in 44 (300 % 256).
* **Q:** Difference between Java `char` and C `char`?
  **A:** Java `char` is 2 bytes (Unicode), C `char` is 1 byte (ASCII).

## 11. Common Pitfalls

1. **Integer Division:**
   ```cpp
   int a = 5, b = 2;
   float c = a / b;  // c = 2.0 (not 2.5!)
   float d = (float)a / b;  // d = 2.5
   ```

2. **Floating-Point Comparison:**
   ```cpp
   float a = 0.1 + 0.2;
   if (a == 0.3)  // May fail due to precision
   if (fabs(a - 0.3) < 0.0001)  // Better approach
   ```

3. **Character vs. Integer:**
   ```cpp
   char c = 'A';
   int i = c;  // i = 65 (ASCII value)
   ```

## 12. Key Takeaways

1. ✅ Primitive types are language-provided basic data types
2. ✅ Choose type based on value range and memory efficiency
3. ✅ Java has fixed sizes; C/C++ sizes are platform-dependent
4. ✅ Use `int` for integers, `double` for decimals by default
5. ✅ Be careful with type conversions to avoid data loss
6. ✅ Understanding types is crucial for memory optimization

## 13. Summary

Built-in data types are the foundation of programming, providing standard ways to store different kinds of data. C/C++ and Java offer various primitive types with different sizes, ranges, and precision levels. Choosing the appropriate data type impacts program efficiency, memory usage, and correctness. Always consider the range of values needed and the operations to be performed when selecting a data type.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 01: Elementary Data Organization](Chapter_01_Elementary_Data_Organization.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 03: Algorithms and Efficiency ➡️](Chapter_03_Algorithms_and_Efficiency.md)

</div>
