# Chapter 01: Digital Image Fundamentals (In‑Depth)

## Objectives
- Explain the complete digital image pipeline and image formation model
- Derive conditions for sampling/quantization and relate to aliasing and SNR
- Analyze pixel relationships, distances, connectivity, and morphological neighborhoods
- Compare color models and derive common conversions (RGB↔YCbCr, RGB↔HSV)
- Apply core 2D math: convolution/correlation, gradients, Laplacian, DFT/DCT basics

## 1. Introduction and Pipeline

Digital Image Processing (DIP) manipulates discrete images to improve visual quality, extract information, or compress and transmit efficiently.

Typical pipeline:
Acquisition → Preprocessing → Enhancement/Restoration → Segmentation → Representation/Description → Recognition/Interpretation

Use cases: medical imaging, remote sensing, industrial inspection, surveillance, document processing, and multimedia.

## 2. Image Formation and Sensing

### 2.1 Radiance to Irradiance to Image
- Scene radiance L passes through optics → sensor plane irradiance E(x, y).
- Exposure integrates irradiance with shutter time; sensor response is converted to voltage/charge.
- Digitization: sample spatially and quantize intensity to form f(x, y) → f[m, n] with L levels.

### 2.2 Sensors and Noise
- CCD/CMOS sensors; fixed pattern noise, shot noise (Poisson), read noise (Gaussian approx), quantization noise (uniform).
- Simple noise models: additive white Gaussian noise (AWGN): g = f + n, n ~ N(0, σ²); multiplicative (speckle) g = f · n.

## 3. Sampling and Quantization

Let the continuous image be f(x, y). Sampling with periods (Δx, Δy) yields
f[m, n] = f(m Δx, n Δy), 0 ≤ m < M, 0 ≤ n < N.

### 3.1 Sampling Theorem
- Spatial Nyquist: sampling frequency fs ≥ 2 fmax to avoid aliasing.
- Anti‑alias prefiltering: low‑pass filter before sampling to limit bandwidth.

### 3.2 Quantization
- Uniform mid‑rise quantizer: step Δ; quantization noise variance ≈ Δ²/12 (for high resolution).
- Bits per pixel (bpp) and dynamic range: L = 2^b discrete levels; higher b → lower quantization error.

### 3.3 Resolution Trade‑offs
- Spatial resolution (M×N), intensity resolution (b bits), and temporal resolution (fps) trade with bandwidth/storage.

## 4. Pixel Relationships and Connectivity

### 4.1 Neighborhoods
- 4‑neighbors N4(p): up, down, left, right; 8‑neighbors N8(p): diagonals included; m‑connectivity avoids diagonal ambiguities.

### 4.2 Distances
- Euclidean: dE(p, q) = √((x1 − x2)² + (y1 − y2)²)
- City‑block: d4 = |x1 − x2| + |y1 − y2|
- Chessboard: d8 = max(|x1 − x2|, |y1 − y2|)

### 4.3 Intensity Relations
- Gradient magnitude |∇f| ≈ √((∂f/∂x)² + (∂f/∂y)²) for edge strength.
- Similarity/dissimilarity via local statistics (mean/variance) and correlation.

## 5. Color Fundamentals

### 5.1 Models and Use‑Cases
- RGB (additive; displays), CMY/CMYK (subtractive; printing), HSV/HSI (perceptual; segmentation/UI), YCbCr/YCbCr (luma‑chroma; coding).

### 5.2 Conversions (common forms)
- RGB→Grayscale (luma, ITU‑R BT.601): Y = 0.299R + 0.587G + 0.114B
- RGB→YCbCr (digital): 
  Y = 0.299R + 0.587G + 0.114B
  Cb = 0.564(B − Y), Cr = 0.713(R − Y)
- RGB→HSV (sketch): compute max, min, Δ = max − min; H based on channel of max, S = Δ/max (if max>0), V = max.

### 5.3 White Balance and Gamma
- Gamma correction: Vout = Vin^(1/γ); displays commonly γ ≈ 2.2.
- Gray‑world and reference‑card methods for white balance.

## 6. Core 2D Mathematical Tools

### 6.1 Convolution and Correlation
- Linear shift‑invariant (LSI) systems: g = f * h; correlation g = f ⊛ h.
- Discrete 2D convolution: g[m, n] = Σi Σj f[i, j] h[m − i, n − j].

### 6.2 Spatial Filters (Kernels)
- Smoothing: mean/box, Gaussian (σ controls blur radius).
- Derivatives: Sobel/Prewitt (first order), Laplacian (second order) for sharpening: ∇²f ≈ f * [[0,1,0],[1,−4,1],[0,1,0]].

### 6.3 Frequency‑Domain Basics
- 2D DFT: F(u, v) = Σm Σn f[m, n] e^(−j2π(um/M + vn/N)).
- Magnitude/phase interpretation; periodic extension; centered spectrum via (−1)^{m+n} pre‑multiplication.

### 6.4 DCT (Energy Compaction)
- 2D DCT‑II widely used in JPEG; strong low‑frequency energy compaction enables quantization.

## 7. Quality Metrics and Bit Depth

- MSE = (1/MN) Σ (f − g)²; PSNR = 10 log10 (Lmax² / MSE) dB; higher PSNR → better fidelity.
- SSIM (sketch): compares luminance, contrast, and structure; correlates with human perception better than PSNR.

## Key Terms
Sampling, Quantization, Aliasing, Connectivity, Distances (d4, d8, Euclidean), RGB, HSV/HSI, YCbCr, Convolution, Correlation, DFT, DCT, Laplacian, PSNR, SSIM.

## Quick Revision
- Sampling → spatial grid; Quantization → intensity levels; Nyquist avoids aliasing.
- Gradient for edges; Laplacian for sharpening.
- RGB for display; operate on luma (Y) for enhancement.
- DCT compacts energy; DFT shows frequency content.

## Exam Tips
- State and apply Nyquist; mention anti‑aliasing prefilters.
- Draw 4‑ vs 8‑neighborhoods and define m‑connectivity.
- Show one RGB↔YCbCr conversion and explain why Y is used in compression.
- Write MSE/PSNR formulas and interpret values.

## Practice Questions
1. Show how aliasing arises when sampling a sinusoidal pattern below Nyquist. How would you mitigate it?
2. Convert (R,G,B)=(120, 200, 80) to YCbCr and discuss which channel to equalize for enhancement.
3. Derive discrete convolution and apply a 3×3 Laplacian to a small patch.
4. Explain why DCT is preferred over DFT for JPEG regarding energy compaction and boundary artifacts.
