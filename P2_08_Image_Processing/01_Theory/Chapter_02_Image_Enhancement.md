# Chapter 02: Image Enhancement (In‑Depth)

## Objectives
- Master spatial and frequency domain enhancement techniques and trade‑offs
- Derive mapping functions for histogram equalization/specification; implement CLAHE concepts
- Design smoothing/sharpening filters (linear and nonlinear) with parameter effects
- Apply homomorphic filtering for illumination correction
- Enhance color images in appropriate spaces (HSV/HSI, YCbCr), preserve chroma

## 1. Spatial Domain Enhancement

### 1.1 Intensity Transformations
- Negative: s = L − 1 − r
- Log: s = c log(1 + r) (expands dark regions)
- Power‑law (Gamma): s = c r^γ (γ<1 brightens; γ>1 darkens)
- Contrast stretching: piecewise linear mapping to expand dynamic range
- Clipping (saturation): cap pixel intensities to [a, b]

### 1.2 Histogram Processing
- Histogram equalization (HE): cumulative distribution transform
  T(rk) = s_k = round((L − 1) Σ_{j=0..k} p(rj))
- Histogram matching/specification: find target cdf G, then s = G^{−1}(T(r))
- Local HE/CLAHE: perform HE on tiles with clip limit to avoid noise amplification; bilinear interpolation across tiles

### 1.3 Linear Spatial Filtering
- Smoothing: mean/box, Gaussian (kernel from σ)
- Sharpening: Laplacian (∇²f), unsharp masking (f − blurred(f)), high‑boost: g = f + k(f − blurred(f)), k>1 boosts edges
- First‑order derivatives: Sobel/Prewitt magnitude for edge emphasis (combine with original for detail enhancement)

### 1.4 Nonlinear Spatial Filtering
- Median filter: excellent for impulse noise; preserves edges
- Bilateral filter: edge‑preserving smoothing (spatial + range Gaussian weights)
- Morphological filters (binary/gray): opening (remove small bright), closing (fill small dark), useful for cleanup

## 2. Frequency Domain Enhancement

### 2.1 Fourier‑domain Filtering
- Low‑pass (LPF): smooth; High‑pass (HPF): sharpen/edge emphasis
- Ideal LPF: sharp cutoff → ringing (Gibbs)
- Butterworth LPF: order n controls roll‑off
- Gaussian LPF: no ringing; parameter σ controls cutoff

### 2.2 High‑Boost/High‑Pass in Frequency
- HPF ≈ 1 − LPF; emphasize high frequencies
- High‑boost in frequency: H_boost = A − H_LPF with A≥1, typically A∈[1,2]

### 2.3 Practicalities
- Use padding (power of 2) for efficient FFT
- Centering via pre‑multiply by (−1)^{x+y}
- Design cutoffs based on normalized D(u,v) relative to image diagonal

## 3. Homomorphic Filtering (Illumination Correction)

Illumination‑reflectance model: f(x,y) = i(x,y) r(x,y)
- Take log: ln f = ln i + ln r
- Filter in frequency: suppress low‑freq (illumination), boost high‑freq (reflectance)
- Steps: ln → DFT → apply H(u,v) (HPF/boost) → IDFT → exp

## 4. Color Image Enhancement

### 4.1 Choose Proper Space
- HSV/HSI: operate on V/I to change brightness; S/H for saturation/hue tweaks
- YCbCr: operate on Y (luma) to preserve chroma; common in coding chains

### 4.2 Techniques
- Global HE on Y or V; CLAHE for non‑uniform lighting
- Gray‑world white balance; per‑channel gains; color chart calibration

## Key Terms
HE, HSpec, CLAHE, Laplacian, Unsharp, High‑boost, Bilateral, Homomorphic, Butterworth, Gaussian, Ringing, White balance.

## Quick Revision
- Median for salt‑pepper; bilateral for edge‑preserving smoothing
- Ideal filters ring; Gaussian avoids ringing; Butterworth in‑between
- High‑boost = original + k·(original − blur)
- Homomorphic: log → filter → exp

## Exam Tips
- Show HE cdf mapping table for a small histogram
- Sketch frequency responses for ideal/Butterworth/Gaussian and discuss ringing
- Outline homomorphic steps and justify chosen cutoff and gains

## Practice Questions
1. Compute HE mapping for a 3‑level example and apply to a 3×3 image.
2. Design a Butterworth LPF (n=2) with D0 at 0.25 of diagonal and discuss expected artifacts.
3. Implement high‑boost filtering with k=1.5 and describe changes on edges vs flat regions.
