# Chapter 2: Image Enhancement

## Spatial Domain Methods

Spatial domain techniques operate directly on pixel values:

$$g(x,y) = T[f(x,y)]$$

Where $T$ is an operator on the pixel neighborhood.

---

## Gray-Level Transformations

### Basic Transformations

| Transform | Formula | Effect |
|---|---|---|
| **Image negative** | $s = L - 1 - r$ | Inverts intensities |
| **Log transform** | $s = c \cdot \log(1 + r)$ | Expands dark values, compresses bright |
| **Power-law (gamma)** | $s = c \cdot r^\gamma$ | $\gamma < 1$: brighten; $\gamma > 1$: darken |
| **Contrast stretching** | Piecewise linear | Maps narrow range to full range |
| **Thresholding** | $s = 0$ if $r < T$; $s = L-1$ if $r \geq T$ | Binary image |

### Gamma Correction

```
Output
 │
L├──────────────── γ < 1 (brighten — expand darks)
 │              ╱
 │           ╱
 │        ╱
 │     ╱  ─── γ = 1 (identity)
 │   ╱  ╱
 │ ╱ ╱  ── γ > 1 (darken — expand brights)
 │╱╱
 └───────────────── Input
 0                L

Common uses: Monitor gamma correction (γ ≈ 2.2)
```

---

## Histogram Processing

### Histogram Definition

$h(r_k) = n_k$ = number of pixels with gray level $r_k$

$p(r_k) = \frac{n_k}{MN}$ = normalized histogram (probability)

### Histogram Equalization

Produces an image with approximately uniform histogram → maximizes contrast.

**Transformation function:**

$$s_k = T(r_k) = (L-1) \sum_{j=0}^{k} p(r_j) = \frac{L-1}{MN} \sum_{j=0}^{k} n_j$$

### Worked Example (3-bit, L=8)

| Gray Level $r_k$ | $n_k$ | $p(r_k)$ | CDF $\sum p$ | $s_k = 7 \times$ CDF | Rounded $s_k$ |
|---|---|---|---|---|---|
| 0 | 790 | 0.19 | 0.19 | 1.33 | 1 |
| 1 | 1023 | 0.25 | 0.44 | 3.08 | 3 |
| 2 | 850 | 0.21 | 0.65 | 4.55 | 5 |
| 3 | 656 | 0.16 | 0.81 | 5.67 | 6 |
| 4 | 329 | 0.08 | 0.89 | 6.23 | 6 |
| 5 | 245 | 0.06 | 0.95 | 6.65 | 7 |
| 6 | 122 | 0.03 | 0.98 | 6.86 | 7 |
| 7 | 81 | 0.02 | 1.00 | 7.00 | 7 |

Result: Dark-concentrated histogram → spread across 1,3,5,6,7 → better contrast.

### Histogram Specification (Matching)

Map one image's histogram to match a specified target histogram. Process:
1. Equalize source: $s = T(r)$
2. Equalize target: $v = G(z)$
3. Find inverse: $z = G^{-1}(s) = G^{-1}(T(r))$

---

## Spatial Filtering

A spatial filter (mask/kernel) is an $m \times n$ matrix applied to each pixel:

$$g(x,y) = \sum_{s=-a}^{a} \sum_{t=-b}^{b} w(s,t) \cdot f(x+s, y+t)$$

Where $w$ is the filter kernel of size $(2a+1) \times (2b+1)$.

### Smoothing Filters (Low-Pass)

| Filter | Kernel (3×3) | Effect |
|---|---|---|
| **Box/Averaging** | $\frac{1}{9}\begin{bmatrix}1&1&1\\1&1&1\\1&1&1\end{bmatrix}$ | Uniform blurring — reduces noise but blurs edges |
| **Weighted Average** | $\frac{1}{16}\begin{bmatrix}1&2&1\\2&4&2\\1&2&1\end{bmatrix}$ | Less blurring than box — emphasizes center |
| **Gaussian** | $G(x,y) = e^{-(x^2+y^2)/2\sigma^2}$ | Best smoothing — controlled by σ |
| **Median** | Sort neighbors, take middle value | Removes salt-and-pepper noise; preserves edges |

