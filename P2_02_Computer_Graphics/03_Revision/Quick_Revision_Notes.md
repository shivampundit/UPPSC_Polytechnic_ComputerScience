# Quick Revision Notes: Computer Graphics

## 1. Graphics Systems & Display Technologies

### Display Types
| Type | Scan Method | Pros | Cons | Use Case |
|------|-------------|------|------|----------|
| **Random/Vector** | Beam traces lines | Smooth lines, low memory | Complex objects flicker | CAD, line drawings |
| **Raster** | Line-by-line scan | Complex scenes, color | Jagged lines (aliasing) | Modern displays |

### Key Components
- **Frame Buffer:** Memory storing pixel values (Resolution × Color depth)
  - Example: 1920×1080 × 24 bits = 6.2 MB
- **Video Controller:** Reads frame buffer at refresh rate (60-144 Hz)
- **Refresh CRT:** Electron beam scans phosphor screen
  - Interlaced (e.g., 1080i): Odd/even lines alternately — flicker
  - Non-interlaced (progressive): All lines each frame — smooth
- **Raster Systems:** Resolution (e.g., 1920×1080), aspect ratio (16:9), color depth (24-bit True Color)

---

## 2. Output Primitives & Line Drawing

### DDA (Digital Differential Analyzer)
```
For each step:
  x₊₁ = x + Δx
  y₊₁ = y + Δy
  Round and plot
```
- **Pros:** Simple, uses floating point
- **Cons:** Slow rounding, accumulation errors

### Bresenham's Line Algorithm
- **Integer-only arithmetic** (fast!)
- **Decision parameter:** Chooses next pixel E or NE based on distance
- **Midpoint approach:** Tests which side of line the midpoint falls
- **Advantages:** Faster than DDA, no rounding errors, hardware-friendly

### Circle Drawing
1. **Midpoint Circle Algorithm**
   - 8-way symmetry: Plot 8 pixels per calculation
   - Decision parameter: $d_k = (x_k+1)² + (y_k-0.5)² - r²$
   - If $d_k < 0$: midpoint inside → select E pixel
   - If $d_k ≥ 0$: midpoint outside → select SE pixel

2. **Bresenham's Circle**
   - Pure integer arithmetic
   - Only 1/8 arc calculated, rest by symmetry

### Ellipse
- **Midpoint Ellipse:** Similar to circle but two decision regions (slope < -1 and > -1)
- **Equation:** $\frac{x²}{a²} + \frac{y²}{b²} = 1$

---

## 3. 2D Transformations

### Basic Transformations (Homogeneous Coordinates)
| Transform | Matrix | Effect |
|-----------|--------|--------|
| **Translation** | $\begin{bmatrix} 1 & 0 & t_x \\ 0 & 1 & t_y \\ 0 & 0 & 1 \end{bmatrix}$ | Moves object by $(t_x, t_y)$ |
| **Scaling** | $\begin{bmatrix} s_x & 0 & 0 \\ 0 & s_y & 0 \\ 0 & 0 & 1 \end{bmatrix}$ | Scales by factors $s_x, s_y$ |
| **Rotation** | $\begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$ | Rotates by $\theta$ CCW about origin |

### Composite Transformations
- **Order matters!** $T_1 \cdot T_2 ≠ T_2 \cdot T_1$ (non-commutative)
- **Rotation about arbitrary point $(x_c, y_c)$:**
  1. Translate to origin: $T(-x_c, -y_c)$
  2. Rotate: $R(\theta)$
  3. Translate back: $T(x_c, y_c)$
  - Combined: $M = T(x_c, y_c) \cdot R(\theta) \cdot T(-x_c, -y_c)$

### Other Transformations
- **Reflection:**
  - About x-axis: $(x, y) \to (x, -y)$
  - About y-axis: $(x, y) \to (-x, y)$
  - About line y = x: $(x, y) \to (y, x)$
- **Shearing:**
  - X-shear: $x' = x + sh_x \cdot y$
  - Y-shear: $y' = y + sh_y \cdot x$

---

## 4. Windowing & Clipping

### Windowing Concepts
- **World Coordinates:** Infinite space where objects defined
- **Window:** Rectangular area in world coordinates to view
- **Viewport:** Area on screen where window mapped
- **Window-to-Viewport Mapping:**
  ```
  sx = (xvmax - xvmin) / (xwmax - xwmin)
  sy = (yvmax - yvmin) / (ywmax - ywmin)
  xv = xvmin + (xw - xwmin) * sx
  yv = yvmin + (yw - ywmin) * sy
  ```

