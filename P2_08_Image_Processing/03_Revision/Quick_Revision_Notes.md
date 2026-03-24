# Quick Revision Notes: Image Processing

## 1. Image Fundamentals

### What is an Image?
**Digital Image:** 2D array of pixels (picture elements) with intensity/color values

### Image Representation
```
Grayscale: f(x, y) = intensity at (x, y)
Color RGB: f(x, y) = [R(x,y), G(x,y), B(x,y)]
```

### Image Types
| Type | Description | Values | Use Case |
|------|-------------|--------|----------|
| **Binary** | Black & white only | 0 or 1 | Document scanning |
| **Grayscale** | Shades of gray | 0-255 (8-bit) | Medical imaging |
| **Color (RGB)** | Red, Green, Blue channels | 3×(0-255) | Photography |
| **Indexed** | Palette-based colors | Index → color table | GIF images |

### Resolution & Size
- **Spatial Resolution:** Number of pixels (width × height)
  - Example: 1920×1080 (Full HD), 3840×2160 (4K)
- **Intensity Resolution:** Bits per pixel (bit depth)
  - 1-bit: Binary, 8-bit: 256 levels, 24-bit: 16.7M colors
- **File Size:** Width × Height × Bits per pixel / 8 bytes

**Example:** 1024×768 RGB image = 1024 × 768 × 3 = 2.25 MB (uncompressed)

### Color Models
| Model | Components | Use Case |
|-------|------------|----------|
| **RGB** | Red, Green, Blue | Displays (additive) |
| **CMY/CMYK** | Cyan, Magenta, Yellow, (Black) | Printing (subtractive) |
| **HSV/HSI** | Hue, Saturation, Value | User-friendly color selection |
| **YCbCr** | Luminance, Chrominance | Video compression (JPEG, MPEG) |

### Image File Formats
| Format | Type | Compression | Transparency | Use |
|--------|------|-------------|--------------|-----|
| **JPEG** | Lossy | High | No | Photos |
| **PNG** | Lossless | Good | Yes | Web graphics |
| **GIF** | Lossless | Moderate | Yes (1-bit) | Animations |
| **BMP** | Uncompressed | None | No | Raw images |
| **TIFF** | Both | Optional | Yes | Professional photography |

---

## 2. Image Enhancement

### Goal
**Improve visual appearance** or prepare for further processing

### Spatial Domain vs Frequency Domain
| Domain | Operations | Examples |
|--------|------------|----------|
| **Spatial** | Direct pixel manipulation | Filtering, histogram operations |
| **Frequency** | Fourier transform operations | High/low-pass filtering |

### Point Operations (Intensity Transformations)

#### 1. Negative
```
s = L - 1 - r  (for L gray levels)
Example: If L=256, pixel 200 → 55
```
**Use:** Medical imaging (better contrast in dark regions)

#### 2. Log Transformation
```
s = c × log(1 + r)
```
**Effect:** Expand dark pixels, compress bright pixels
**Use:** Display Fourier spectra

#### 3. Power-Law (Gamma) Transformation
```
s = c × r^γ
```
- **γ < 1:** Brighten dark regions (gamma correction for displays)
- **γ > 1:** Darken bright regions
- **γ = 1:** No change (identity)

#### 4. Contrast Stretching
```
Stretch [rmin, rmax] to [0, L-1]
s = (r - rmin) × (L-1) / (rmax - rmin)
```
**Use:** Low-contrast images

#### 5. Thresholding
```
       { 255  if r > T
s(r) = {
       { 0    otherwise
```
**Use:** Segmentation, binarization

### Histogram Operations

#### Histogram
**Definition:** Distribution of pixel intensities

```
h(rk) = nk  (number of pixels with intensity rk)
```

#### Histogram Equalization
**Goal:** Uniform intensity distribution → Better contrast

**Steps:**
1. Compute histogram $h(r_k)$
2. Compute CDF: $c(r_k) = \sum_{j=0}^{k} p(r_j)$ where $p(r_j) = h(r_j) / n$
3. Transform: $s_k = (L-1) \times c(r_k)$

