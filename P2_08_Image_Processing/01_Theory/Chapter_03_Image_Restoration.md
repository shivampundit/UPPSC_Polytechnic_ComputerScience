# Chapter 03: Image Restoration

## Objectives
- Model degradations and apply restoration filters.
- Choose appropriate noise models and spatial/frequency-domain solutions.
- Implement inverse and Wiener filtering.

## Theory

### Degradation Model
- g(x, y) = h(x, y) ∗ f(x, y) + n(x, y), where h is blur PSF, n is noise.
- In frequency domain: G(u, v) = H(u, v)F(u, v) + N(u, v).

### Noise Models
- Gaussian (additive), salt‑and‑pepper (impulsive), speckle (multiplicative).
- Estimation via histograms and statistics.

### Spatial Filters
- Mean/average filter: smooths Gaussian noise; blurs edges.
- Order-statistics: median for impulsive noise; adaptive median adjusts window.
- Adaptive filters: vary parameters based on local statistics.

### Frequency-Domain Filters
- Band-reject: removes mid-frequency bands (periodic noise).
- Band-pass: preserves specific bands.
- Notch filters: target periodic interference; place zeros at interference frequencies.
- Optimum notch: design based on interference characteristics.

### Inverse Filtering
- Estimate F = G/H; highly sensitive to zeros/small H → amplifies noise.

### Wiener Filtering
- Minimizes mean-square error: F̂ = (H* / (|H|^2 + S_n/S_f)) G; requires noise and signal spectra estimates.

## Key Terms
- PSF, Gaussian noise, Median filter, Notch filter, Inverse, Wiener.

## Quick Revision
- Median for impulsive noise; mean for Gaussian.
- Inverse filtering unstable when H ≈ 0; use Wiener.

## Exam Tips
- Draw degradation model and frequency-domain relation.
- Compare inverse vs Wiener with a short rationale.

## Practice Questions
1. Design a notch filter to remove periodic stripe noise at known frequencies.
2. Implement adaptive median filtering and explain window growth criteria.
3. Show Wiener filter’s dependency on noise-to-signal power ratio.
