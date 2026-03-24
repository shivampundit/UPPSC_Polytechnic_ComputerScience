# Chapter 5: Image Compression and Recognition

## Need for Data Compression

Uncompressed images require enormous storage and bandwidth:

| Image | Resolution | Bits/pixel | Uncompressed Size |
|---|---|---|---|
| Grayscale photo | 1024 × 1024 | 8 | 1 MB |
| Color photo | 1920 × 1080 | 24 | ~6 MB |
| 4K video frame | 3840 × 2160 | 24 | ~24 MB |
| 4K video (30fps, 1min) | 3840 × 2160 × 30 × 60 | 24 | ~43 GB |

### Types of Redundancy

| Type | Description | Example |
|---|---|---|
| **Coding redundancy** | More bits used than necessary | Fixed-length codes for non-uniform distribution |
| **Interpixel (spatial) redundancy** | Neighboring pixels are correlated | Smooth regions with similar intensities |
| **Psychovisual redundancy** | Information visually irrelevant | Fine color differences humans can't perceive |

### Compression Ratio

$$C = \frac{\text{Original size}}{\text{Compressed size}}, \quad \text{Bit rate} = \frac{\text{bits per pixel}}{C}$$

---

## Lossless Compression Methods

### Huffman Coding

Assigns shorter codes to more frequent symbols.

**Algorithm:**
1. Sort symbols by frequency
2. Combine two lowest-frequency symbols into a node
3. Repeat until single tree
4. Assign 0/1 to left/right branches

**Example:**

| Symbol | Frequency | Huffman Code |
|---|---|---|
| A | 0.40 | 1 |
| B | 0.25 | 01 |
| C | 0.20 | 001 |
| D | 0.10 | 0001 |
| E | 0.05 | 0000 |

```
Tree:
        (1.00)
       /      \
    (0.60)     A(0.40)
    /    \
  (0.35)  B(0.25)
  /    \
(0.15)  C(0.20)
/    \
D(0.10) E(0.05)
```

Average code length: $0.40(1) + 0.25(2) + 0.20(3) + 0.10(4) + 0.05(4) = 2.10$ bits
Entropy: $H = -\sum p_i \log_2 p_i = 2.03$ bits → near optimal.

### Run-Length Encoding (RLE)

Encodes consecutive identical values as (value, count) pairs.

```
Input:  AAABBBBBCCDDDDDD
Output: (A,3)(B,5)(C,2)(D,6)

For binary images (fax):
Row: 0000011111000001111111100
RLE: 5, 5, 4, 8, 2 (alternating run lengths of 0s and 1s)
```

**Best for:** Images with large uniform regions (binary images, simple graphics).
**Poor for:** Photographic images (few long runs).

### Shift Codes

Use escape codes to switch between different coding modes. When a sequence changes character, a shift code signals the change. Used in combination with other methods.

### Arithmetic Coding

Encodes entire message as a single number in [0, 1):
1. Define probability intervals for each symbol
2. Narrow the interval with each symbol
3. Final interval uniquely represents the entire message

**Advantage over Huffman:** Can achieve fractional bits per symbol; better for skewed distributions.

| Property | Huffman | Arithmetic |
|---|---|---|
| Minimum per symbol | 1 bit | Fractional bits |
| Compression | Good | Slightly better |
| Speed | Fast | Slower |
| Patent issues | None | Historically, some |

---

## Lossy Compression

### JPEG Standard

Based on 8×8 block DCT:

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│Original   │──→│ 8×8 DCT  │──→│Quantize  │──→│ Zigzag   │──→│ Entropy  │
│ 8×8 block │    │Transform  │    │(divide by│    │ scan     │    │ Encode   │
│           │    │           │    │ Q table) │    │          │    │(RLE+Huff)│
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
```

**Steps:**
1. **Color space conversion:** RGB → YCbCr; subsample chrominance (4:2:0)
2. **Block splitting:** Divide into 8×8 blocks
3. **DCT:** Transform each block to frequency domain
4. **Quantization:** Divide DCT coefficients by quantization matrix (lossy step — quality factor controls this)
5. **Zigzag scan:** Reorder coefficients from low to high frequency

```
Zigzag order (8×8 block):
 0→ 1  5  6 14 15 27 28
 ↙  ↗  ↙  ↗  ↙  ↗  ↙  ↗
 2  4  7 13 16 26 29 42
 ↗  ↙  ↗  ↙  ↗  ↙  ↗  ↙
 3  8 12 17 25 30 41 43
    ...
