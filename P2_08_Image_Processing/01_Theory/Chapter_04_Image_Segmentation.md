# Chapter 04: Image Segmentation

## Objectives
- Partition images into meaningful regions using edges, thresholds, and morphology.
- Apply Hough transform for edge linking and watershed for region segmentation.

## Theory

### Edge Detection
- Gradient operators: Sobel/Prewitt; Laplacian of Gaussian; Canny (multi-stage with non-maximum suppression and hysteresis).
- Edge linking: follow gradient continuity; fit lines/circles with Hough transform (parameter space voting).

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
