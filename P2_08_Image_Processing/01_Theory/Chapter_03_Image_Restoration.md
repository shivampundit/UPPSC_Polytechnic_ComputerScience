# Chapter 03: Image Restoration (In‑Depth)

## Objectives
- Model common degradations (blur + noise) and estimate PSF
- Select noise models and design appropriate spatial/frequency restoration filters
- Derive inverse and Wiener filters; understand stability and parameter estimation
- Handle periodic interference via notch/band‑reject filters

## 1. Degradation and Noise Models

### 1.1 Imaging Degradation Model
g = f * h + n  ⇒  G = H F + N in frequency domain.
- h: point spread function (PSF) (e.g., motion blur, out‑of‑focus blur)
- n: noise (additive or multiplicative)

### 1.2 Blur Examples
- Motion blur (linear): h length L, angle θ; frequency response has zeros along directions; deconvolution sensitive at H≈0.
- Out‑of‑focus (defocus) blur: circular PSF (pillbox); frequency response J1‑based (Bessel) with nulls.

### 1.3 Noise Models
- Additive Gaussian: n ~ N(0, σ²)
- Impulse (salt‑pepper): spikes at 0 and L−1 with probabilities p/2 each
- Speckle (multiplicative): common in ultrasound/SAR; often modeled as g = f · n, log‑transform to additive approx

## 2. Spatial Restoration Filters

### 2.1 Mean/Adaptive Mean
- Removes Gaussian noise; blurs edges. Adaptive mean reduces smoothing where local variance is high.

### 2.2 Median/Adaptive Median
- Very effective for impulsive noise; adaptive version increases window size until conditions met.

### 2.3 Wiener (Local) Filter in Spatial Domain
- Estimate local mean μ and variance σ², noise variance ν²: 
	ĝ = μ + max(0, σ² − ν²)/σ² · (g − μ)
- Reduces noise stronger in flat regions; preserves edges relatively better.

## 3. Frequency‑Domain Methods

### 3.1 Inverse Filtering
- F̂ = G/H. Problematic when |H|→0; noise gets amplified. Use only when H has no zeros and SNR is high.

### 3.2 Wiener Filtering (MMSE)
- Minimize E{|F − F̂|²}; solution in frequency:
	F̂ = (H* / (|H|² + Snn/Sff)) G
- Requires estimates of signal spectrum Sff and noise spectrum Snn; often approximate Snn/Sff = K (constant).

### 3.3 Constrained Least Squares (CLS)
- F̂ = argmin ||H F − G||² + γ ||C F||², with C a high‑pass operator (smoothness prior)
- Frequency solution: F̂ = (H* / (|H|² + γ |C|²)) G

### 3.4 Periodic Noise Removal
- Use DFT magnitude to locate spikes; design notch reject filters at those (u,v) and symmetric counterparts.
- Band‑reject for broader periodic patterns; careful to minimize signal loss.

## 4. PSF Estimation

### 4.1 Motion Blur Parameters
- Estimate length and angle via spectrum (directional zeros) or via edge spread function (ESF) analysis.

### 4.2 Blind Deconvolution (Brief)
- When H unknown, jointly estimate F and H under priors (e.g., sparsity of image gradients). Iterative methods (e.g., Richardson‑Lucy for Poisson‑like noise).

## Key Terms
PSF, Motion blur, Defocus blur, Inverse filter, Wiener filter, CLS, Notch filter, Blind deconvolution, Local Wiener.

## Quick Revision
- Inverse filtering fails near H≈0; Wiener adds noise regularization via Snn/Sff.
- Median: impulse noise; mean: Gaussian noise; local Wiener: adaptive to local variance.
- Periodic interference → design symmetric notch filters in DFT.

## Exam Tips
- Draw G = H F + N and explain each term; show instability of 1/H at zeros.
- Write Wiener solution and interpret Snn/Sff. Explain constant‑K approximation.
- Show notch placement for a sample interference frequency pair.

## Practice Questions
1. Given a motion blur PSF (length, angle) and AWGN variance, design a Wiener filter and discuss expected artifacts.
2. Implement adaptive median filtering with increasing window size and stopping criteria; compare to fixed median.
3. For visible periodic stripes, construct notch reject filters and evaluate trade‑offs in bandwidth selection.
