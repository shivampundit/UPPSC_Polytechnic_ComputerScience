# Quick Revision Notes

## Chapter 01: Digital Image Fundamentals
- Sampling/Quantization: sample ≥ 2 f_max (Nyquist). Quantization: fewer bits → banding; dithering reduces.
- Connectivity: 4-/8-neighbors; paths, components; distance metrics (D4, D8, Euclidean).
- Color Models: RGB ↔ YCbCr (JPEG), HSV/HSL; chroma subsampling leverages HVS.
- Convolution: linear shift-invariant filtering; separable kernels reduce cost.
- Frequency Domain: DFT magnitude = structure; phase preserves geometry. DCT compacts energy in low-freq.
- Metrics: MSE = (1/N) Σ (x−x̂)^2; PSNR = 10 log10(MAX^2/MSE); SSIM mixes luminance/contrast/structure.

## Chapter 02: Image Enhancement
- Point Ops: contrast stretching; gamma correction (γ<1 brightens). Histogram Equalization (HE) uses CDF.
- CLAHE: local tiles + clip limit → merge with bilinear interpolation; avoids over-amplifying noise.
- Linear Filters: mean/box (blur), Gaussian (lp, no ringing), Laplacian/LoG (edges), unsharp masking (sharpen).
- Nonlinear: median removes impulse noise, preserves edges; bilateral/joint-bilateral preserve edges using range weight.
- Frequency Filters: ideal/BW/Gaussian LPF/HPF; Butterworth order n controls transition.
- Homomorphic: log → HPF illumination → exp; reduces multiplicative shading, boosts reflectance.

## Chapter 03: Image Restoration
- Model: g = h * f + n; PSF h from motion/defocus; wiener handles noise.
- Inverse Filter: F̂ = G/H; unstable with zeros/noise.
- Wiener: F̂ = (|H|^2/(|H|^2+S_n/S_f)) · G/H; trades bias/variance using SNR.
- Constrained LS: minimize ||h*f−g||^2 + γ||∇f||^2 → F̂ = (H* G)/( |H|^2 + γ|P|^2 ).
- Periodic Noise: notch reject around spikes in spectrum; band-reject if rings.
- Adaptive Wiener (local): use local var/mean within window; good for spatially varying noise.

## Chapter 04: Image Segmentation
- Thresholding: Otsu maximizes inter-class variance; adaptive uses local stats.
- Edge-based: Canny = Gaussian smooth → gradient mag/dir → NMS → double thresholds → hysteresis.
- Region-based: region growing (seeded), split-and-merge (quadtree).
- Clustering: k-means (hard), GMM/EM (soft, covariance); features can include color+position.
- Morphology: erosion/dilation; opening (remove small bright), closing (fill small dark). Gradients for edges.
- Watershed: gradient as topography; markers suppress over-segmentation; good for touching objects.

## Chapter 05: Compression & Recognition
- Lossless: PNG (filters + DEFLATE), JPEG-LS (predictive + Golomb). Near entropy limits.
- Lossy: JPEG (8×8 DCT→quant→zig‑zag→RLE→Huffman), JPEG2000 (DWT + bitplane/EBCOT), WebP/AVIF modern intra.
- Artifacts: blocking/ringing (JPEG), fewer blocking in JPEG2000. Choose PNG for text/graphics/masks.
- Metrics: PSNR↑ when MSE↓; SSIM better perceptually; report both.
- Features: shape (chain code, Fourier desc., Hu moments); texture (GLCM, LBP, Gabor); gradient (HOG); keypoints (SIFT/SURF/ORB).
- Classifiers: k-NN baseline → SVM (RBF) strong; validate with CV; CNNs with transfer learning for large-scale recognition.

## Common Pitfalls
- Applying HE to color channels independently → color shifts; operate on luminance (Y/V).
- Over-sharpening amplifies noise; tune amount/threshold.
- Inverse filtering without noise model → heavy ringing.
- Watershed without markers → severe over-segmentation.
- Using PSNR alone for perceptual quality; add SSIM.

## Mini Checklists
- Enhancement: define goal → choose domain (spatial/freq) → pick filter → set parameters → validate with metrics/visuals.
- Restoration: estimate PSF/SNR → choose Wiener/CLS → tune λ/γ → check artifacts.
- Segmentation: prefilter → method (Otsu/Canny/k-means/watershed) → post-morphology → evaluate (IoU/F1).
- Compression: target bitrate/quality → choose codec → tune quant/quality → inspect artifacts.
