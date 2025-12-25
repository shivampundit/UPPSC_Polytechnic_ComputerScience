# Chapter 02: Image Enhancement

## Objectives
- Apply spatial enhancement (intensity transforms, histogram operations, filtering).
- Use frequency-domain filters and homomorphic filtering.
- Perform color image enhancement strategies.

## Theory

### Spatial Domain Enhancement
- Gray-level transforms: negative, log, power-law (gamma), contrast stretching, clipping.
- Histogram processing: equalization (global), specification/matching; local adaptive methods.
- Spatial filtering:
	- Smoothing: mean, box, Gaussian blur; reduces noise, loses details.
	- Sharpening: Laplacian, high-boost filtering; enhances edges; risk of amplifying noise.
	- Nonlinear: median filter for impulsive (salt-and-pepper) noise.

### Frequency Domain Enhancement
- Fourier transform: move to frequency space; low/high-pass filtering.
- Filters:
	- Ideal: sharp cutoff; ringing artifacts.
	- Butterworth: smoother roll-off; reduced ringing.
	- Gaussian: no ringing; good for blur.
- High-boost/high-pass for sharpening; low-pass for smoothing.

### Homomorphic Filtering
- Separates illumination (low-frequency) and reflectance (high-frequency). Log transform → filter → inverse.

### Color Image Enhancement
- Enhance in appropriate color space (e.g., HSV/HSI or YCbCr): operate on luminance channel to preserve chroma.
- White balance and color correction using gains or calibration.

## Key Terms
- Histogram equalization, Laplacian, Butterworth, Gaussian, Homomorphic filter, Median filter.

## Quick Revision
- Median best for salt-and-pepper noise.
- Gaussian low-pass avoids ringing; ideal filter causes ringing.

## Exam Tips
- Show before/after histograms for equalization.
- Explain homomorphic filtering steps succinctly.

## Practice Questions
1. Perform histogram equalization on a given distribution and compute the mapping.
2. Compare ideal vs Butterworth low-pass filters with pros/cons.
3. Design a high-boost filter and discuss its effect on edges.