**Result:** Flat histogram, improved contrast

---

## 3. Image Filtering (Convolution)

### Spatial Filtering
**Process:** Slide filter (kernel/mask) over image, compute weighted sum

```
g(x, y) = Σ Σ w(s, t) × f(x+s, y+t)
```

### Filter Types
| Type | Purpose | Effect |
|------|---------|--------|
| **Smoothing (Low-pass)** | Noise reduction, blurring | Remove high frequencies |
| **Sharpening (High-pass)** | Edge enhancement | Enhance high frequencies |
| **Edge Detection** | Find boundaries | Detect rapid intensity changes |

### Smoothing Filters

#### 1. Mean (Average) Filter
```
1/9 × [1 1 1]
      [1 1 1]
      [1 1 1]
```
**Effect:** Blur, reduce noise
**Con:** Blurs edges

#### 2. Gaussian Filter
```
1/16 × [1 2 1]
       [2 4 2]
       [1 2 1]
```
**Effect:** Smooth blur (weighted average)
**Advantage:** Preserves edges better than mean

#### 3. Median Filter
**Process:** Replace pixel with median of neighborhood
**Advantage:** Removes salt-and-pepper noise without blurring edges
**Non-linear:** Cannot be expressed as convolution

### Sharpening Filters

#### 1. Laplacian
```
[0  -1   0]      or    [-1 -1 -1]
[-1  4  -1]            [-1  8 -1]
[0  -1   0]            [-1 -1 -1]
```
**Effect:** Emphasize discontinuities (edges)
**Application:** $g = f - \nabla^2 f$ (sharpen by subtracting Laplacian)

#### 2. Unsharp Masking
1. Blur image: $f_{blur}$
2. Create mask: $mask = f - f_{blur}$
3. Add mask: $g = f + k \times mask$

**Result:** Enhanced edges, sharper image

### Edge Detection Filters

#### 1. Sobel Operator
**Horizontal:**
```
Gx = [-1  0  +1]
     [-2  0  +2]
     [-1  0  +1]
```
**Vertical:**
```
Gy = [-1 -2 -1]
     [ 0  0  0]
     [+1 +2 +1]
```
**Magnitude:** $G = \sqrt{G_x^2 + G_y^2}$
**Direction:** $\theta = \arctan(G_y / G_x)$

#### 2. Prewitt Operator
Similar to Sobel, but weights [1, 1, 1] instead of [1, 2, 1]

#### 3. Canny Edge Detector
**Best edge detector (multi-stage):**
1. **Gaussian smoothing:** Reduce noise
2. **Gradient calculation:** Sobel to find edge strength & direction
3. **Non-maximum suppression:** Thin edges (keep only local maxima)
4. **Double thresholding:** Strong/weak edges
5. **Edge tracking by hysteresis:** Connect weak edges to strong edges

**Advantages:** Good detection, good localization, single response

---

## 4. Frequency Domain Processing

### Fourier Transform
**DFT (Discrete Fourier Transform):**
```
F(u, v) = Σ Σ f(x, y) × e^(-j2π(ux/M + vy/N))
```
- Converts spatial domain → frequency domain
- **Low frequencies:** Smooth regions (center of spectrum)
- **High frequencies:** Edges, details (periphery of spectrum)

**FFT (Fast Fourier Transform):** Efficient DFT algorithm, $O(N \log N)$ vs $O(N^2)$

### Frequency Domain Filtering
1. **Compute FFT** of image
2. **Multiply by filter** (in frequency domain)
3. **Inverse FFT** to get filtered image

**Convolution Theorem:** Convolution in spatial domain = Multiplication in frequency domain

### Filter Types

#### Low-Pass Filters (Smoothing)
- **Remove high frequencies** → blur, noise reduction
- **Examples:**
  - **Ideal Low-Pass:** Sharp cutoff at frequency $D_0$ (ringing artifacts)
  - **Butterworth:** Smooth transition, $H(u,v) = \frac{1}{1 + [D(u,v)/D_0]^{2n}}$
  - **Gaussian:** $H(u,v) = e^{-D^2(u,v)/2\sigma^2}$ (no ringing)