### Cohen-Sutherland Line Clipping
- **4-bit region codes:** TBRL (Top, Bottom, Right, Left)
  - Inside window: 0000
  - Above: 1000, Below: 0100, Right: 0010, Left: 0001
- **Algorithm:**
  1. Both endpoints inside (0000 & 0000 = 0000): **Accept**
  2. Both endpoints share outside region (code1 & code2 ≠ 0): **Reject**
  3. Otherwise: **Clip** — divide line and test recursively

### Sutherland-Hodgeman Polygon Clipping
- **Pipeline approach:** Clip against each window edge sequentially
- **Four edge clippers:** Left → Right → Bottom → Top
- **For each edge:**
  - Inside→Inside: Output vertex
  - Inside→Outside: Output intersection
  - Outside→Inside: Output intersection + vertex
  - Outside→Outside: No output

### Liang-Barsky Algorithm
- **Parametric line:** $P(t) = P_1 + t(P_2 - P_1)$ where $0 ≤ t ≤ 1$
- **Four inequalities** for window edges
- **Faster** than Cohen-Sutherland (no subdivision)

---

## 5. 3D Concepts & Transformations

### 3D Primitives
- **Polygon Mesh:** Vertices + Edges + Faces (representation of 3D surface)
- **Polyhedra:** Closed polygon mesh (e.g., cube has 8 vertices, 12 edges, 6 faces)
- **Curved Surfaces:** Quadric surfaces (sphere, cylinder, cone) defined by equations

### 3D Transformations (4×4 Homogeneous Matrices)
| Transform | Effect |
|-----------|--------|
| **Translation** | $T(t_x, t_y, t_z)$ — move by vector |
| **Scaling** | $S(s_x, s_y, s_z)$ — scale along axes |
| **Rotation about X-axis** | $R_x(\theta)$ — rotates in YZ plane |
| **Rotation about Y-axis** | $R_y(\theta)$ — rotates in XZ plane |
| **Rotation about Z-axis** | $R_z(\theta)$ — rotates in XY plane |

### Projections
1. **Parallel Projection**
   - **Orthographic:** Projectors perpendicular to projection plane
     - Front/Top/Side views
     - Preserves sizes and angles (no foreshortening)
   - **Oblique:** Projectors at angle to projection plane
     - Cavalier (α = 45°), Cabinet (α = 63.4°)

2. **Perspective Projection**
   - **Center of projection (COP)** at finite distance
   - **Vanishing points:** Parallel lines converge
   - **Types:** 1-point, 2-point, 3-point perspective
   - **Realistic** depth cues (foreshortening)

**Comparison:**
| Property | Parallel | Perspective |
|----------|----------|-------------|
| COP | At infinity | Finite distance |
| Size preservation | Yes | No (smaller with distance) |
| Realism | Low | High |
| Use | Engineering drawings | Artistic rendering |

### Viewing Pipeline
```
Object Coords → World Coords → Viewing Coords → Projection → 
Device Coords → Screen Coords
```

---

## 6. Curves & Surfaces

### Parametric Cubic Curves
- **General form:** $P(u) = \sum_{i=0}^3 C_i B_i(u)$ where $u \in [0,1]$
- **Why cubic?** Balance between flexibility and computational cost

### Bézier Curves
- **Control points:** $P_0, P_1, P_2, P_3$
- **Bernstein basis:** $B_i^n(u) = \binom{n}{i} u^i (1-u)^{n-i}$
- **Properties:**
  - Passes through $P_0$ and $P_3$ (endpoints)
  - Tangent at $P_0$ is $P_1 - P_0$
  - Curve lies in **convex hull** of control points
  - **Variation diminishing:** No more oscillations than control polygon
- **de Casteljau algorithm:** Recursive subdivision for evaluation

### B-Splines
- **Local control:** Moving one control point affects only nearby curve
- **Basis functions:** $N_{i,k}(u)$ defined recursively
- **Advantages over Bézier:**
  - Continuity control (C⁰, C¹, C²)
  - Localized influence
  - Can represent open/closed curves

### Surfaces
- **Bézier Surface:**
  - Bicubic patch: $P(u,v) = \sum_{i=0}^3 \sum_{j=0}^3 C_{ij} B_i(u) B_j(v)$
  - 16 control points (4×4 grid)
- **B-Spline Surface:** Local control, smooth continuity
- **Applications:** CAD modeling, animation (smooth character surfaces)

---

## 7. Visible Surface Detection

