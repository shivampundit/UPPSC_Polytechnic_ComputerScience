# Chapter 1: Digital Image Fundamentals

## Steps in Digital Image Processing

```
Image Acquisition → Enhancement → Restoration → Color Processing →
Compression → Morphological Processing → Segmentation → Representation →
Recognition/Interpretation
```

| Step | Purpose | Example Technique |
|---|---|---|
| **Acquisition** | Capture image using sensor | Camera, scanner, satellite |
| **Enhancement** | Improve visual quality | Contrast stretching, histogram equalization |
| **Restoration** | Remove degradation (noise, blur) | Wiener filter, inverse filtering |
| **Color processing** | Process color information | Color space conversion |
| **Compression** | Reduce storage/bandwidth | JPEG, MPEG |
| **Morphological** | Extract shape components | Erosion, dilation |
| **Segmentation** | Partition into regions | Edge detection, thresholding |
| **Representation** | Describe regions/boundaries | Chain codes, Fourier descriptors |
| **Recognition** | Identify/classify objects | Pattern matching, neural networks |

---

## Components of an Image Processing System

```
┌──────────┐   ┌──────────┐   ┌──────────────┐   ┌───────────┐
│ Imaging  │──→│ Digitizer│──→│  Processor   │──→│  Display  │
│ Sensor   │   │ (ADC)    │   │  (CPU/GPU)   │   │  Device   │
└──────────┘   └──────────┘   └──────────────┘   └───────────┘
                                     │
                              ┌──────┴──────┐
                              │   Storage   │
                              │  (Memory,   │
                              │   Disk)     │
                              └─────────────┘
```

---

## Elements of Visual Perception

### Human Visual System

| Component | Function |
|---|---|
| Cornea/Lens | Focus light onto retina |
| **Cones** | Color vision — ~6–7 million; concentrated in fovea |
| **Rods** | Low-light vision — ~75–150 million; sensitive, no color |
| Fovea | High-resolution central area — densest cone concentration |

### Key Perceptual Phenomena

| Phenomenon | Description |
|---|---|
| **Weber's law** | $\frac{\Delta I}{I} \approx$ constant — JND is proportional to background intensity |
| **Mach bands** | Perceived bright/dark bands at intensity step edges (not physically present) |
| **Simultaneous contrast** | Same gray appears lighter on dark background and darker on light background |
| **Brightness adaptation** | Eye adapts to overall brightness level; can span ~$10^{10}$ range but only ~$10^2$ simultaneously |

---

## Image Sensing and Acquisition

An image is created by combining an **illumination source** and scene **reflectance**:

$$f(x, y) = i(x, y) \times r(x, y)$$

Where:
- $i(x, y)$ = illumination (0 < i < ∞)
- $r(x, y)$ = reflectance (0 < r < 1)
- $f(x, y)$ = resulting image intensity

### Sensor Types

| Sensor | Description | Application |
|---|---|---|
| Single sensor | One photodiode/phototransistor | Flatbed scanner (with motion) |
| Line sensor | 1D array of sensors | Satellite, CT scanner |
| Area sensor | 2D array (CCD/CMOS) | Digital camera, webcam |

---

## Image Sampling and Quantization

**Sampling:** Digitizing spatial coordinates → determines spatial resolution (M × N pixels).
**Quantization:** Digitizing amplitude (intensity) → determines gray-level resolution (L levels, typically L = 2^k).

```
Continuous image f(x,y):          Digitized image f[m,n]:
  ┌───────────────────┐           ┌─┬─┬─┬─┬─┐
  │  smooth gradient   │   ──→    │3│4│5│6│7│  (sampled & quantized)
  │                    │   Sample  ├─┼─┼─┼─┼─┤
  │                    │   + Quant │2│3│4│5│6│
  └───────────────────┘           └─┴─┴─┴─┴─┘
```

### Storage Requirements

$$Storage = M \times N \times k \ \text{bits}$$

| Resolution | Gray Levels | Bits/pixel | Storage |
|---|---|---|---|
| 256 × 256 | 256 (8-bit) | 8 | 64 KB |
| 512 × 512 | 256 | 8 | 256 KB |
| 1024 × 1024 | 256 | 8 | 1 MB |
| 1920 × 1080 | 256 (per channel × 3) | 24 | ~6 MB |

### Nyquist Sampling Theorem

To perfectly reconstruct a signal, sampling rate must be at least **twice the highest frequency**:

$$f_s \geq 2 f_{max}$$

Under-sampling causes **aliasing** — high frequencies masquerade as low frequencies.

---

## Relationships Between Pixels

### Pixel Neighborhoods