#### High-Pass Filters (Sharpening)
- **Remove low frequencies** → edge enhancement
- **Relationship:** $H_{high}(u,v) = 1 - H_{low}(u,v)$

#### Band-Pass/Band-Reject Filters
- **Band-Pass:** Keep frequencies in range (e.g., remove low & high noise)
- **Band-Reject:** Remove frequencies in range (e.g., periodic noise)

---

## 5. Image Restoration

### Restoration vs Enhancement
- **Enhancement:** Subjective, improve appearance
- **Restoration:** Objective, recover from degradation (if degradation model known)

### Degradation Model
```
g(x, y) = h(x, y) * f(x, y) + n(x, y)
where:
  g = degraded image
  h = degradation function (PSF - Point Spread Function)
  f = original image
  n = noise
  * = convolution
```

### Noise Types
| Type | Characteristics | PDF | Cause |
|------|----------------|-----|-------|
| **Gaussian** | Bell curve, most common | $p(z) = \frac{1}{\sqrt{2\pi}\sigma} e^{-(z-\mu)^2/2\sigma^2}$ | Electronic sensor noise |
| **Salt-and-Pepper** | Random white/black pixels | Impulses at 0 and 255 | Transmission errors |
| **Uniform** | Equal probability in range | $p(z) = 1/(b-a)$ for $z \in [a,b]$ | Quantization noise |
| **Rayleigh** | Skewed distribution | $p(z) = \frac{2}{b}(z-a)e^{-(z-a)^2/b}$ | Range imaging |

### Noise Reduction Filters

#### Spatial Filters
1. **Mean Filter:** Average neighborhood (Gaussian noise)
2. **Median Filter:** Median of neighborhood (salt-and-pepper noise, best)
3. **Conservative Smoothing:** Replace only if pixel is outlier
4. **Adaptive Filters:** Vary based on local statistics (Wiener filter)

#### Frequency Domain
- **Notch Filters:** Remove periodic noise
- **Band-Reject Filters:** Target specific frequency bands

### Inverse Filtering
**Goal:** Recover $f$ from $g$ given $h$

```
In frequency domain: F(u, v) = G(u, v) / H(u, v)
```
**Problem:** Division by zero or small values → amplifies noise
**Solution:** Wiener filtering (optimal trade-off)

---

## 6. Image Compression

### Why Compress?
- **Storage:** Save disk space
- **Transmission:** Faster transfer over network

### Compression Ratio
```
Compression Ratio = Original Size / Compressed Size
```

### Types of Compression
| Type | Description | Examples |
|------|-------------|----------|
| **Lossless** | Perfect reconstruction | PNG, GIF, ZIP, TIFF-LZW |
| **Lossy** | Approximate reconstruction, higher compression | JPEG, MPEG |

### Lossless Compression Techniques

#### 1. Run-Length Encoding (RLE)
**Idea:** Encode runs of same value
```
Input:  AAAAAABBBCCC
Output: 6A3B3C
```
**Use:** Binary images, fax machines

#### 2. Huffman Coding
**Idea:** Variable-length codes (frequent symbols → short codes)
1. Count symbol frequencies
2. Build binary tree (merge two smallest)
3. Assign codes (left=0, right=1)

**Example:**
```
Symbol | Frequency | Code
   A   |    5      | 0
   B   |    2      | 10
   C   |    1      | 110
   D   |    1      | 111
```
**Optimal:** Minimum average code length

#### 3. LZW (Lempel-Ziv-Welch)
**Idea:** Dictionary-based, encode repeated patterns
**Use:** GIF, TIFF

### Lossy Compression: JPEG

#### JPEG Compression Steps
1. **Color Space Conversion:** RGB → YCbCr
   - Y (luminance), Cb/Cr (chrominance)
   - Human eye less sensitive to chrominance → subsample
2. **Block Division:** Divide into 8×8 blocks
3. **DCT (Discrete Cosine Transform):** Each block → frequency coefficients
4. **Quantization:** Divide by quantization table, round (lossy step)
   - Higher values → more loss, higher compression
