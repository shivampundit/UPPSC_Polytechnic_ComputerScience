# Chapter 05: Image Compression and Recognition

## Objectives
- Explain lossless and lossy compression techniques for images/video.
- Describe feature extraction (shape, texture) and pattern recognition basics.

## Theory

### Compression
- Lossless: Huffman coding (prefix codes), Run-Length Encoding (RLE), Arithmetic coding (probabilistic coding), LZW.
- Lossy: Transform coding (JPEG: block DCT, quantization, zig-zag, run-length + Huffman), Wavelet-based (JPEG2000), Predictive coding.
- Video: MPEG standards utilize motion compensation, GOP structure (I/P/B frames), DCT/wavelet variants.
- Rate–distortion trade-off: balance compression ratio with visual quality (PSNR/SSIM).

### Shape Representation & Description
- Boundary representation: chain codes; normalization for rotation/scale.
- Fourier descriptors: frequency-domain description of boundary; compactness and invariance properties.
- Regional descriptors: area, centroid, moments (Hu moments for invariance).

### Texture Features
- Statistical: Gray-Level Co-occurrence Matrix (GLCM) features (contrast, homogeneity, energy, correlation).
- Filter banks: Gabor filters; wavelet features.

### Recognition
- Pattern classes and matching: nearest-neighbor, template matching, correlation.
- Classifiers: k-NN, SVM, decision trees; basic training/testing split; metrics (accuracy, precision/recall, F1).

## Key Terms
- Huffman, Arithmetic coding, JPEG, MPEG, Chain code, Fourier descriptor, GLCM, SVM.

## Quick Revision
- JPEG uses block DCT + quantization + entropy coding.
- Fourier descriptors capture shape in frequency domain.

## Exam Tips
- Distinguish lossless vs lossy with examples.
- Show simple GLCM computation for a small patch.

## Practice Questions
1. Derive Huffman codes for given symbol probabilities and compute average code length.
2. Explain JPEG pipeline and identify where most information loss occurs.
3. Compute GLCM features for a 4×4 image and comment on texture.
