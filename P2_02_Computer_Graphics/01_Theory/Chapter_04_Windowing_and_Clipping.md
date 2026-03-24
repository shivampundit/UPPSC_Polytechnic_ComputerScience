# Chapter 04: Windowing and Clipping

## 1. Introduction

In 2D graphics, a scene described in **world coordinates** must be mapped to a **viewport** on the display device. Only the portion of the scene within a defined **window** is visible. **Clipping** removes primitives (or parts of primitives) that fall outside this window.

---

## 2. Window-Viewport Transformation

### 2.1 Definitions

| Term | Definition |
|:-----|:----------|
| **Window** | A rectangular region in world coordinates defining what is visible |
| **Viewport** | A rectangular region on the display device (screen coordinates) |
| **NDC** | Normalized Device Coordinates [0,1] × [0,1] — device-independent intermediate |

```
World Coordinates:              Screen (Device) Coordinates:
┌─────────────────────┐        ┌─────────────────────────┐
│                     │        │  ┌────────┐              │
│   ┌─────────┐       │        │  │Viewport│              │
│   │ Window  │       │  ───→  │  │(mapped)│              │
│   │ (visible│       │        │  │        │              │
│   │  region)│       │        │  └────────┘              │
│   └─────────┘       │        │                         │
│    scene continues   │        │    Display screen        │
└─────────────────────┘        └─────────────────────────┘
```

### 2.2 Mapping Formulas

Given window bounds (xw_min, yw_min) to (xw_max, yw_max) and viewport bounds (xv_min, yv_min) to (xv_max, yv_max):

$$x_v = x_{v_{min}} + (x_w - x_{w_{min}}) \times \frac{x_{v_{max}} - x_{v_{min}}}{x_{w_{max}} - x_{w_{min}}}$$

$$y_v = y_{v_{min}} + (y_w - y_{w_{min}}) \times \frac{y_{v_{max}} - y_{v_{min}}}{y_{w_{max}} - y_{w_{min}}}$$

**As a matrix (composite transformation):**
1. Translate window to origin: T(−xw_min, −yw_min)
2. Scale to viewport size: S(sx, sy) where sx = (xv_max−xv_min)/(xw_max−xw_min)
3. Translate to viewport position: T(xv_min, yv_min)

### 2.3 Aspect Ratio

If the window and viewport aspect ratios differ, the image will be **distorted** (stretched/compressed). Solutions:
- Match aspect ratios
- Add padding (letterboxing)
- Crop to fit

---

## 3. Line Clipping Algorithms

### 3.1 Cohen-Sutherland Algorithm

Assigns a **4-bit region code (outcode)** to each endpoint based on its position relative to the clip window.

```
        Above
     1001 │ 1000 │ 1010
    ──────┼──────┼──────
     0001 │ 0000 │ 0010     Bit assignment:
   Left   │Window│  Right    Bit 1 (left):   x < xmin
    ──────┼──────┼──────     Bit 2 (right):  x > xmax
     0101 │ 0100 │ 0110     Bit 3 (below):  y < ymin
          │Below │           Bit 4 (above):  y > ymax
```

**Algorithm:**
1. Compute outcodes for both endpoints (code1, code2)
2. **Trivial Accept:** code1 OR code2 = 0000 → both inside, draw entire line
3. **Trivial Reject:** code1 AND code2 ≠ 0000 → both on same outside side, discard
4. Otherwise: Compute intersection with clip boundary, replace outside endpoint, repeat

**Worked Example:**

| Line | P1 code | P2 code | OR | AND | Result |
|:-----|:--------|:--------|:--:|:---:|:-------|
| L1 | 0000 | 0000 | 0000 | 0000 | Trivial Accept |
| L2 | 0001 | 1010 | 1011 | 0000 | Needs clipping |
| L3 | 0001 | 0101 | 0101 | 0001 | Trivial Reject |

```
     ╱L3                Inside window:
    ╱   ┌───────────┐     L1: completely inside ✓
   ╱    │ L1────────│     L2: partially inside (clip)
        │       ╲   │     L3: completely outside ✗
        │    L2──╲──│───
        └───────────┘ ╲
```

### 3.2 Liang-Barsky Algorithm

Uses the **parametric form** of a line: P(t) = P1 + t(P2 − P1), where t ∈ [0, 1].

Clipping conditions become inequalities:
- xmin ≤ x1 + t·dx ≤ xmax
- ymin ≤ y1 + t·dy ≤ ymax

