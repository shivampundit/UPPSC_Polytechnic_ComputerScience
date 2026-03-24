# Chapter 2: Software Project Estimation and COCOMO

## Why Estimation Is Difficult

Software estimation is inherently uncertain because software is intangible, requirements evolve, and productivity varies across teams and technologies. Poor estimation is the leading cause of project overruns.

### Estimation Approaches

| Approach | Description | Accuracy | When to Use |
|---|---|---|---|
| **Expert judgment** | Experienced people provide estimates | Variable — depends on expert | Early stages, novel projects |
| **Analogy-based** | Compare to similar completed projects | Moderate-Good | When historical data exists |
| **Decomposition** | Break down into components, estimate each | Good | Well-understood architectures |
| **Algorithmic models** | Mathematical formulas (COCOMO, FP) | Good | When calibrated to organization |
| **Delphi technique** | Anonymous expert consensus through rounds | Moderate-Good | Reducing individual bias |
| **Planning poker** | Agile team consensus using cards | Good | Agile sprint planning |

---

## Size Metrics

### Lines of Code (LOC)

| Advantage | Disadvantage |
|---|---|
| Simple to count | Language-dependent (1 LOC in Python ≠ 1 LOC in Assembly) |
| Easy to automate | Penalizes concise, elegant code |
| Historical data available | Hard to estimate before coding |

### Function Points (Albrecht, 1979)

Language-independent measure based on user-visible functionality.

**Five information domain characteristics:**

| Parameter | Description | Weight (Simple/Average/Complex) |
|---|---|---|
| External Inputs (EI) | Data entering system | 3 / 4 / 6 |
| External Outputs (EO) | Data leaving system | 4 / 5 / 7 |
| External Inquiries (EQ) | Input/output queries | 3 / 4 / 6 |
| Internal Logical Files (ILF) | Internal data stores | 7 / 10 / 15 |
| External Interface Files (EIF) | External data referenced | 5 / 7 / 10 |

**Calculation:**

$$UFP = \sum(\text{count}_i \times \text{weight}_i)$$

$$FP = UFP \times [0.65 + 0.01 \times \sum_{i=1}^{14} F_i]$$

Where $F_i$ are 14 General System Characteristics (rated 0–5): data communications, distributed processing, performance, heavily used configuration, transaction rate, online data entry, end-user efficiency, online update, complex processing, reusability, installation ease, operational ease, multiple sites, facilitate change.

### FP Worked Example

| Parameter | Simple | Average | Complex | Count × Weight |
|---|---|---|---|---|
| EI | 3 × 3 | 2 × 4 | 1 × 6 | 9 + 8 + 6 = 23 |
| EO | 2 × 4 | 1 × 5 | 0 × 7 | 8 + 5 + 0 = 13 |
| EQ | 1 × 3 | 2 × 4 | 0 × 6 | 3 + 8 + 0 = 11 |
| ILF | 1 × 7 | 1 × 10 | 0 × 15 | 7 + 10 + 0 = 17 |
| EIF | 0 × 5 | 1 × 7 | 0 × 10 | 0 + 7 + 0 = 7 |
| **UFP** | | | | **71** |

If sum of 14 GSCs = 46: CAF = 0.65 + 0.01 × 46 = 1.11

$$FP = 71 \times 1.11 = 78.81 \approx 79\ FP$$

### LOC-to-FP Conversion (approximate)

| Language | LOC per FP |
|---|---|
| Assembly | 320 |
| C | 128 |
| COBOL | 107 |
| Java | 53 |
| C++ | 64 |
| Python | 35 |
| SQL | 13 |

---

## COCOMO (Constructive Cost Model)

### COCOMO I (Boehm, 1981)

Three levels of detail:

#### Basic COCOMO

$$Effort\ (PM) = a \times (KLOC)^b$$
$$Duration\ (months) = c \times (Effort)^d$$

| Project Type | a | b | c | d | Description |
|---|---|---|---|---|---|
| **Organic** | 2.4 | 1.05 | 2.5 | 0.38 | Small team, familiar environment, < 50 KLOC |
| **Semi-detached** | 3.0 | 1.12 | 2.5 | 0.35 | Medium team, mixed experience, 50–300 KLOC |
| **Embedded** | 3.6 | 1.20 | 2.5 | 0.32 | Tight constraints, complex HW/SW interface, > 300 KLOC |