### Problem: Which surfaces are visible from viewpoint?

### Depth Comparison Methods

#### 1. Z-Buffer (Depth Buffer)
- **Idea:** Store depth (z-value) for each pixel
- **Algorithm:**
  ```
  Initialize: z-buffer[x,y] = ∞, frame-buffer[x,y] = background
  For each polygon:
    For each pixel (x,y) in polygon's projection:
      Calculate z at (x,y)
      if z < z-buffer[x,y]:
        z-buffer[x,y] = z
        frame-buffer[x,y] = polygon color
  ```
- **Pros:** Simple, works for any scene, handles intersecting polygons
- **Cons:** Memory intensive (z-buffer same size as frame buffer)

#### 2. Painter's Algorithm (Depth Sorting)
- **Idea:** Sort polygons by depth, paint back-to-front
- **Steps:**
  1. Sort polygons by farthest z-value
  2. Paint in order (farthest first)
  3. Nearer polygons overwrite farther ones
- **Problem:** Cyclic overlaps (A behind B, B behind C, C behind A) — no solution!
- **Not robust** for complex scenes

#### 3. Scan-Line Algorithm
- **Combines:** Scan-line rendering + depth sorting
- **Only active polygons** on current scan line considered
- **Efficient:** Less memory than z-buffer

#### 4. Area Subdivision (Warnock's Algorithm)
- **Recursive subdivision** of screen into quadrants
- **Test each region:**
  - Empty: fill with background
  - One polygon: fill with that color
  - Otherwise: subdivide further
- **Adaptive:** More detail where needed

### Back-Face Culling
- **Eliminates ~50%** of polygons (those facing away)
- **Test:** $\vec{N} \cdot \vec{V} < 0$ (normal · view direction)
- **Used as preprocessing** before other algorithms

### Comparison
| Algorithm | Memory | Speed | Robustness |
|-----------|--------|-------|------------|
| **Z-Buffer** | High (2 buffers) | Moderate | Excellent |
| **Painter's** | Low | Fast (if no cycles) | Poor (cyclic overlaps) |
| **Scan-Line** | Low | Fast | Good |
| **Area Subdivision** | Low | Slow (recursive) | Excellent |

---

## Quick Reference Tables

### Color Models
| Model | Components | Use |
|-------|------------|-----|
| **RGB** | Red, Green, Blue | Displays (additive) |
| **CMY** | Cyan, Magenta, Yellow | Printing (subtractive) |
| **HSV** | Hue, Saturation, Value | User-friendly color selection |

### Anti-Aliasing Techniques
- **Supersampling:** Render at higher resolution, downsample
- **Area Sampling:** Compute pixel coverage fraction
- **Pre-filtering:** Remove high frequencies before sampling

### Illumination Models
- **Ambient:** Constant background light
- **Diffuse:** Lambertian reflection (matte surfaces)
- **Specular:** Shiny highlights (Phong model)

---

## Important Formulas

### Line Drawing
- **Slope:** $m = \frac{y_2 - y_1}{x_2 - x_1}$
- **DDA step:** If $|m| < 1$: step in x; else: step in y

### Circle
- **Midpoint decision:** $d_k = (x_k+1)² + (y_k-0.5)² - r²$
- **8-way symmetry points:** $(x,y), (y,x), (-x,y), (-y,x), (x,-y), (y,-x), (-x,-y), (-y,-x)$

### Transformations
- **Rotation matrix:** $\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$
- **Composite:** $M_{final} = M_n \cdot M_{n-1} \cdot ... \cdot M_1$ (right-to-left)

### Projection
- **Perspective divide:** $(x, y, z) \to (\frac{x}{z}, \frac{y}{z}, 1)$ for simple perspective

---

## Exam Tips
- ✅ **Bresenham > DDA:** Justify with integer arithmetic advantage
- ✅ **Transformation order:** Practice composite matrix multiplication
- ✅ **Clipping:** Know when Cohen-Sutherland accepts/rejects immediately
- ✅ **Z-buffer vs Painter's:** Compare trade-offs (memory vs correctness)
- ✅ **Bézier properties:** Convex hull, endpoint interpolation, tangent vectors
- ✅ **Parallel vs Perspective:** Size preservation, vanishing points, use cases

---

**Total Topics Covered:** Display systems, Raster graphics, Line/Circle algorithms, 2D/3D transforms, Clipping, Projections, Curves (Bézier/B-spline), Visible surface detection

**Remember:** Computer Graphics = **Math + Algorithms + Visual Thinking**