Rewritten as: t·(−pk) ≤ qk for four boundaries, where:

| Boundary | pk | qk |
|:---------|:---|:---|
| Left | −dx | x1 − xmin |
| Right | dx | xmax − x1 |
| Bottom | −dy | y1 − ymin |
| Top | dy | ymax − y1 |

**Compute t_enter = max(0, all t where entering) and t_exit = min(1, all t where leaving).**
- If t_enter < t_exit → visible segment exists [t_enter, t_exit]
- Otherwise → line is completely outside

**Advantages over Cohen-Sutherland:** Fewer intersection calculations, especially for large clip windows.

### 3.3 Algorithm Comparison

| Feature | Cohen-Sutherland | Liang-Barsky | Nicholl-Lee-Nicholl |
|:--------|:----------------|:-------------|:-------------------|
| Approach | Region codes | Parametric | Case analysis |
| Clip operations | May need multiple | Single pass | Single pass |
| Best for | Many trivial accepts/rejects | General lines | Lines mostly inside |
| Complexity | Simple to implement | Moderate | Complex, fast |

---

## 4. Polygon Clipping

### 4.1 Sutherland-Hodgman Algorithm

Clips a polygon against each window boundary **one at a time** (left, right, bottom, top). Each boundary clip may add, remove, or modify vertices.

**For each clip boundary, process every edge (Vi → Vi+1):**

| Case | Vi position | Vi+1 position | Action |
|:-----|:-----------|:-------------|:-------|
| 1 | Inside | Inside | Output Vi+1 |
| 2 | Inside | Outside | Output intersection point |
| 3 | Outside | Outside | Output nothing |
| 4 | Outside | Inside | Output intersection point AND Vi+1 |

```
Original polygon:           After left-clip:         After right-clip:
   ╱╲                          │╲                       │╲
  ╱  ╲                         │ ╲                      │ ╲
 ╱    ╲         │              │  ╲        │            │  │
╱──────╲        │         ─────│───╲       │       ─────│──│
  (extends      │ clip        (left │      │ clip      (both│
   past left    │ edge         clipped)    │ edge     clipped)
   boundary)
```

**Limitation:** Can produce extra edges on concave polygons.

### 4.2 Weiler-Atherton Algorithm

Handles **concave polygons** and **polygons with holes** correctly by tracking entry and exit points along the clip boundary.

**Approach:**
1. Find all intersection points between polygon edges and clip boundary
2. Label intersections as "entering" or "leaving" the clip region
3. Traverse polygon edges, switching between the polygon boundary and clip boundary at intersection points

| Feature | Sutherland-Hodgman | Weiler-Atherton |
|:--------|:------------------|:---------------|
| Convex polygons | ✓ Correct | ✓ Correct |
| Concave polygons | May produce artifacts | ✓ Correct |
| Multiple output polygons | ✗ No | ✓ Yes |
| Complexity | Simple | More complex |

---

## 5. Text and Point Clipping

### Point Clipping
A point (x, y) is visible if and only if:
- xmin ≤ x ≤ xmax AND ymin ≤ y ≤ ymax

### Character/Text Clipping

| Strategy | Description | Effect |
|:---------|:-----------|:-------|
| **All-or-none** | Clip entire string if any character is outside | Simple, conservative |
| **Character-level** | Clip individual characters outside window | Better, some characters missing |
| **Pixel-level** | Clip at pixel level within characters | Best quality, most expensive |

---

## 6. 3D Clipping

In 3D, clipping occurs against the **view volume** (a truncated pyramid for perspective, a rectangular parallelepiped for parallel projection).

```
Perspective View Volume (Frustum):    Parallel View Volume:
        ╱────╲                        ┌─────────┐
       ╱      ╲                       │         │
      ╱  near  ╲                      │ near    │
     ╱──────────╲                     │         │
    ╱    far     ╲                    │ far     │
   ╱──────────────╲                   └─────────┘
  (eye/camera)
```

After the **projection transformation**, the view volume is mapped to a canonical cube (e.g., [−1, 1]³ in NDC). Clipping in this normalized space uses the same 2D clipping algorithms extended with an additional z-coordinate check:

- −w ≤ x ≤ w
- −w ≤ y ≤ w
- −w ≤ z ≤ w (in homogeneous clip coordinates)

The perspective divide (x/w, y/w, z/w) occurs **after** clipping to avoid dividing by negative w values.