#### Basic COCOMO Worked Example

**Given:** 32 KLOC, Organic project

$$Effort = 2.4 \times (32)^{1.05} = 2.4 \times 36.96 = 88.7\ person\text{-}months$$

$$Duration = 2.5 \times (88.7)^{0.38} = 2.5 \times 5.88 = 14.7\ months$$

$$Staff = \frac{Effort}{Duration} = \frac{88.7}{14.7} \approx 6\ people$$

#### Intermediate COCOMO

Adds 15 **cost drivers** (rated from Very Low to Extra High) as Effort Adjustment Factor (EAF):

$$Effort = a \times (KLOC)^b \times EAF$$

| Cost Driver Category | Examples |
|---|---|
| **Product attributes** | Required reliability (RELY), Database size (DATA), Product complexity (CPLX) |
| **Hardware attributes** | Execution time constraint (TIME), Storage constraint (STOR), Platform volatility (PVOL) |
| **Personnel attributes** | Analyst capability (ACAP), Programmer capability (PCAP), Application experience (AEXP) |
| **Project attributes** | Use of tools (TOOL), Multi-site development (SITE), Required schedule (SCED) |

Each driver has a multiplier (e.g., RELY very high = 1.40, PCAP very high = 0.70). Product of all multipliers = EAF.

#### Detailed COCOMO

Applies effort multipliers at the module level — each module can have different cost driver ratings. Provides phase-wise distribution of effort and schedule.

---

### COCOMO II (Boehm, 2000)

Updated model for modern software development. Three sub-models:

| Sub-model | When Used | Size Metric |
|---|---|---|
| **Application Composition** | Early stages, prototyping | Object Points |
| **Early Design** | After architecture determined | Function Points (unadjusted) |
| **Post-Architecture** | After detailed design | LOC or FP |

#### Post-Architecture Model

$$Effort = A \times Size^E \times \prod_{i=1}^{17} EM_i$$

Where:
- $A = 2.94$ (calibrated constant)
- $E = B + 0.01 \times \sum_{j=1}^{5} SF_j$ (exponent based on scale factors)
- $B = 0.91$
- $EM_i$ = 17 effort multipliers

**Five Scale Factors (SF):**

| Scale Factor | Description | Range |
|---|---|---|
| **PREC** | Precedentedness — familiarity with project type | Very Low (6.20) to Extra High (0.00) |
| **FLEX** | Development flexibility | Very Low (5.07) to Extra High (0.00) |
| **RESL** | Risk resolution thoroughness | Very Low (7.07) to Extra High (0.00) |
| **TEAM** | Team cohesion | Very Low (5.48) to Extra High (0.00) |
| **PMAT** | Process maturity (CMMI level) | Very Low (7.80) to Extra High (0.00) |

If all scale factors are Extra High (sum = 0): $E = 0.91$ → economies of scale.
If all are Very Low (sum ≈ 31.6): $E = 1.226$ → diseconomies of scale.

#### Schedule Estimation (COCOMO II)

$$Duration = C \times (Effort)^{F}$$

Where $C = 3.67$, $F = D + 0.2 \times 0.01 \times \sum SF_j$, $D = 0.28$.

---

## Estimation Techniques Comparison

| Technique | Accuracy | Effort to Perform | Requires Historical Data | Best Phase |
|---|---|---|---|---|
| Expert Judgment | ±25–50% | Low | No | Any |
| Analogy | ±20–40% | Low-Medium | Yes | Early |
| Function Points | ±20–30% | Medium | Yes (for calibration) | After requirements |
| COCOMO Basic | ±50–75% | Low | No | After sizing |
| COCOMO Intermediate | ±20–30% | Medium | Yes | Detailed design |
| COCOMO II | ±15–25% | High | Yes | Post-architecture |

### Cone of Uncertainty

Estimation accuracy improves as the project progresses:

```
Accuracy range:
  Concept:     0.25× to 4.0×  (16:1 ratio)
  Requirements: 0.5× to 2.0×  (4:1)
  Design:       0.67× to 1.5× (2.25:1)
  Code:         0.8× to 1.25× (1.56:1)
  Delivery:     1.0×           (exact)
```

This means an estimate made at the concept phase could be off by a factor of 4 in either direction.
