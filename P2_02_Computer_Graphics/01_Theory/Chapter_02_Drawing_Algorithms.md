# Chapter 02: Drawing Algorithms

## 1. Introduction

Drawing algorithms convert mathematical descriptions of geometric primitives into pixel coordinates on a raster display. The key challenge is doing this **efficiently** using only **integer arithmetic** where possible.

---

## 2. Line Drawing Algorithms

### 2.1 DDA (Digital Differential Analyzer)

An incremental algorithm that calculates pixel positions by stepping along the line using floating-point arithmetic.

**Algorithm:**

Given endpoints (x₁, y₁) and (x₂, y₂):
1. Compute: dx = x₂ − x₁, dy = y₂ − y₁
2. Steps = max(|dx|, |dy|)
3. x_increment = dx / steps, y_increment = dy / steps
4. Start at (x₁, y₁), plot pixel, increment by (x_inc, y_inc) for each step

**Worked Example:** Draw line from (2, 3) to (7, 6)

| Step | x | y | Plot (round) |
|:----:|:---:|:---:|:--------:|
| 0 | 2.0 | 3.0 | (2, 3) |
| 1 | 3.0 | 3.6 | (3, 4) |
| 2 | 4.0 | 4.2 | (4, 4) |
| 3 | 5.0 | 4.8 | (5, 5) |
| 4 | 6.0 | 5.4 | (6, 5) |
| 5 | 7.0 | 6.0 | (7, 6) |

```
  6 │          ●
  5 │       ●  ●
  4 │    ●  ●
  3 │ ●  ●
  2 │
    └──────────────
      2  3  4  5  6  7
```

**Limitation:** Uses floating-point operations, which are slow and accumulate rounding errors.

### 2.2 Bresenham's Line Algorithm

Uses **only integer arithmetic** — avoids floating-point entirely. It decides between two candidate pixels based on a **decision parameter**.

**Derivation (for 0 < slope < 1):**

For a line y = mx + b with 0 ≤ m ≤ 1, at each step we move x by +1 and choose between:
- East pixel (x+1, y) 
- Northeast pixel (x+1, y+1)

**Decision parameter:** d = 2dy − dx (initially)

- If d < 0: choose East, update d = d + 2dy
- If d ≥ 0: choose NorthEast, update d = d + 2(dy − dx)

**Worked Example:** Draw line from (1, 1) to (8, 5)
- dx = 7, dy = 4
- Initial d = 2(4) − 7 = 1

| Step | d | Decision | Plot | New d |
|:----:|:---:|:--------:|:----:|:-----:|
| 0 | — | — | (1,1) | 1 |
| 1 | 1 | NE (d≥0) | (2,2) | 1+2(4−7) = −5 |
| 2 | −5 | E (d<0) | (3,2) | −5+2(4) = 3 |
| 3 | 3 | NE | (4,3) | 3−6 = −3 |
| 4 | −3 | E | (5,3) | −3+8 = 5 |
| 5 | 5 | NE | (6,4) | 5−6 = −1 |
| 6 | −1 | E | (7,4) | −1+8 = 7 |
| 7 | 7 | NE | (8,5) | — |

```
  5 │                ●
  4 │          ●  ●
  3 │       ●  ●
  2 │    ●  ●
  1 │ ●
    └──────────────────
      1  2  3  4  5  6  7  8
```

**For other octants:** Transform coordinates to map into the first octant, apply algorithm, then map back.

### 2.3 DDA vs Bresenham Comparison

| Feature | DDA | Bresenham |
|:--------|:---:|:---------:|
| Arithmetic | Floating-point | Integer only |
| Speed | Slower | Faster |
| Rounding errors | Accumulates | None |
| Implementation | Simpler | Slightly complex |
| Hardware suitability | Poor | Excellent (VLSI) |

---

## 3. Circle Drawing Algorithms

### 3.1 Eight-Way Symmetry

A circle has 8-fold symmetry. Computing pixels in one octant (45° arc) gives all 8 symmetric points:

```
If point (x, y) is on circle, so are:
  (x,y)   (-x,y)   (x,-y)   (-x,-y)
  (y,x)   (-y,x)   (y,-x)   (-y,-x)

        (-x,y)  ╱─────╲  (x,y)
       (-y,x) ╱    │    ╲ (y,x)
             ╱     │     ╲
    ─────────  ────●────  ─────────
             ╲     │     ╱
       (-y,-x)╲   │    ╱ (y,-x)
       (-x,-y) ╲─────╱  (x,-y)
```

This means we only need to compute **1/8th** of the circle — the rest follows from symmetry.

### 3.2 Midpoint Circle Algorithm

Based on choosing between two candidate pixels by evaluating a **circle function** at the midpoint between them.

**Circle function:** f(x, y) = x² + y² − r²
- f < 0: point is inside circle
- f = 0: point is on circle
- f > 0: point is outside circle

**Algorithm:** Start at (0, r). At each step, choose between East (x+1, y) and SouthEast (x+1, y−1):

