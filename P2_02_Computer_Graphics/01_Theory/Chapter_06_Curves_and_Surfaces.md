# Chapter 06: Curves and Surfaces

## 1. Introduction

Real-world objects have smooth, curved shapes that polygonal approximations can only crudely represent. **Parametric curves and surfaces** provide mathematically precise representations with control over shape, smoothness, and continuity.

---

## 2. Parametric Representation

### 2.1 Why Parametric?

| Representation | Form | Limitation |
|:--------------|:-----|:-----------|
| Explicit: y = f(x) | Single-valued | Cannot represent vertical lines or multi-valued curves |
| Implicit: F(x,y) = 0 | Equation = 0 | Hard to trace/render sequentially |
| **Parametric: P(t)** | x=x(t), y=y(t) | ✓ Handles all cases, easy to render |

**Curve:** P(t) = (x(t), y(t), z(t)) for t ∈ [0, 1]

**Surface:** S(u, v) = (x(u,v), y(u,v), z(u,v)) for u, v ∈ [0, 1]

### 2.2 Continuity

Smoothness at joints between curve segments is described by continuity:

| Continuity | Meaning | Visual Effect |
|:----------|:--------|:-------------|
| **C⁰** (Positional) | Curves meet at the same point | No gap, but possible corner |
| **C¹** (Tangent) | Same position AND same first derivative | Smooth join, no corners |
| **C²** (Curvature) | C¹ plus same second derivative | No curvature jump — very smooth |
| **G¹** (Geometric) | Tangent directions match (not magnitudes) | Visually smooth, parameterization may differ |

```
C⁰ (corner):       C¹ (smooth):        C² (very smooth):
    ╱╲                  ╱─╲                   ╱──╲
   ╱  ╲               ╱   ╲                 ╱    ╲
  ╱    ╲             ╱     ╲               ╱      ╲
 (sharp corner)    (smooth join)        (smooth curvature)
```

---

## 3. Bézier Curves

### 3.1 Definition

A Bézier curve of degree n is defined by n+1 **control points** {P₀, P₁, ..., Pₙ} using **Bernstein basis polynomials**:

$$P(t) = \sum_{i=0}^{n} B_{i,n}(t) \cdot P_i, \quad t \in [0, 1]$$

where the Bernstein polynomial is:

$$B_{i,n}(t) = \binom{n}{i} t^i (1-t)^{n-i}$$

### 3.2 Common Bézier Curves

| Degree | Name | Control Points | Use |
|:------:|:-----|:--------------:|:----|
| 1 | Linear | 2 | Straight line |
| 2 | Quadratic | 3 | Fonts (TrueType) |
| 3 | Cubic | 4 | Most common in graphics/CAD |
| n | General | n+1 | Rare for n > 3 |

**Cubic Bézier (most used):**
$$P(t) = (1-t)^3 P_0 + 3t(1-t)^2 P_1 + 3t^2(1-t) P_2 + t^3 P_3$$

```
Cubic Bézier with 4 control points:

  P1 ●─ ─ ─ ─ ─ ─ ─● P2        ● = control point
      ╲             ╱            ─ = control polygon
       ╲    curve  ╱             ╲╱ = actual curve
        ╲  ╱────╲ ╱
    P0 ● ╱      ╲ ● P3
```

### 3.3 Properties of Bézier Curves

| Property | Description |
|:---------|:-----------|
| **Endpoint interpolation** | Curve passes through P₀ and Pₙ |
| **Tangent at endpoints** | P'(0) = n(P₁ − P₀), P'(1) = n(Pₙ − Pₙ₋₁) |
| **Convex hull** | Curve lies entirely within convex hull of control points |
| **Affine invariance** | Transform control points → transformed curve |
| **Variation diminishing** | Curve doesn't oscillate more than control polygon |
| **Symmetry** | Reversing control point order traces same curve backward |
| **Global control** | Moving any control point affects the entire curve |

### 3.4 De Casteljau Algorithm

A recursive, numerically stable method to evaluate P(t):

1. Given control points P₀, P₁, ..., Pₙ
2. Linearly interpolate adjacent pairs: P_i^(1) = (1−t)P_i + tP_{i+1}
3. Repeat until one point remains — that's P(t)

```
De Casteljau for cubic (t=0.5):

P0 ●────────● P1       Level 0: P0, P1, P2, P3
              ╲
P1 ●────────● P2       Level 1: Q0=mid(P0,P1), Q1=mid(P1,P2), Q2=mid(P2,P3)
              ╲
P2 ●────────● P3       Level 2: R0=mid(Q0,Q1), R1=mid(Q1,Q2)

                        Level 3: S0=mid(R0,R1)  ← Point on curve at t=0.5
```

This also provides a **subdivision** method: the intermediate points define two sub-curves.

### 3.5 Joining Bézier Segments

| Continuity | Requirement |
|:----------|:-----------|
| C⁰ | Last point of segment 1 = First point of segment 2 |
| C¹ | C⁰ + last two points of seg 1 and first two of seg 2 are collinear and equally spaced |
| G¹ | C⁰ + tangent directions match (magnitudes may differ) |

---

## 4. B-Spline Curves

### 4.1 Motivation

Bézier curves have a key limitation: **global control** — moving one control point affects the entire curve. B-splines provide **local control**.

### 4.2 Definition

$$P(t) = \sum_{i=0}^{n} N_{i,p}(t) \cdot P_i$$

where N_{i,p}(t) are B-spline basis functions of degree p, defined by the **Cox-de Boor recursion**:

$$N_{i,0}(t) = \begin{cases} 1 & \text{if } t_i \leq t < t_{i+1} \\ 0 & \text{otherwise} \end{cases}$$

