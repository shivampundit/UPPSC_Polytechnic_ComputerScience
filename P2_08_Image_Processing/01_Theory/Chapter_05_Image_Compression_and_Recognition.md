# Chapter 05: Image Compression and Recognition

## Objectives
- Explain redundancy sources and rate–distortion trade-offs in compression.
- Compare lossless vs lossy methods and major standards (PNG, JPEG, JPEG2000, WebP/AVIF) with pipelines.
- Derive and use quality metrics (MSE, PSNR, SSIM) and discuss artifacts.
- Design classical recognition pipelines: features (shape/texture/gradient/keypoints) + classifiers.
- Outline modern CNN-based recognition and transfer learning at a high level.

## Theory

### 1) Compression Fundamentals
- Redundancies: spatial (neighbor correlation), spectral/color (inter-channel), temporal (video inter-frame), psychovisual (HVS insensitivity to high-frequency/ chroma details).
- Source model: Let X be image pixels with entropy H(X). Best-case lossless rate ≈ H(X) bits/symbol. Practical coders approach but don’t reach it.
- Distortion: Mean Squared Error (MSE) and Peak Signal-to-Noise Ratio (PSNR):
	- MSE = (1/N) Σ (x_i − x̂_i)^2
	- PSNR (dB) = 10 log10 (MAX^2 / MSE), MAX = 255 for 8-bit.
- Rate–distortion: minimize D + λR or maximize quality under a bitrate R constraint; λ controls the tradeoff.

### 2) Lossless Compression
- Entropy coding:
	- Huffman coding: prefix codes based on symbol probabilities; optimal for integer-length codes.
	- Arithmetic/range coding: encodes entire sequences to approach −log2 p; closer to entropy than Huffman.
- Run-Length Encoding (RLE): efficient for long constant runs (e.g., bilevel, cartoons, mask planes).
- Dictionary/LZ family: LZ77/78, LZW exploit repeated substrings; basis of DEFLATE used in PNG.
- PNG pipeline: pre-filter scanlines (Sub, Up, Average, Paeth) → DEFLATE (LZ77 + Huffman). Always lossless.
- JPEG-LS: LOCO-I predictive coding + context modeling + Golomb-Rice codes; near-lossless option.

### 3) Lossy Compression
- Transform coding framework: block/patch → transform → quantization → entropy coding.
	- Transforms decorrelate data so most energy concentrates in few coefficients.
	- KLT is optimal but data-dependent; DCT/DWT are fixed, fast, and near-optimal.
- JPEG (baseline) pipeline:
	1. Color transform: RGB → YCbCr; optionally chroma subsample (4:2:0).
	2. Partition image into 8×8 blocks.
	3. 2D-DCT on each block.
	4. Quantize coefficients using luminance/chrominance quant tables (quality factor scales tables).
	5. Zig-zag scan → run-length encode zeros.
	6. Entropy code (Huffman/Arithmetic).
	- Artifacts: blocking, ringing around edges, mosquito noise near high-frequency detail.
- JPEG2000:
	- Wavelet transform (CDF 9/7 for lossy; 5/3 for lossless), multi-resolution, tiling, ROI coding.
	- EBCOT (bitplane coding) enables spatial, SNR, and resolution scalability; fewer blocking artifacts; better at high compression ratios.
- WebP/AVIF overview:
	- WebP (lossy): intra-only coding using VP8 intra prediction + transform + entropy coding; also supports lossless mode.
	- AVIF: intra-only AV1 coding with advanced transforms/prediction; excellent efficiency at low bitrates.
- Predictive coding (DPCM): predict current pixel from neighbors, code the residual; used in standards and lossless modes.

### 4) Video Compression (brief)
- Motion-compensated prediction: inter-frame prediction from reference frames using motion vectors.
- Frames: I (intra), P (predicted), B (bi-predicted). GOP controls pattern and reference structure.
- Residuals: transform (DCT/DWT), quantize, entropy code, plus in-loop filtering (deblocking/SAO in H.265/AV1).
- Standards lineage: MPEG-2 → H.264/AVC → H.265/HEVC → AV1/VVC; each improves RD efficiency with better prediction and entropy models.

### 5) Quality Metrics and Perceptual Aspects
- MSE/PSNR: simple, fast; does not align perfectly with perception.
- SSIM between patches x and y with means μ_x, μ_y; variances σ_x^2, σ_y^2; covariance σ_xy:
	SSIM(x,y) = [(2 μ_x μ_y + C1)(2 σ_xy + C2)] / [(μ_x^2 + μ_y^2 + C1)(σ_x^2 + σ_y^2 + C2)]
- MS-SSIM and VMAF (video) better capture perceptual quality.
- Chroma subsampling leverages lower chroma acuity; quant matrices weight high frequencies more aggressively.

