# Chapter 07: Hidden Lines and Surfaces

## 1. Introduction

When rendering a 3D scene, surfaces closer to the viewer **occlude** surfaces behind them. Hidden surface removal (visible surface determination) algorithms determine which surfaces are visible from the viewing position and which are hidden.

---

## 2. Classification of Algorithms

| Category | Works in | Determines | Examples |
|:---------|:---------|:----------|:---------|
| **Object-space** | World/object coordinates | Visible parts of each object | Painter's, BSP, ray casting |
| **Image-space** | Pixel/screen coordinates | Visible surface at each pixel | Z-buffer, scan-line |

| Comparison | Object-Space | Image-Space |
|:-----------|:------------|:------------|
| Precision | World coordinate precision | Pixel resolution precision |
| Complexity (n objects) | O(n²) comparisons typical | O(n × pixels) |
| Best for | Vector displays, few objects | Raster displays, complex scenes |

---

## 3. Back-Face Culling

The simplest optimization — **eliminates faces facing away from the viewer** before any rendering.

**Test:** For a face with outward normal **n** and view vector **v** (from surface to eye):
- If **n · v** < 0 → back-face → **cull** (don't render)
- If **n · v** ≥ 0 → front-face → render

```
  View direction →

  ┌──────┐
  │Front │ n → (toward viewer) → n·v > 0 → VISIBLE
  │ face │
  └──────┘

  ┌──────┐
  │Back  │ n ← (away from viewer) → n·v < 0 → CULLED
  │ face │
  └──────┘
```

**In screen space (for triangles):** Compute the signed area. If vertices are counterclockwise → front-face; clockwise → back-face (convention-dependent).

| Advantage | Limitation |
|:----------|:----------|
| Very fast — simple dot product | Only works for **closed convex** objects |
| Eliminates ~50% of faces | Cannot handle mutual occlusion of front faces |
| O(1) per face | Must be combined with other algorithms |

---

## 4. Z-Buffer (Depth Buffer) Algorithm

The **most widely used** hidden surface algorithm, implemented in hardware on all modern GPUs.

### 4.1 Algorithm

```
Initialize:
  Frame buffer ← background color for all pixels
  Z-buffer ← maximum depth (far plane) for all pixels

For each polygon/primitive:
  For each pixel (x, y) covered by the polygon:
    Compute depth z at (x, y)
    If z < Z-buffer[x][y]:         // closer than current
      Z-buffer[x][y] = z          // update depth
      Frame_buffer[x][y] = color  // update color
```

### 4.2 Visualization

```
Scene (side view):        Z-buffer result:
                          
  Viewer → ┌─┐  ┌──┐     Pixel: show whichever
            │A│  │B │     object has smaller z
            │ │  │  │     
            └─┘  └──┘     A is closer at left pixels
         z=3    z=7        B is closer at right pixels
```

### 4.3 Properties

| Feature | Detail |
|:--------|:------|
| **Time** | O(n × avg_polygon_area) — linear in # pixels covered |
| **Space** | Frame buffer + depth buffer (same resolution) |
| **Advantages** | Simple, hardware-accelerated, handles any geometry, no sorting needed |
| **Disadvantages** | Z-fighting, memory for depth buffer, no transparency handling |

### 4.4 Z-Fighting Problem

When two surfaces have nearly identical z-values, floating-point precision errors cause **flickering artifacts** as one surface randomly appears in front of the other.

**Solutions:**

| Solution | Description |
|:---------|:-----------|
| **Polygon offset** | Slightly shift one surface's depth values |
| **Increase precision** | Use 32-bit instead of 16-bit depth buffer |
| **Adjust near/far planes** | Reduce depth range to improve precision |
| **Logarithmic depth** | Non-linear depth mapping for better distribution |

---

## 5. Painter's Algorithm (Depth-Sort)

**Idea:** Sort all polygons by depth (farthest to nearest) and draw them in that order. Near polygons **overwrite** far ones naturally.

```
Drawing order (back to front):
  Step 1: Draw sky (farthest)     ░░░░░░░░░░
  Step 2: Draw mountain           ░░╱╲╱╲░░░░
  Step 3: Draw house (nearest)    ░░╱╲╱╲░░░░
                                   ┌──┐
                                   │  │
                                   └──┘
```

### 5.1 Problems

| Problem | Description | Solution |
|:--------|:-----------|:---------|
| **Cyclic overlap** | A in front of B, B in front of C, C in front of A | Split polygons |
| **Intersecting polygons** | Two polygons pierce each other | Split at intersection |
| **Sort ambiguity** | Complex depth ordering | Additional depth tests |

```
Cyclic overlap (no valid sort order):
    ┌──┐
    │A │──┐
    └──│B │──┐
       └──│C │──→ C overlaps A!
          └──┘
```

---

## 6. BSP Trees (Binary Space Partitioning)

### 6.1 Concept

Recursively divide space using **splitting planes** (usually polygon planes). The BSP tree encodes visibility ordering — traversing front-to-back or back-to-front gives correct painter's ordering.

### 6.2 Construction

1. Choose a polygon as the **splitting plane**
2. Classify all other polygons as **front**, **back**, or **spanning** (split spanning polygons)
3. Recursively build left (back) and right (front) subtrees

```
BSP Tree for a scene:

Scene:           BSP Tree:
  ┌─┐                 [A]
  │A│               ╱     ╲
  └─│─┐          [B]       [C]
     │B│        (behind A)  (in front of A)
     └─│───┐
       │ C │
       └───┘
```

### 6.3 Traversal for Rendering

To render back-to-front from viewpoint V:
```
BSP_Render(node, V):
  if V is in front of node's plane:
    BSP_Render(back_child)     // draw far side first
    draw(node.polygon)         // draw this polygon
    BSP_Render(front_child)    // draw near side last (overwrites)
  else:
    BSP_Render(front_child)
    draw(node.polygon)
    BSP_Render(back_child)
```

| Advantage | Disadvantage |
|:----------|:------------|
| No sorting at render time | Expensive construction (preprocessing) |
| Correct for any viewpoint | Static geometry only (rebuild for dynamic) |
| Works for concave/complex scenes | Polygon splitting increases count |
| O(n) render time | Construction can increase polygon count |

---

## 7. Scan-Line Algorithm

Processes the scene **one horizontal scan line at a time**, combining hidden surface removal with rasterization.

### 7.1 Data Structures

| Structure | Contents |
|:----------|:--------|
| **Edge Table (ET)** | All polygon edges indexed by starting scan line |
| **Active Edge Table (AET)** | Edges currently intersecting the scan line |
| **Polygon Table** | Polygon attributes (normal, color, depth equation) |

### 7.2 Algorithm

```
For each scan line y:
  1. Add new edges from ET to AET
  2. Sort AET by x-intersection
  3. For each pair of x-intersections:
     - Determine which polygon is closest (compute z)
     - Fill pixels with that polygon's color
  4. Remove finished edges from AET
  5. Update x-intersections for next scan line
```

```
Scan line processing:
          Polygon A      Polygon B
  y=5:   ████████░░░░░░░████████
  y=4:   ██████████░░░██████████    A or B visible
  y=3:   ████████████████████████   depends on depth
  y=2:   ████████████████████████
```

| Advantage | Disadvantage |
|:----------|:------------|
| Memory efficient (one scan line at a time) | Complex implementation |
| Naturally integrates with rasterization | Difficult for curved surfaces |
| Can handle transparency | Performance degrades with many polygons |

---

## 8. Ray Casting (Z-Buffer variant)

For each pixel, cast a ray from the eye through the pixel into the scene. The **first surface hit** is visible.

```
Eye ●──────→ pixel (x,y) ──────→ ● Hit surface A (z=5)
                                   ● Miss surface B (z=10, behind A)
```

| Feature | Z-Buffer | Ray Casting |
|:--------|:--------:|:-----------:|
| Per-pixel depth test | ✓ | ✓ |
| Reflections/shadows | ✗ (need extra passes) | ✓ (extend to ray tracing) |
| Hardware acceleration | ✓ (GPU) | Emerging (RT cores) |
| Computation | Rasterization-based | Ray-object intersection |

---

## 9. Occlusion Culling

An optimization that skips rendering objects **completely hidden** behind other objects, before rasterization.

| Technique | Description |
|:----------|:-----------|
| **Hierarchical Z-buffer** | Coarse depth test using mipmap of Z-buffer |
| **Occluder selection** | Choose large near objects as occluders |
| **Portal culling** | For indoor scenes — only render through visible doorways |
| **PVS (Potentially Visible Set)** | Precompute visible areas from each cell |

---

## 10. Algorithm Comparison Summary

| Algorithm | Type | Time | Space | Handles Dynamic Scenes | Hardware Support |
|:----------|:-----|:-----|:------|:---------------------:|:---------------:|
| Back-face Culling | Object | O(n) | O(1) | ✓ | ✓ |
| Z-Buffer | Image | O(n·p) | O(pixels) | ✓ | ✓ (standard GPU) |
| Painter's | Object→Image | O(n log n) | O(n) | ✓ | ✗ |
| BSP Tree | Object | O(n) render | O(n) tree | ✗ (static) | ✗ |
| Scan-Line | Image | O(n·p) | O(scan line) | ✓ | ✗ |
| Ray Casting | Image | O(pixels·n) | O(1/pixel) | ✓ | ✓ (RT cores) |

Where n = number of polygons, p = average polygon pixel coverage.