```
4-Neighborhood (N₄):        8-Neighborhood (N₈):
      (x-1,y)                (x-1,y-1)(x-1,y)(x-1,y+1)
 (x,y-1) P (x,y+1)          (x,y-1)    P    (x,y+1)
      (x+1,y)                (x+1,y-1)(x+1,y)(x+1,y+1)
```

### Adjacency

| Type | Condition |
|---|---|
| **4-adjacency** | Pixels p and q have values in set V and q is in N₄(p) |
| **8-adjacency** | Pixels p and q have values in V and q is in N₈(p) |
| **m-adjacency** (mixed) | q is in N₄(p), or q is in N_D(p) and N₄(p)∩N₄(q) ∩ V = ∅ — eliminates ambiguity of 8-adjacency |

### Distance Measures

| Distance | Formula | Unit Circle Shape |
|---|---|---|
| **Euclidean** | $D_e = \sqrt{(x_1-x_2)^2 + (y_1-y_2)^2}$ | Circle |
| **City-block (D₄)** | $D_4 = \|x_1-x_2\| + \|y_1-y_2\|$ | Diamond |
| **Chessboard (D₈)** | $D_8 = \max(\|x_1-x_2\|, \|y_1-y_2\|)$ | Square |

---

## Color Image Fundamentals

### Color Models

| Model | Components | Use |
|---|---|---|
| **RGB** | Red, Green, Blue | Displays, cameras |
| **CMYK** | Cyan, Magenta, Yellow, Key (black) | Printing |
| **HSI/HSV** | Hue, Saturation, Intensity/Value | Human-intuitive, image processing |
| **YCbCr** | Luminance (Y), Chrominance (Cb, Cr) | Video, JPEG |

### RGB Model

```
         Green (0,1,0)
            │ ╲
            │   ╲
            │     ╲  Yellow (1,1,0)
            │       ╲
   Cyan ────┤         ╲
  (0,1,1)   │  White    Red (1,0,0)
            │ (1,1,1) ╱
            │       ╱
            │     ╱  Magenta (1,0,1)
            │   ╱
            │ ╱
         Blue (0,0,1)
  Black = (0,0,0)     Diagonal = gray shades
```

### HSI Model

- **Hue (H):** Color type — angle on the color wheel (0°–360°)
- **Saturation (S):** Color purity — distance from gray axis (0–1)
- **Intensity (I):** Brightness — vertical axis (0–1)

**Advantage for image processing:** Can process intensity independently of color information. The H and S components carry color info; I carries illumination.

### RGB → HSI Conversion

$$I = \frac{R + G + B}{3}$$

$$S = 1 - \frac{3 \times \min(R, G, B)}{R + G + B}$$

$$H = \cos^{-1}\left(\frac{(R-G) + (R-B)}{2\sqrt{(R-G)^2 + (R-B)(G-B)}}\right)$$

If $B > G$, then $H = 360° - H$.

---

## 2D Mathematical Preliminaries

### 2D Discrete Fourier Transform (DFT)

$$F(u,v) = \sum_{x=0}^{M-1} \sum_{y=0}^{N-1} f(x,y) \cdot e^{-j2\pi(ux/M + vy/N)}$$

**Inverse DFT:**

$$f(x,y) = \frac{1}{MN} \sum_{u=0}^{M-1} \sum_{v=0}^{N-1} F(u,v) \cdot e^{j2\pi(ux/M + vy/N)}$$

**Frequency spectrum:** $|F(u,v)| = \sqrt{R^2(u,v) + I^2(u,v)}$
**Phase angle:** $\phi(u,v) = \tan^{-1}\frac{I(u,v)}{R(u,v)}$

### 2D Discrete Cosine Transform (DCT)

$$F(u,v) = \alpha(u)\alpha(v) \sum_{x=0}^{M-1} \sum_{y=0}^{N-1} f(x,y) \cos\left[\frac{(2x+1)u\pi}{2M}\right] \cos\left[\frac{(2y+1)v\pi}{2N}\right]$$

Where $\alpha(0) = \sqrt{1/N}$, $\alpha(k) = \sqrt{2/N}$ for $k > 0$.

DCT concentrates energy in low-frequency coefficients — makes it ideal for compression (used in JPEG).

### Properties of DFT

| Property | Description |
|---|---|
| **Linearity** | $\mathcal{F}\{af + bg\} = a\mathcal{F}\{f\} + b\mathcal{F}\{g\}$ |
| **Translation** | Shifting in spatial domain → phase change in frequency |
| **Rotation** | Rotating image rotates spectrum by same angle |
| **Convolution theorem** | Convolution in spatial domain = multiplication in frequency domain |
| **Periodicity** | DFT is periodic with period M × N |
| **Conjugate symmetry** | For real images: $F(u,v) = F^*(-u,-v)$ |