### 6) Shape Representation & Description
- Contours and chain codes: encode boundary direction steps; normalize for rotation/scale by differential codes and re-sampling.
- Fourier descriptors: take DFT of complex boundary sequence s(n)=x(n)+j y(n); low-frequency terms capture gross shape, higher add details; scale/rotation invariant via magnitude normalization and phase handling.
- Region descriptors: area, perimeter, centroid; moments:
	- Raw: m_pq = Σ_x Σ_y x^p y^q I(x,y)
	- Central: μ_pq around centroid; normalized η_pq for scale invariance.
	- Hu’s 7 invariants: combinations of η_pq invariant to translation, rotation, and scale.

### 7) Texture Features
- GLCM P(i,j; d,θ): co-occurrence of gray levels i→j given offset (d,θ). Common features:
	- Contrast = Σ (i−j)^2 P(i,j)
	- Energy = Σ P(i,j)^2
	- Homogeneity = Σ P(i,j)/(1+|i−j|)
	- Correlation uses normalized covariance of i and j.
- LBP: threshold neighborhood by center pixel, interpret binary pattern as code; rotation-invariant variants aggregate uniform patterns.
- Gabor filters: orientation- and scale-selective; mean/variance of responses form descriptors.
- HOG: gradients binned spatially/orientationally; block normalization improves illumination invariance; effective for detection (e.g., pedestrians).

### 8) Recognition Pipelines
- Classical pipeline: preprocessing → detection/segmentation → feature extraction → feature normalization/PCA → classifier → post-processing.
- Classifiers:
	- k-NN: simple, distance-based; choose k via validation; scale features.
	- SVM: linear or RBF; C and γ via grid search; robust for high-dimensional descriptors.
	- Trees/Random Forests: nonlinear decision boundaries; handle mixed features; feature importance.
	- Naïve Bayes: fast baseline with conditional independence assumption.
- Evaluation: confusion matrix; accuracy, precision, recall, F1; ROC-AUC; k-fold cross-validation; avoid data leakage.
- CNN overview: convolution + ReLU + pooling → dense → softmax; training with backprop; transfer learning (freeze backbone, fine-tune head) for small datasets.

## Key Terms
- Entropy, RLE, Huffman, Arithmetic coding, LZ77/LZW, PNG/DEFLATE, JPEG, Quantization table, Zig-zag, Blocking artifact, JPEG2000, DWT, EBCOT, WebP/AVIF, PSNR, SSIM, Chain code, Fourier descriptors, Moments (raw/central/normalized, Hu), GLCM, LBP, Gabor, HOG, k-NN, SVM, Random Forest, CNN.

## Quick Revision
- Lossless vs Lossy: PNG/DEFLATE and JPEG-LS vs JPEG/JPEG2000/WebP/AVIF.
- JPEG steps: RGB→YCbCr → 8×8 DCT → quantize → zig‑zag → RLE → entropy coding.
- JPEG2000: DWT, bitplane coding, scalability; fewer blocking artifacts.
- PSNR: 10 log10(MAX^2/MSE); SSIM mixes luminance/contrast/structure.
- Shape: chain code, Fourier descriptors; Region moments → Hu invariants.
- Texture: GLCM (contrast/energy/homogeneity/correlation), LBP, Gabor; HOG for gradients.
- Classifiers: start with k-NN baseline; SVM (RBF) strong for descriptors; validate with F1/ROC.

## Exam Tips
- Show where loss occurs in JPEG (quantization) and explain artifacts.
- Contrast JPEG vs JPEG2000: transform, scalability, artifacts, use-cases.
- When to prefer PNG (graphics, text, masks) over JPEG (photographs).
- Compute 1–2 GLCM features on a 4×4 toy image to illustrate procedure.
- For Hu moments, state invariance properties and compute for a simple shape.
- For SVM, mention scaling and hyperparameters (C, γ) selection by cross-validation.

## Practice Questions
1) Given symbol probabilities, build a Huffman tree and compute expected code length; compare with entropy.
2) Walk through the JPEG pipeline for a 16×16 patch: show one 8×8 DCT block, apply a quant table, do zig-zag and RLE on toy coefficients.
3) For an 8-bit image pair with MSE = 20, compute PSNR. If PSNR improves by 3 dB, what happens to MSE?
4) Compute a GLCM (d=1, θ=0°) for a 4×4 image and derive contrast and energy; interpret texture.
5) A binary object is rotated and scaled; list the steps to get rotation- and scale-invariant Fourier descriptors and Hu moments.
6) You have HOG and LBP features for 2 classes; outline a validation plan to select k for k-NN vs RBF-SVM (metrics, CV strategy, scaling, model choice).
