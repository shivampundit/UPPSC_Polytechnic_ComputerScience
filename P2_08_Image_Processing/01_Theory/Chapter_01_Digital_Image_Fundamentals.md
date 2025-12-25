# Chapter 01: Digital Image Fundamentals

## Objectives
- Describe the DIP pipeline and image formation.
- Explain sampling, quantization, and pixel relationships.
- Summarize color models and basic 2D transforms.

## Theory

### Steps in Digital Image Processing
Acquisition → Preprocessing → Enhancement/Restoration → Segmentation → Representation/Description → Recognition.

### Visual Perception (Brief)
- Human vision sensitivity varies across frequencies; contrast and brightness adaptation.
- Luminance (brightness), chrominance (color information).

### Image Sensing & Acquisition
- Sensors: CCD/CMOS; optics focus scene onto sensor array; exposure controls signal.
- Digitization: analog signal sampled and quantized to produce a digital image.

### Sampling & Quantization
- Sampling: discretize spatial coordinates (rows/columns). Undersampling → aliasing.
- Quantization: discretize intensity levels (bits per pixel). More bits → finer grayscale/color steps.
- Nyquist criterion: sampling frequency ≥ 2× highest frequency to avoid aliasing.

### Pixel Relationships
- Neighborhood: 4‑, 8‑, m‑connectivity; adjacency definitions.
- Distance: Euclidean, City-block, Chessboard metrics.
- Intensity relationships: similarity, dissimilarity, gradient.

### Color Fundamentals
- RGB: additive model for displays; 24 bpp common (8 bits per channel).
- HSI/HSV: hue, saturation, intensity/value; useful for segmentation and UI.
- Conversion: linear/nonlinear transforms between color spaces.

### 2D Mathematical Preliminaries
- Convolution and correlation; linear shift-invariant systems.
- 2D transforms:
	- DFT: frequency analysis; magnitude/phase; periodic boundary assumptions.
	- DCT: energy compaction; basis for JPEG; tends to pack energy in low-frequency coefficients.

## Key Terms
- Sampling, Quantization, Aliasing, Connectivity, RGB, HSI, DFT, DCT.

## Quick Revision
- Sampling → spatial; quantization → intensity.
- DCT compacts energy; DFT shows full spectrum.

## Exam Tips
- State Nyquist when discussing sampling.
- Draw 4‑ vs 8‑connectivity neighborhoods.

## Practice Questions
1. Explain how undersampling causes aliasing with a simple diagram.
2. Convert an RGB pixel to HSI and discuss use cases.
3. Compare DFT vs DCT with applications.