$$N_{i,p}(t) = \frac{t - t_i}{t_{i+p} - t_i} N_{i,p-1}(t) + \frac{t_{i+p+1} - t}{t_{i+p+1} - t_{i+1}} N_{i+1,p-1}(t)$$

### 4.3 Knot Vector

The **knot vector** T = {t₀, t₁, ..., t_{n+p+1}} defines where basis functions are active.

| Knot Type | Description | Effect |
|:----------|:-----------|:-------|
| **Uniform** | Equally spaced knots | Smooth, periodic behavior |
| **Open (clamped)** | First/last knot repeated p+1 times | Curve interpolates first/last control point |
| **Non-uniform** | Arbitrarily spaced | Maximum flexibility |

### 4.4 Properties of B-Splines

| Property | B-Spline | Bézier |
|:---------|:--------:|:------:|
| **Local control** | ✓ (each point affects at most p+1 spans) | ✗ (global) |
| **Built-in continuity** | C^(p-k) at knot of multiplicity k | Must ensure manually at joints |
| **Degree independent of # points** | ✓ (choose degree freely) | ✗ (degree = n control points − 1) |
| **Convex hull** | ✓ (local convex hull) | ✓ (global) |
| **Endpoint interpolation** | With open knot vector | Always |

---

## 5. NURBS (Non-Uniform Rational B-Splines)

### 5.1 Definition

NURBS extend B-splines by adding **weights** to control points:

$$P(t) = \frac{\sum_{i=0}^{n} w_i N_{i,p}(t) P_i}{\sum_{i=0}^{n} w_i N_{i,p}(t)}$$

### 5.2 Why NURBS?

| Feature | Capability |
|:--------|:----------|
| **Exact conics** | Can represent circles, ellipses, parabolas exactly |
| **Generalization** | Bézier and B-splines are special cases (all weights = 1) |
| **Industry standard** | Used in IGES, STEP, and all major CAD systems |
| **Projective invariance** | Correct under perspective projection |

**NURBS can represent a circle exactly** (impossible with polynomial B-splines):
```
NURBS Circle (quadratic, 9 control points):
     ● w=1
    ╱ ╲
   ╱   ╲
● w=√2/2  ● w=√2/2
  │       │
  │   ●   │        ● = control point (with weight)
  │  r=1  │        High weight → curve pulled toward point
● w=√2/2  ● w=√2/2  Low weight → curve pushed away
   ╲   ╱
    ╲ ╱
     ● w=1
```

---

## 6. Surfaces

### 6.1 Tensor Product Surfaces

Extend curves to surfaces by parameterizing in two directions (u, v):

**Bézier Surface Patch:**
$$S(u,v) = \sum_{i=0}^{m} \sum_{j=0}^{n} B_{i,m}(u) \cdot B_{j,n}(v) \cdot P_{ij}$$

```
Bézier Surface Patch (bicubic 4×4 control net):
  P03 ──── P13 ──── P23 ──── P33
   │        │        │        │
  P02 ──── P12 ──── P22 ──── P32
   │        │        │        │
  P01 ──── P11 ──── P21 ──── P31
   │        │        │        │
  P00 ──── P10 ──── P20 ──── P30

  u →  (along rows)
  v ↑  (along columns)
```

### 6.2 Surface Types Comparison

| Surface Type | Basis | Local Control | Exact Conics | Use |
|:------------|:------|:------------:|:------------:|:----|
| Bézier Patch | Bernstein | ✗ (global) | ✗ | Simple modeling |
| B-Spline Surface | B-spline | ✓ | ✗ | Flexible modeling |
| NURBS Surface | Rational B-spline | ✓ | ✓ | CAD/CAM standard |
| Subdivision Surface | Refinement rules | ✓ | ✗ | Animation, games |

### 6.3 Subdivision Surfaces

Iteratively refine a coarse mesh to produce smooth surfaces in the limit.

| Scheme | Input Mesh | Limit Surface | Continuity |
|:-------|:----------|:-------------|:-----------|
| **Catmull-Clark** | Quad mesh | Bicubic B-spline (regular) | C² (regular), C¹ (extraordinary) |
| **Loop** | Triangle mesh | Quartic box spline (regular) | C² (regular), C¹ (extraordinary) |
| **Doo-Sabin** | Quad mesh | Biquadratic B-spline | C¹ everywhere |

```
Subdivision refinement:

   Coarse (level 0):    Level 1:         Level 2:         Smooth limit:
      ╱╲               ╱─┬─╲            ╱─┬─┬─╲               ╭─╮
     ╱  ╲             ╱  │  ╲          ╱  │ │  ╲            ╱    ╲
    ╱    ╲           ├───┼───┤        ├──┼─┼──┤           │      │
   ╱──────╲         ╱────┴────╲      ╱───┴─┴───╲          ╲      ╱
                                                            ╲    ╱
                                                              ╰─╯
```

---

## 7. Surface Normals

The **normal** at a point on a parametric surface is essential for lighting calculations:

$$\vec{n}(u,v) = \frac{\partial S}{\partial u} \times \frac{\partial S}{\partial v}$$

For implicit surfaces F(x,y,z) = 0, the normal is the gradient: $\vec{n} = \nabla F$.

---

## 8. Interpolation vs Approximation

| Type | Curve passes through points? | Control | Smoothness |
|:-----|:---------------------------:|:-------:|:-----------|
| **Interpolation** | ✓ Yes, all data points | Less intuitive | May oscillate (Runge's phenomenon) |
| **Approximation** | ✗ Shapes near control polygon | Intuitive manipulation | Naturally smooth |

Bézier and B-spline curves **approximate** (don't pass through) interior control points, which gives better smoothness properties.