### Sharpening Filters (High-Pass)

Based on spatial derivatives. Highlight intensity transitions.

**First derivative (gradient):**
$$\nabla f = \left[\frac{\partial f}{\partial x}, \frac{\partial f}{\partial y}\right], \quad |\nabla f| \approx |G_x| + |G_y|$$

**Second derivative (Laplacian):**
$$\nabla^2 f = \frac{\partial^2 f}{\partial x^2} + \frac{\partial^2 f}{\partial y^2}$$

| Operator | Kernel(s) | Type |
|---|---|---|
| **Laplacian** | $\begin{bmatrix}0&1&0\\1&-4&1\\0&1&0\end{bmatrix}$ or $\begin{bmatrix}1&1&1\\1&-8&1\\1&1&1\end{bmatrix}$ | 2nd derivative, isotropic |
| **Sobel** | $G_x=\begin{bmatrix}-1&0&1\\-2&0&2\\-1&0&1\end{bmatrix}$, $G_y=\begin{bmatrix}-1&-2&-1\\0&0&0\\1&2&1\end{bmatrix}$ | 1st derivative, directional |
| **Prewitt** | $G_x=\begin{bmatrix}-1&0&1\\-1&0&1\\-1&0&1\end{bmatrix}$, $G_y=\begin{bmatrix}-1&-1&-1\\0&0&0\\1&1&1\end{bmatrix}$ | 1st derivative, directional |

**Unsharp masking:** Sharpen by subtracting a blurred version:
$$g(x,y) = f(x,y) + k \cdot [f(x,y) - f_{blurred}(x,y)]$$

---

## Frequency Domain Enhancement

### Frequency Domain Filtering Process

```
f(x,y) → Multiply by (-1)^(x+y) → DFT → F(u,v) × H(u,v) → IDFT → Multiply by (-1)^(x+y) → g(x,y)
```

The multiplication by $(-1)^{x+y}$ centers the DC component for visualization.

### Smoothing Frequency Domain Filters

| Filter | Transfer Function $H(u,v)$ | Characteristics |
|---|---|---|
| **Ideal Low-Pass** | 1 if $D(u,v) \leq D_0$; 0 otherwise | Sharp cutoff → ringing artifacts |
| **Butterworth LP** | $\frac{1}{1 + [D(u,v)/D_0]^{2n}}$ | Smooth transition; order n controls steepness |
| **Gaussian LP** | $e^{-D^2(u,v)/2D_0^2}$ | Smoothest; no ringing |

Where $D(u,v) = \sqrt{(u-M/2)^2 + (v-N/2)^2}$ = distance from center, $D_0$ = cutoff frequency.

### Sharpening Frequency Domain Filters

High-pass filter: $H_{HP}(u,v) = 1 - H_{LP}(u,v)$

| Filter | Transfer Function |
|---|---|
| Ideal High-Pass | 0 if $D \leq D_0$; 1 otherwise |
| Butterworth HP | $\frac{1}{1 + [D_0/D(u,v)]^{2n}}$ |
| Gaussian HP | $1 - e^{-D^2/2D_0^2}$ |

### Filter Comparison

```
|H(u,v)|
1 ├─────╮  Ideal LP
  │     │╲
  │     │  ╲── Butterworth LP
  │     │    ╲
  │     │     ╲── Gaussian LP
0 ├─────┴──────╲──────────→ D(u,v)
       D₀
```

### Homomorphic Filtering

Separates illumination (low frequency) and reflectance (high frequency):

$$\ln f(x,y) = \ln i(x,y) + \ln r(x,y)$$

Apply filter $H(u,v)$ in frequency domain to attenuate illumination ($\gamma_L < 1$) and boost reflectance ($\gamma_H > 1$).

---

## Color Image Enhancement

| Method | Description |
|---|---|
| Per-channel processing | Apply enhancement to each R, G, B channel independently |
| HSI processing | Convert to HSI → enhance I channel → convert back (preserves color) |
| Color balancing | Adjust channel gains to correct color cast |
| Pseudocolor | Map gray levels to colors for visualization |
