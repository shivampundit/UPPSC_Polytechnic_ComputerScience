# P2_08 Image Processing – At a Glance

## Chapter-wise One-Liners
- Ch01 Fundamentals: Sampling → spatial grid; Quantization → intensity levels; Nyquist ≥ 2× fmax; DCT compacts energy.
- Ch02 Enhancement: Equalize histograms for contrast; median kills salt‑pepper; Gaussian avoids ringing vs ideal.
- Ch03 Restoration: Degradation g = Hf + n; Wiener minimizes MSE; inverse filter amplifies noise at |H|≈0.
- Ch04 Segmentation: Otsu maximizes inter‑class variance; Canny = Gaussian blur → gradient → NMS → hysteresis.
- Ch05 Compression/Recognition: JPEG = DCT + quantize + entropy; PSNR gauges fidelity; features→classifiers/CNNs.

## Critical Formulas
- Nyquist: fs ≥ 2 fmax; Quantization noise ≈ Δ²/12 (uniform high‑res).
- Convolution (2D): g[m,n] = Σi Σj f[i,j] h[m−i,n−j].
- PSNR: 10 log10 (Lmax²/MSE) dB; MSE = (1/MN) Σ (f−g)².
- Otsu threshold t*: argmax σ_b²(t) with σ_b² = ω0ω1(μ0−μ1)².
- Wiener (freq): F̂ = (H* / (|H|² + Snn/Sff)) G.
- Butterworth LPF: H(u,v)=1/(1+(D(u,v)/D0)^{2n}); Gaussian LPF: exp(−D²/2σ²).

## Quick Comparisons
- Ideal vs Butterworth vs Gaussian LPF: sharp but ringing | smooth roll‑off | no ringing.
- Median vs Mean: preserves edges vs blurs; best for impulse noise.
- Canny vs Sobel: multi‑stage optimal detector vs simple gradient magnitude.
- JPEG vs PNG: lossy transform coding vs lossless predictive/DEFLATE.

## Optimization/Practice Checklist
- Pre‑filter before downsampling (anti‑alias).
- Operate on luminance (Y) to preserve color fidelity.
- Use local HE/CLAHE for non‑uniform illumination.
- Tune Canny thresholds with hysteresis; ensure smoothing σ matches noise.
- Prefer Wiener over naive inverse when noise present.

## Common Exam Prompts
- Derive/compute Otsu threshold for a bimodal histogram.
- Design a homomorphic filter pipeline and justify parameters.
- Compare ideal/Butterworth/Gaussian in frequency and spatial effects.
- Compute PSNR for a small example and comment on quality.

## Last‑Minute Checklist
- [ ] Nyquist, MSE/PSNR, basic color conversions
- [ ] Histogram equalization vs specification (global vs local)
- [ ] Canny steps and parameter effects
- [ ] Degradation model, inverse vs Wiener
- [ ] JPEG blocks: DCT → Quantization → Zig‑zag → Entropy
