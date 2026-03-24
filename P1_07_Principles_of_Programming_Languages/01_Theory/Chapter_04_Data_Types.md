# Chapter 4: Data Types

## Primitive Data Types

Primitive types are the building blocks for all other types in a language.

| Type | Typical Size | Range (32-bit) | Languages |
|---|---|---|---|
| **Integer** (int) | 1, 2, 4, 8 bytes | -2³¹ to 2³¹-1 (32-bit) | All |
| **Floating-point** (float/double) | 4 / 8 bytes | IEEE 754: ±3.4×10³⁸ / ±1.7×10³⁰⁸ | All |
| **Boolean** | 1 bit (often 1 byte) | true / false | Most (C uses int) |
| **Character** | 1 byte (ASCII) / 2–4 bytes (Unicode) | 128 / 65536+ characters | All |
| **Void** | 0 bytes | No value | C, C++, Java |

### IEEE 754 Floating-Point

```
Single precision (32-bit):
┌─┬──────────┬───────────────────────┐
│S│ Exponent │      Mantissa         │
│1│  8 bits  │      23 bits          │
└─┴──────────┴───────────────────────┘

Value = (-1)^S × 1.Mantissa × 2^(Exponent - 127)
```

| Format | Sign | Exponent | Mantissa | Total | Decimal Digits |
|---|---|---|---|---|---|
| Single (float) | 1 | 8 | 23 | 32 bits | ~7 |
| Double | 1 | 11 | 52 | 64 bits | ~15 |

---

## Strings

| Language | String Type | Mutability | Length |
|---|---|---|---|
| C | `char[]` (null-terminated) | Mutable | Fixed (array) |
| Java | `String` (object) | **Immutable** | Dynamic |
| Python | `str` (object) | **Immutable** | Dynamic |
| C++ | `std::string` (object) | Mutable | Dynamic |

### String Operations

| Operation | C | Java | Python |
|---|---|---|---|
| Length | `strlen(s)` | `s.length()` | `len(s)` |
| Concatenation | `strcat(s1,s2)` | `s1 + s2` | `s1 + s2` |
| Comparison | `strcmp(s1,s2)` | `s1.equals(s2)` | `s1 == s2` |
| Substring | pointer arithmetic | `s.substring(i,j)` | `s[i:j]` |

---

## Array Types

An array is a homogeneous aggregate of elements accessed by an integer index.

### Array Categories by Binding

| Category | Index Range | Storage | Lifetime | Example |
|---|---|---|---|---|
| **Static array** | Static | Static | Program | C global, `static int a[10]` |
| **Fixed stack-dynamic** | Static | Stack | Function | C local `int a[10]` |
| **Stack-dynamic** | Dynamic (at entry) | Stack | Function | Ada `A: array(1..N)` |
| **Fixed heap-dynamic** | Dynamic (at creation) | Heap | Until freed | C `malloc`, Java `new int[n]` |
| **Heap-dynamic** | Dynamic (grows/shrinks) | Heap | Until freed/GC | Python list, Java `ArrayList` |

### Multidimensional Arrays

**Row-major order** (C, Java): Elements of each row stored contiguously.
**Column-major order** (Fortran): Elements of each column stored contiguously.

```
Matrix A[2][3]:
    a[0][0]  a[0][1]  a[0][2]
    a[1][0]  a[1][1]  a[1][2]

Row-major layout:    a[0][0] a[0][1] a[0][2] a[1][0] a[1][1] a[1][2]
Column-major layout: a[0][0] a[1][0] a[0][1] a[1][1] a[0][2] a[1][2]
```

**Address calculation** (row-major, 0-based):
$$address(A[i][j]) = base + (i \times cols + j) \times element\_size$$

---

## Associative Arrays

Key-value pairs accessed by keys (not integer indices).

| Language | Name | Syntax | Ordered? |
|---|---|---|---|
| Python | `dict` | `{"name": "Alice", "age": 25}` | Insertion order (3.7+) |
| Java | `HashMap` | `map.put("name", "Alice")` | No |
| JavaScript | `Object` / `Map` | `{name: "Alice"}` | Insertion order (Map) |
| C++ | `std::unordered_map` | `map["name"] = "Alice"` | No |
| Perl | Hash | `%h = ("name" => "Alice")` | No |

---

## Record Types (Structures)

A record is a heterogeneous aggregate of named fields.

```c
// C struct
struct Student {
    char name[50];
    int age;
    float gpa;
};

// Access: student.name, student.age
```

### Records vs. Arrays

| Feature | Record | Array |
|---|---|---|
| Elements | Heterogeneous | Homogeneous |
| Access | By field name | By integer index |
| Type safety | Fields have distinct types | All elements same type |

---

## Union Types

A union holds one of several possible types at any given time, sharing the same memory space.

| Variant | Description | Language |
|---|---|---|
| **Free union** | No type checking — programmer's responsibility | C `union` |
| **Discriminated union** | Tagged with a discriminant indicating current type | Ada variant records, Rust `enum`, Haskell algebraic types |

```
C (unsafe free union):         Rust (safe tagged union):
union Value {                  enum Value {
    int i;                         Int(i32),
    float f;                       Float(f64),
    char* s;                       Str(String),
};                             }
// No way to know which       // Compiler enforces
// field is valid              // exhaustive matching
```

---

## Pointer and Reference Types

### Pointers

A pointer stores a memory address. Provides indirect addressing and dynamic memory management.

| Operation | Description | C Syntax |
|---|---|---|
| Declaration | Declare pointer variable | `int *p;` |
| Address-of | Get address of variable | `p = &x;` |
| Dereference | Access value at address | `*p = 42;` |
| Arithmetic | Move between array elements | `p++; p += 3;` |
| Null | Points to nothing | `p = NULL;` |

### Pointer Problems

| Problem | Description | Prevention |
|---|---|---|
| Dangling pointer | Points to freed memory | Nullify after free; smart pointers |
| Memory leak | Lost pointer to allocated memory | GC; RAII; ownership |
| Wild pointer | Uninitialized pointer | Always initialize |
| Buffer overflow | Pointer moves beyond allocated region | Bounds checking |

### References

A reference is an alias for an existing variable. Cannot be null or reseated (in C++).

| Feature | Pointer (C/C++) | Reference (C++) | Reference (Java) |
|---|---|---|---|
| Can be null | Yes | No | Yes (but it's really a pointer) |
| Can be reseated | Yes | No | Yes |
| Arithmetic | Yes | No | No |
| Indirection | Explicit (`*p`) | Implicit | Implicit |
| Must initialize | No (but should) | Yes | No |

### Smart Pointers (C++)

| Type | Ownership | Description |
|---|---|---|
| `unique_ptr` | Exclusive | One owner; cannot be copied, only moved |
| `shared_ptr` | Shared | Reference counted; multiple owners |
| `weak_ptr` | Non-owning | Observes `shared_ptr` without affecting count; breaks cycles |

---

## Type Equivalence

| Kind | Rule | Language |
|---|---|---|
| **Name equivalence** | Types are equal only if they have the same name | Ada, Java, most modern languages |
| **Structural equivalence** | Types are equal if they have the same structure | C (for structs partially), ML, Haskell |

```
type Celsius = float;
type Fahrenheit = float;

Name equivalence:       Celsius ≠ Fahrenheit (different names)
Structural equivalence: Celsius = Fahrenheit (both are float)
```