5. **Zig-Zag Scan:** Reorder coefficients (DC → low freq → high freq)
6. **Entropy Coding:** Huffman/arithmetic coding

**Quality Factor:** 0-100 (higher = better quality, lower compression)

### Compression Standards
| Standard | Type | Use |
|----------|------|-----|
| **JPEG** | Lossy (images) | Photography |
| **JPEG 2000** | Lossy/Lossless (wavelets) | Medical imaging |
| **PNG** | Lossless | Web graphics |
| **MPEG** | Lossy (video) | Video streaming |

---

## 7. Morphological Operations

### Binary Morphology
**Operations on binary images (0 or 1)**

### Structuring Element (SE)
Small shape used to probe image (e.g., 3×3 square, cross)

### Basic Operations

#### 1. Erosion
**Effect:** Shrink objects, remove small details
```
A ⊖ B = {z | (B)z ⊆ A}
```
**All SE pixels must match foreground**

#### 2. Dilation
**Effect:** Grow objects, fill gaps
```
A ⊕ B = {z | (B̂)z ∩ A ≠ ∅}
```
**At least one SE pixel matches foreground**

#### 3. Opening
**Erosion followed by dilation:** $A \circ B = (A \ominus B) \oplus B$
**Effect:** Remove small objects, smooth boundaries

#### 4. Closing
**Dilation followed by erosion:** $A \bullet B = (A \oplus B) \ominus B$
**Effect:** Fill small holes, connect nearby objects

### Applications
- **Boundary Extraction:** $A - (A \ominus B)$
- **Hole Filling:** Iterative dilation inside object
- **Connected Components:** Find separate objects
- **Skeletonization:** Reduce to thin lines (medial axis)

---

## 8. Image Segmentation

### Goal
**Partition image into meaningful regions** (objects, background)

### Segmentation Techniques

#### 1. Thresholding
**Single Threshold:**
```
       { Object    if f(x,y) > T
g(x,y) ={
       { Background otherwise
```

**Otsu's Method:** Automatic threshold selection (maximize inter-class variance)

**Multi-Level:** Multiple thresholds for multiple regions

#### 2. Edge-Based Segmentation
1. **Detect edges** (Sobel, Canny)
2. **Link edges** to form boundaries
3. **Fill regions** enclosed by boundaries

#### 3. Region-Based Segmentation

##### Region Growing
1. **Select seed pixel**
2. **Add neighbors** if similar (intensity, color)
3. **Repeat** until no more pixels added

##### Region Splitting & Merging
1. **Split** inhomogeneous regions into quadrants
2. **Merge** adjacent similar regions
3. **Repeat** until convergence

#### 4. Clustering-Based Segmentation

##### K-Means Clustering
1. **Initialize** k cluster centers (random or k-means++)
2. **Assign** each pixel to nearest center
3. **Update** centers (mean of assigned pixels)
4. **Repeat** until convergence

**Use:** Color-based segmentation

#### 5. Watershed Algorithm
**Idea:** Treat image as topographic surface, flood from minima
- **Catchment basins:** Regions
- **Watershed lines:** Boundaries

**Steps:**
1. Compute gradient magnitude
2. Find regional minima (markers)
3. Flood from minima until regions meet

**Problem:** Over-segmentation (too many regions)
**Solution:** Marker-controlled watershed

---

## 9. Feature Extraction & Object Recognition

### Features
**Discriminative characteristics** used to identify/classify objects

### Feature Types
| Type | Examples | Use |
|------|----------|-----|
| **Global** | Histogram, color moments | Entire image |
| **Local** | Edges, corners, keypoints | Specific locations |
| **Texture** | GLCM, LBP | Surface patterns |
| **Shape** | Area, perimeter, compactness | Object description |

### Shape Features
- **Area:** Number of pixels
- **Perimeter:** Boundary length
- **Compactness:** $\frac{Perimeter^2}{Area}$ (circle = $4\pi$)
- **Circularity:** $\frac{4\pi \times Area}{Perimeter^2}$ (circle = 1)
- **Moments:** Centroid, orientation, eccentricity

### Texture Features

