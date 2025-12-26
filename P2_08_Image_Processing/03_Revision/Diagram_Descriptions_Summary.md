# Diagram Descriptions Summary

## Digital Image Processing Pipeline
Input image → Preprocessing (denoise, resize, normalize) → Enhancement (contrast/sharpen) → Restoration (deblur, de-noise with model) → Segmentation (Otsu/Canny/k-means/watershed) → Feature Extraction (GLCM/HOG/LBP/SIFT) → Classification/Recognition (k-NN/SVM/CNN) → Output/Visualization.

## DFT Spectrum Illustration
Show magnitude spectrum (log-scaled) with DC at center (after shift). Low frequencies near center (smooth content), high frequencies at corners (edges/textures). Periodic noise appears as symmetric bright spikes off-center, targetable by notch filters.

## Histogram Equalization Mapping
Plot input histogram and cumulative distribution function (CDF). The HE mapping is s = T(r) = CDF(r). A flatter output histogram increases global contrast; dark images move right, bright move left.

## Homomorphic Filtering Chain
Input f(x,y) → ln(.) → subtract low-pass filtered illumination (or apply HPF in frequency) → exp(.) → output with compressed illumination and enhanced reflectance. Diagram emphasizes separation of illumination (low freq) and reflectance (broadband).

## Canny Edge Detector Stages
1) Gaussian smoothing suppresses noise. 2) Gradient computation (Sobel/Scharr) yields magnitude and direction. 3) Non-maximum suppression thins edges. 4) Double-threshold classifies strong/weak edges. 5) Hysteresis links weak edges connected to strong ones.

## Watershed with Markers
Visualize gradient as a topographic surface with basins (low) and ridges (high). Markers (foreground/background) are imposed; flooding from markers meets at watershed lines. Minimizes over-segmentation compared to unmarked watershed.

## JPEG Block Diagram
RGB → YCbCr → optional chroma subsampling → 8×8 blocking → 2D-DCT → quantization (Q-matrix scaled by quality) → zig-zag scan → run-length encode zeros → entropy coding (Huffman/Arithmetic). Decoder reverses steps; lossy stage is quantization.
