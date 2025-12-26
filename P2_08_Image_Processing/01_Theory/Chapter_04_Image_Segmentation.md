
# Chapter 04: Image Segmentation (In‑Depth)

## Objectives
- Partition images into meaningful regions using thresholding, edge‑based, region‑based, clustering, and morphological methods
- Apply watershed with markers and prevent over‑segmentation
- Evaluate segmentation quality with overlap and boundary metrics

## 1. Thresholding

### 1.1 Global Thresholding
- Single threshold T, binary output: g(x,y) = 1 if f(x,y) ≥ T else 0.
- Otsu’s method: choose T maximizing between‑class variance:
	σ_b²(T) = ω0(T) ω1(T) [μ0(T) − μ1(T)]²; pick T maximizing σ_b²

### 1.2 Adaptive/Local Thresholding
- Compute threshold per window (mean/median/gaussian weighted) to handle illumination gradients.
- Sauvola/Niblack formulas use local mean m and std s.

## 2. Edge‑based Segmentation

### 2.1 Gradients
- Sobel/Prewitt kernels; gradient magnitude and direction; edge thinning by non‑maximum suppression (NMS).

### 2.2 Canny Detector
- Steps: Gaussian smoothing (σ), gradient (Sobel), NMS, hysteresis thresholding (T_high, T_low)
- Properties: good detection, localization, single response.

### 2.3 Edge Linking and Boundary Detection
- Use gradient direction continuity and Hough transform for parametric shapes (lines/circles).

## 3. Region‑based Segmentation

### 3.1 Region Growing/Merging
- Seed points grow by similarity (intensity/color/texture); merging adjacent similar regions reduces fragmentation.

### 3.2 Split‑and‑Merge (Quadtree)
- Split regions failing homogeneity; merge adjacent similar leaves; ensures coherent partitioning.

## 4. Clustering‑based Segmentation

### 4.1 k‑Means
- Cluster pixels in feature space (intensity/color/position); assign by nearest centroid; iterate until convergence.

### 4.2 GMM/EM
- Model classes as Gaussian mixtures; EM estimates parameters; soft assignments via posterior probabilities.

### 4.3 Graph‑based Methods (Brief)
- Normalized cuts; min‑cut/max‑flow for binary segmentation with energy functions.

## 5. Morphological Processing

### 5.1 Binary Morphology
- Erosion (⊖), dilation (⊕), opening (∘), closing (•); remove noise, fill gaps; boundary extraction via A − (A ⊖ B).

### 5.2 Grayscale Morphology
- Same operators applied to intensity with structuring element; top‑hat transforms for background correction.

## 6. Watershed Segmentation

### 6.1 Gradient as Topography
- High gradients are ridges; catchment basins form around minima; flooding produces watershed lines.

### 6.2 Marker‑controlled Watershed
- Use internal/external markers from morphological preprocessing (opening/closing by reconstruction) to reduce over‑segmentation.

## 7. Post‑processing and Refinement
- Remove small regions (area opening); smooth boundaries; CRF (conditional random fields) for label smoothing.

## 8. Evaluation Metrics
- Pixel‑wise: Accuracy, Precision, Recall, F1
- Region overlap: IoU (Jaccard) = |A∩B|/|A∪B|, Dice = 2|A∩B|/(|A|+|B|)
- Boundary: Hausdorff distance, average symmetric surface distance (ASSD)

## Key Terms
Otsu, Adaptive threshold, Canny, NMS, Hysteresis, Region growing, k‑Means, Watershed, Morphology, IoU, Dice.

## Quick Revision
- Otsu maximizes σ_b²; adaptive thresholds fight illumination non‑uniformity.
- Canny = blur → gradient → NMS → hysteresis.
- Use markers + morphology to tame watershed.

## Exam Tips
- Compute Otsu with a small histogram example (cdf/means/σ_b² table).
- Draw Canny pipeline and discuss role of T_high/T_low.
- Show before/after images for marker‑controlled watershed.

## Practice Questions
1. Segment a document image using Sauvola thresholding; compare to global Otsu.
2. Segment color objects with k‑means in L*a*b* space and discuss cluster selection.
3. Evaluate two segmentations using IoU/Dice and discuss differences.

### Thresholding
- Global threshold: Otsu’s method (maximize between-class variance).
- Adaptive thresholding: local windows to handle illumination variations.

### Region-Based Segmentation
- Region growing: start seeds and grow via similarity criteria.
- Splitting and merging: quadtree approach; split non-homogeneous regions, merge adjacent similar ones.

### Morphological Processing
- Erosion: shrinks objects; Dilation: expands objects.
- Opening: erosion then dilation (remove small noise); Closing: dilation then erosion (fill gaps).
- Structuring element design affects outcomes.

### Watershed Segmentation
- Interpret gradient magnitude as topography; flood from markers; dams (watershed lines) separate catchment basins.
- Marker-based watershed reduces over-segmentation.

## Key Terms
- Sobel, Canny, Hough, Otsu, Region growing, Opening/Closing, Watershed.

## Quick Revision
- Canny: smoothing → gradients → NMS → hysteresis.
- Otsu selects threshold maximizing inter-class variance.

## Exam Tips
- Show Hough space for a line and how peaks map to image lines.
- Demonstrate opening/closing effects with small binary examples.

## Practice Questions
1. Compute Otsu threshold for a bimodal histogram and segment the image.
2. Use Canny and link edges into lines with Hough transform.
3. Perform marker-based watershed and discuss over-segmentation control.
