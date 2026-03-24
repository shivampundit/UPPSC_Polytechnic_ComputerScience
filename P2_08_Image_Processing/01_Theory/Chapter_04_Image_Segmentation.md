# Chapter 4: Image Segmentation

## Overview

Image segmentation partitions an image into meaningful regions based on some homogeneity criterion (intensity, color, texture). It is the bridge between image processing and image analysis.

### Segmentation Approaches

| Approach | Principle | Methods |
|---|---|---|
| **Edge-based** | Detect boundaries between regions | Gradient operators, Canny, Hough |
| **Threshold-based** | Classify pixels by intensity | Global, adaptive, Otsu's |
| **Region-based** | Group similar pixels into regions | Region growing, split-and-merge |
| **Morphological** | Shape-based operations | Erosion, dilation, watershed |

---

## Edge Detection

Edges correspond to significant local intensity changes — typically detected using derivatives.

### First-Order Edge Detectors (Gradient-Based)

Gradient magnitude: $|\nabla f| = \sqrt{G_x^2 + G_y^2} \approx |G_x| + |G_y|$
Gradient direction: $\theta = \tan^{-1}(G_y / G_x)$

| Operator | $G_x$ Kernel | $G_y$ Kernel | Characteristics |
|---|---|---|---|
| **Roberts** | $\begin{bmatrix}1&0\\0&-1\end{bmatrix}$ | $\begin{bmatrix}0&1\\-1&0\end{bmatrix}$ | 2×2; fast but noise-sensitive |
| **Prewitt** | $\begin{bmatrix}-1&0&1\\-1&0&1\\-1&0&1\end{bmatrix}$ | $\begin{bmatrix}-1&-1&-1\\0&0&0\\1&1&1\end{bmatrix}$ | 3×3; slight smoothing |
| **Sobel** | $\begin{bmatrix}-1&0&1\\-2&0&2\\-1&0&1\end{bmatrix}$ | $\begin{bmatrix}-1&-2&-1\\0&0&0\\1&2&1\end{bmatrix}$ | 3×3; more smoothing than Prewitt |

### Second-Order Edge Detectors

**Laplacian of Gaussian (LoG):** Apply Gaussian smoothing then Laplacian. Zero crossings indicate edges.

$$\nabla^2 G(x,y) = \left(\frac{x^2 + y^2 - 2\sigma^2}{\sigma^4}\right) e^{-(x^2+y^2)/2\sigma^2}$$

### Canny Edge Detector (Gold Standard)

Steps:
1. **Gaussian smoothing** — reduce noise
2. **Gradient computation** — magnitude and direction (Sobel)
3. **Non-maximum suppression** — thin edges to single-pixel width
4. **Double thresholding** — classify edges as strong, weak, or non-edge
5. **Edge tracking by hysteresis** — keep weak edges connected to strong edges

```
Original → Smooth → Gradient → Thin → Double → Track
                    Mag+Dir    Edges  Threshold  Hysteresis

Thresholds: T_high = strong edge, T_low = weak edge
  If pixel > T_high → strong edge (keep)
  If T_low < pixel ≤ T_high → weak edge (keep only if connected to strong)
  If pixel ≤ T_low → non-edge (discard)
```

---

## Edge Linking via Hough Transform

### Hough Transform for Lines

Transforms edge points from image space to parameter space. Each edge point $(x_i, y_i)$ votes for all lines passing through it.

**Normal parameterization** (avoids infinite slope):

$$\rho = x \cos\theta + y \sin\theta$$

```
Image Space:             Parameter Space (Hough Space):
                         ρ
  ● ● ●   (collinear    │    Peak at (ρ₀, θ₀)
    ● ●    edge points)  │       ★
      ●                  │
                         └──────────────→ θ
                         Each point in image → sinusoidal curve in Hough space
                         Intersection of curves → line parameters
```

**Algorithm:**
1. Create accumulator array A(ρ, θ)
2. For each edge pixel (x, y), for each θ: compute ρ = x cosθ + y sinθ, increment A(ρ, θ)
3. Find peaks in A — each peak represents a detected line

### Hough Transform for Circles

$$\text{Circle: } (x - a)^2 + (y - b)^2 = r^2$$

3D parameter space (a, b, r). Each edge pixel votes for all circles passing through it. Computationally expensive — often use gradient direction to reduce search.

---

## Thresholding

### Global Thresholding

A single threshold T applied to the entire image:

$$g(x,y) = \begin{cases} 1 & \text{if } f(x,y) > T \\ 0 & \text{if } f(x,y) \leq T \end{cases}$$

### Otsu's Method (Optimal Global Threshold)

Finds T that minimizes **within-class variance** (equivalently, maximizes **between-class variance**):

$$\sigma_B^2(T) = w_0(T) \cdot w_1(T) \cdot [\mu_0(T) - \mu_1(T)]^2$$