**Decision parameter:** d = f(x+1, y−½) = (x+1)² + (y−½)² − r²

- If d < 0: choose East (E), d_next = d + 2x + 3
- If d ≥ 0: choose SouthEast (SE), d_next = d + 2(x − y) + 5
- Initial d = 5/4 − r (use d = 1 − r for integer version)

**Worked Example:** Circle with r = 8, starting at (0, 8)

| Step | (x, y) | d | Decision |
|:----:|:------:|:---:|:--------:|
| 0 | (0, 8) | −7 | E |
| 1 | (1, 8) | −4 | E |
| 2 | (2, 8) | 1 | SE |
| 3 | (3, 7) | −6 | E |
| 4 | (4, 7) | 3 | SE |
| 5 | (5, 6) | — | (x ≥ y, stop) |

Total circle pixels = 8 × (points in octant).

### 3.3 Bresenham's Circle Algorithm

Similar integer-only approach. The decision variable selects between horizontal and diagonal moves based on the error relative to the true circle.

---

## 4. Ellipse Drawing: Midpoint Ellipse Algorithm

An ellipse has **4-way symmetry** (not 8-way). The algorithm divides the first quadrant into **two regions**:

```
Region 1: slope > −1          Region 2: slope < −1
(step in x direction)          (step in y direction)

        Region 2
     ╱──────────╲
    ╱  Region 1  ╲
   ╱──────────────╲
  │       ●        │    Boundary: where slope = −1
   ╲──────────────╱     i.e., where ry²·x = rx²·y
    ╲              ╱
     ╲────────────╱
```

**Decision parameters** differ for each region:

| Region | Candidate choices | Transition condition |
|:------:|:-----------------|:--------------------|
| Region 1 | East or SouthEast | Switch when ry²(x+1) ≥ rx²(y−½) |
| Region 2 | South or SouthEast | Until y = 0 |

---

## 5. Polygon Filling

### 5.1 Scan-Line Fill Algorithm

Fills a polygon by processing one horizontal scan line at a time.

**Data Structures:**
- **Edge Table (ET):** For each scan line, stores edges starting at that y-value
- **Active Edge Table (AET):** Edges currently crossing the scan line

**Algorithm:**
1. Build Edge Table from polygon edges
2. For each scan line y:
   - Add new edges from ET to AET
   - Sort AET by x-intersection
   - Fill pixels between pairs of intersections: (x₁,y)→(x₂,y), (x₃,y)→(x₄,y), ...
   - Remove edges where y_max = current y
   - Update x-intersections for remaining edges

```
Polygon:                    Scan-line processing:
    ╱╲                     y=4: fill between edges
   ╱  ╲                   y=3: ████████
  ╱    ╲                  y=2: ██████████████
 ╱      ╲                 y=1: ████████████████████
╱────────╲                y=0: bottom edge
```

### 5.2 Seed Fill Algorithms

Start from a point inside the polygon and spread outward.

| Algorithm | Connectivity | Fills |
|:----------|:------------|:------|
| **Boundary Fill** | 4-connected or 8-connected | Until boundary color reached |
| **Flood Fill** | 4-connected or 8-connected | Replace all connected same-color pixels |

```
4-connectivity:     8-connectivity:
     ●                 ●  ●  ●
  ●  ●  ●             ●  ●  ●
     ●                 ●  ●  ●
(up/down/left/right)  (+ diagonals)
```

---

## 6. Anti-Aliasing for Lines and Curves

### 6.1 The Aliasing Problem

```
Ideal line:              Rasterized (aliased):
    ╱                       ██
   ╱                      ██
  ╱                     ██
 ╱                    ██
(smooth diagonal)    (staircase / "jaggies")
```

### 6.2 Wu's Anti-Aliasing Algorithm

Assigns **intensity proportional to pixel coverage**. For a pixel partially covered by the line, its brightness is reduced.

```
Without anti-aliasing:     With anti-aliasing:
     ██                      ██
    ██                      ░██
   ██                      ░██░
  ██                       ██░
(harsh edges)             (smooth gradient at edges)
```

| Technique | Approach | Speed |
|:----------|:---------|:------|
| **Pre-filtering** | Compute area coverage analytically | Moderate |
| **Post-filtering** | Supersample then filter down | Slow |
| **Wu's Algorithm** | Weighted pixel intensities | Fast |

---

## 7. Parallel Versions of Drawing Algorithms

The raster nature of graphics makes it naturally parallelizable:

| Parallelization Strategy | Description |
|:------------------------|:-----------|
| **Tile-based** | Divide screen into tiles; each processor handles one tile |
| **Scan-line** | Different processors handle different scan lines |
| **Primitive-level** | Different processors rasterize different primitives |
| **Pixel-level (GPU)** | Each pixel/fragment computed independently (fragment shaders) |

Modern GPUs execute thousands of fragment shader instances simultaneously, making rasterization inherently parallel.