#### GLCM (Gray-Level Co-occurrence Matrix)
**Captures spatial relationships** between pixel pairs
- **Contrast:** Intensity variation
- **Homogeneity:** Closeness of distribution to diagonal
- **Energy:** Uniformity
- **Correlation:** Linear dependency

#### LBP (Local Binary Pattern)
**Encode local texture** by comparing center pixel with neighbors
- Rotation invariant variants
- Efficient histogram-based representation

### Interest Point Detection

#### Harris Corner Detector
**Detects corners** (points with intensity change in all directions)
- Compute gradient covariance matrix
- Eigenvalues indicate cornerness

#### SIFT (Scale-Invariant Feature Transform)
**Robust keypoint detection & description**
- Scale-space extrema detection
- Keypoint localization
- Orientation assignment
- Descriptor generation (128-D vector)
- **Invariant:** Scale, rotation, illumination

#### SURF (Speeded-Up Robust Features)
**Faster alternative to SIFT**
- Integral images for speed
- 64-D descriptor

### Object Recognition
1. **Training:** Extract features from labeled images
2. **Classification:** Learn model (SVM, neural network)
3. **Testing:** Extract features from new image, classify

---

## Quick Reference Tables

### Filter Summary
| Filter | Type | Kernel | Use |
|--------|------|--------|-----|
| **Mean** | Smoothing | All 1s | Blur, noise reduction |
| **Gaussian** | Smoothing | Weighted | Better blur |
| **Median** | Smoothing | N/A | Salt-and-pepper noise |
| **Laplacian** | Sharpening | Center positive, neighbors negative | Edge detection |
| **Sobel** | Edge detection | Gradient | Edge magnitude & direction |

### Noise Removal
| Noise Type | Best Filter |
|------------|-------------|
| **Gaussian** | Gaussian, Mean |
| **Salt-and-Pepper** | Median |
| **Uniform** | Mean |
| **Periodic** | Notch filter (frequency domain) |

### Compression Comparison
| Method | Type | Ratio | Quality | Use |
|--------|------|-------|---------|-----|
| **RLE** | Lossless | Low | Perfect | Binary images |
| **Huffman** | Lossless | Moderate | Perfect | General |
| **JPEG** | Lossy | High | Good | Photos |
| **PNG** | Lossless | Moderate | Perfect | Web |

---

## Important Formulas

### Image Size
```
Size (bytes) = Width × Height × Bits_per_pixel / 8
```

### Convolution (2D)
```
g(x, y) = Σ Σ w(s, t) × f(x+s, y+t)
```

### Histogram Equalization
```
sk = (L-1) × Σ pr(rj)  for j=0 to k
where pr(rj) = nj / n
```

### Sobel Magnitude
```
G = √(Gx² + Gy²)
θ = arctan(Gy / Gx)
```

---

## Exam Tips
- ✅ **Image Types:** Know bit depths and use cases (binary, grayscale, RGB)
- ✅ **Histogram Equalization:** Understand algorithm, draw before/after histograms
- ✅ **Filters:** Recognize kernel patterns, know effects (blur vs sharpen)
- ✅ **Edge Detection:** Compare Sobel, Prewitt, Canny (complexity vs quality)
- ✅ **Frequency Domain:** Low-pass = smooth, High-pass = sharpen
- ✅ **Noise:** Match noise type to best removal method
- ✅ **Compression:** Lossless vs lossy, JPEG steps (especially DCT and quantization)
- ✅ **Morphology:** Erosion (shrink), Dilation (grow), Opening (smooth), Closing (fill)
- ✅ **Segmentation:** Thresholding, region growing, watershed (know when to use each)

---

**Key Takeaway:** Image Processing = **Enhancement + Restoration + Compression + Segmentation + Recognition**
- Enhancement: Improve quality (filters, histogram equalization)
- Restoration: Remove degradation (noise reduction, inverse filtering)
- Compression: Reduce size (JPEG, PNG, Huffman)
- Segmentation: Partition into regions (thresholding, clustering, watershed)
- Recognition: Extract features, classify objects (SIFT, GLCM, SVM)