Groups zeros from high-frequency area together → good for RLE
```

6. **Entropy coding:** DC coefficient: DPCM + Huffman; AC coefficients: RLE + Huffman

**JPEG Compression Ratios:**

| Quality | Typical CR | Visual Quality |
|---|---|---|
| High (90-100) | 2:1 – 5:1 | Indistinguishable from original |
| Medium (50-75) | 10:1 – 20:1 | Good; minor artifacts |
| Low (10-30) | 30:1 – 100:1 | Visible blocking artifacts |

### MPEG Standard

Video compression exploits **temporal redundancy** between frames.

| Frame Type | Description | Compression |
|---|---|---|
| **I-frame** (Intra) | Compressed independently (like JPEG) | Lowest (highest quality) |
| **P-frame** (Predicted) | Encoded as difference from previous I or P frame | Medium |
| **B-frame** (Bidirectional) | Encoded from previous AND next I/P frames | Highest |

**GOP (Group of Pictures):** Typical sequence: I B B P B B P B B I ...

**Motion compensation:** Divide frame into macroblocks; find best match in reference frame (motion vector); encode the residual.

```
GOP structure:
I  B  B  P  B  B  P  B  B  I  B  B  P  ...
│        ↑        ↑        │
│←─ forward pred ─┤        │
│     bidirectional pred →│
```

---

## Image Representation and Description

### Boundary Representation

#### Chain Codes

Encode boundary as sequence of direction codes from pixel to pixel:

```
4-directional:     8-directional:
    3                 3  2  1
    │                  \ | /
 2──●──0            4──●──0
    │                  / | \
    1                 5  6  7
```

**Example boundary:**
```
  ● → ● → ●
  ↑       ↓
  ●       ●
  ↑       ↓
  ● ← ● ← ●

Chain code (4-dir): 0, 0, 1, 1, 2, 2, 3, 3
First difference:   0, 1, 0, 1, 0, 1, 0        (rotation invariant)
```

**Properties:** Starting-point dependent (normalize by circular shift). Direction-sensitive (use first difference for rotation invariance). Scale-dependent (use resampling).

### Fourier Descriptors

Represent boundary as complex signal $s(k) = x(k) + jy(k)$, then DFT:

$$a(u) = \frac{1}{K} \sum_{k=0}^{K-1} s(k) \cdot e^{-j2\pi uk/K}$$

Low-frequency coefficients capture overall shape; high-frequency capture fine detail. Truncating to first $P$ coefficients gives a smoothed shape approximation → useful for shape matching.

| Coefficients Used | Shape Approximation |
|---|---|
| 2 | Ellipse (basic orientation) |
| 4–8 | Rough outline |
| 16–32 | Good approximation |
| All K | Exact boundary |

---

## Regional Descriptors

### Topological Features

| Feature | Description |
|---|---|
| **Euler number** | $E = C - H$ (connected components minus holes) |
| **Number of holes** | Count of enclosed background regions |
| **Connectivity** | 4-connected vs. 8-connected |

### Texture Descriptors

| Approach | Description |
|---|---|
| **Statistical** | Mean, variance, skewness, energy, entropy of gray levels |
| **Co-occurrence matrix (GLCM)** | Statistics of pixel pair spatial relationships |
| **Autocorrelation** | Spatial correlation of texture patterns |
| **Gabor filters** | Multi-scale, multi-orientation filtering |
| **LBP (Local Binary Pattern)** | Encode neighbor intensity relationships as binary number |

### GLCM-Based Texture Features (Haralick)

| Feature | Formula (from GLCM $P(i,j)$) | Meaning |
|---|---|---|
| **Energy** | $\sum\sum P(i,j)^2$ | Uniformity |
| **Entropy** | $-\sum\sum P(i,j)\log P(i,j)$ | Randomness |
| **Contrast** | $\sum\sum (i-j)^2 P(i,j)$ | Local intensity variation |
| **Homogeneity** | $\sum\sum \frac{P(i,j)}{1+|i-j|}$ | Closeness to diagonal |
| **Correlation** | $\sum\sum \frac{(i-\mu_i)(j-\mu_j)P(i,j)}{\sigma_i \sigma_j}$ | Linear dependency |

---

## Pattern Recognition

### Patterns and Pattern Classes

A **pattern** is a quantitative description of an object (feature vector). A **pattern class** is a group of patterns sharing common properties.

### Recognition Based on Matching

| Method | Description | Use |
|---|---|---|
| **Minimum distance classifier** | Assign to class with nearest mean (centroid) | Simple, fast |
| **Correlation matching** | Template cross-correlation — find best match | Template-based detection |
| **Structural matching** | Match based on relational descriptions | Complex shapes |

### Minimum Distance Classifier

For classes $\omega_1, \omega_2, ..., \omega_W$ with mean vectors $m_1, m_2, ..., m_W$:

Assign pattern $x$ to class $\omega_i$ if:

$$D(x, m_i) = \|x - m_i\| = \min_j \|x - m_j\|$$

**Equivalently:** $x$ is closest to $m_i$.

**Decision boundary** between classes $i$ and $j$: the perpendicular bisector of the line segment joining $m_i$ and $m_j$.

### Statistical Classification

| Classifier | Approach |
|---|---|
| **Bayes classifier** | Minimize expected classification error using posterior probabilities |
| **k-NN** | Assign class of k nearest training samples |
| **Neural networks** | Learn decision boundaries from training data |
| **SVM** | Find maximum-margin hyperplane between classes |

### Bayes Decision Rule

Assign $x$ to class $\omega_i$ if:

$$P(\omega_i | x) > P(\omega_j | x) \quad \forall j \neq i$$

Using Bayes' theorem: $P(\omega_i | x) = \frac{p(x|\omega_i) P(\omega_i)}{p(x)}$