Where:
- $w_0, w_1$ = class probabilities (background, foreground)
- $\mu_0, \mu_1$ = class means

The optimal T maximizes $\sigma_B^2(T)$.

### Adaptive (Local) Thresholding

Uses different T for different regions — essential for non-uniform illumination:

| Method | Description |
|---|---|
| **Local mean** | T = mean intensity in neighborhood |
| **Chow-Kaneko** | Divide image into regions; threshold each based on histograms |
| **Niblack** | $T = mean + k \times stddev$ (k ≈ -0.2) |
| **Sauvola** | $T = mean \times [1 + k(stddev/R - 1)]$ (R = dynamic range) |

---

## Region-Based Segmentation

### Region Growing

Start from seed points; iteratively add neighboring pixels that satisfy a homogeneity criterion (e.g., intensity difference < threshold).

```
Algorithm:
1. Select seed points
2. For each seed, examine neighbors
3. If neighbor satisfies criterion → add to region, mark as processed
4. Repeat until no more pixels can be added
5. Result: connected regions
```

### Region Splitting and Merging

Based on **quadtree** decomposition:

```
┌───────────────────┐    Split non-homogeneous:    ┌────────┬────────┐
│                   │                               │        │        │
│  Non-homogeneous  │    ──────────→                ├────────┤  Ok    │
│                   │                               │ Ok     │        │
│                   │                               │        ├───┬────┤
└───────────────────┘                               └────────┴───┴────┘
                          
Then merge adjacent homogeneous regions.
```

**Algorithm:**
1. **Split:** If a region is not homogeneous, split into 4 quadrants
2. **Merge:** If adjacent regions have similar properties, merge them
3. Repeat until no further splits or merges possible

---

## Morphological Processing

### Structuring Element

A small shape (often 3×3) used as a probe:

```
Common structuring elements:
  ┌───┐   ┌───┐   ┌───┐
  │ 1 │   │111│   │010│
  │111│   │111│   │111│
  │ 1 │   │111│   │010│
  └───┘   └───┘   └───┘
  Cross    Square   Diamond
```

### Basic Operations

| Operation | Definition | Effect on Binary Image |
|---|---|---|
| **Erosion** ($A \ominus B$) | Set of all points $z$ such that $B_z \subseteq A$ | Shrinks objects, removes small protrusions |
| **Dilation** ($A \oplus B$) | Set of all points $z$ such that $B_z \cap A \neq \emptyset$ | Expands objects, fills small gaps |
| **Opening** ($A \circ B = (A \ominus B) \oplus B$) | Erosion then dilation | Smooths contours, removes narrow protrusions |
| **Closing** ($A \bullet B = (A \oplus B) \ominus B$) | Dilation then erosion | Smooths contours, fills narrow gaps |

### Visual Effect

```
Original:        Erosion:         Dilation:
████████         ░██████░         ██████████
██    ██         ░░    ░░         ██░░░░░░██
████████         ░██████░         ██████████

Opening:         Closing:
(erode+dilate)   (dilate+erode)
Removes thin     Fills thin
protrusions      gaps
```

### Properties

| Property | Erosion | Dilation |
|---|---|---|
| Dual of | Dilation | Erosion |
| Commutative | No | Yes |
| Associative | Yes | Yes |
| Extensive | No ($A \ominus B \subseteq A$) | Yes ($A \subseteq A \oplus B$) |
| Idempotent | No | No |

Opening and closing are **idempotent**: $(A \circ B) \circ B = A \circ B$ and $(A \bullet B) \bullet B = A \bullet B$.

---

## Watershed Segmentation

Treats the image gradient as a topographic surface. "Flooding" from local minima creates catchment basins; boundaries between basins (watershed lines) are the segmentation.

### Basic Concepts

```
Gradient magnitude (1D cross-section):
│
│    ╱╲     ╱╲     ╱╲
│   ╱  ╲   ╱  ╲   ╱  ╲     Peaks = edges (watershed lines)
│  ╱    ╲ ╱    ╲ ╱    ╲
│ ╱  B1  ╲  B2  ╲  B3  ╲   Valleys = catchment basins (regions)
│╱        ╲      ╲      ╲
└──────────────────────────→

B1, B2, B3 = different regions separated by watershed lines
```

### Dam Construction

When water from two different basins meets, build a dam (watershed line) between them:

```
Step 1: Water rises from minimum h=1
Step 2: Water rises to h=2; two basins start meeting
Step 3: Build dam at meeting point → watershed line
Step 4: Continue flooding until all pixels processed
```

### Over-Segmentation Problem

Watershed often produces too many regions due to noise. **Solutions:**

| Solution | Description |
|---|---|
| **Pre-smoothing** | Gaussian filter before gradient computation |
| **Marker-based watershed** | Use markers (internal + external) to constrain flooding |
| **Hierarchical merging** | Merge small basins based on similarity criteria |
