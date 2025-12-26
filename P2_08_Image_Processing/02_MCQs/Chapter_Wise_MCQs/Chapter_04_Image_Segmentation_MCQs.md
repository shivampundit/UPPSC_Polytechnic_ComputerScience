# Chapter 04: Image Segmentation - MCQs

## Segmentation Basics

1. **Image segmentation:**
   - a) Random process
   - b) Partitioning image into meaningful regions
   - c) No partitioning
   - d) Only enhancement
   - **Answer: b) Partitioning image into meaningful regions**

2. **Segmentation goal:**
   - a) Random goal
   - b) Separate objects or regions of interest
   - c) No goal
   - d) Only blur
   - **Answer: b) Separate objects or regions of interest**

3. **Segmentation applications:**
   - a) Random applications
   - b) Object detection, medical imaging, OCR
   - c) No applications
   - d) Only display
   - **Answer: b) Object detection, medical imaging, OCR**

4. **Segmentation completeness:**
   - a) Random coverage
   - b) All pixels assigned to regions
   - c) No coverage
   - d) Partial only
   - **Answer: b) All pixels assigned to regions**

5. **Region connectivity:**
   - a) Random connectivity
   - b) Pixels in region connected
   - c) No connectivity
   - d) Separate pixels
   - **Answer: b) Pixels in region connected**

6. **Region disjointness:**
   - a) Overlapping
   - b) Regions don't overlap (except boundaries)
   - c) Random overlap
   - d) Complete overlap
   - **Answer: b) Regions don't overlap (except boundaries)**

## Thresholding

7. **Thresholding:**
   - a) Random operation
   - b) Separating pixels based on intensity
   - c) No separation
   - d) Only enhancement
   - **Answer: b) Separating pixels based on intensity**

8. **Global thresholding:**
   - a) Random threshold
   - b) Single threshold for entire image
   - c) No threshold
   - d) Only local
   - **Answer: b) Single threshold for entire image**

9. **Binary thresholding:**
   - a) Random output
   - b) Output is binary (0 or 1)
   - c) No output
   - d) Multiple values
   - **Answer: b) Output is binary (0 or 1)**

10. **Optimal threshold selection:**
    - a) Random selection
    - b) Based on histogram analysis
    - c) No selection
    - d) Fixed value
    - **Answer: b) Based on histogram analysis**

11. **Bimodal histogram:**
    - a) Single peak
    - b) Two distinct peaks
    - c) Random distribution
    - d) Flat
    - **Answer: b) Two distinct peaks**

12. **Threshold for bimodal:**
    - a) Random value
    - b) Valley between two peaks
    - c) No threshold
    - d) Peak value
    - **Answer: b) Valley between two peaks**

13. **Otsu's method:**
    - a) Random method
    - b) Maximizes between-class variance
    - c) No method
    - d) Only manual
    - **Answer: b) Maximizes between-class variance**

14. **Otsu's method is:**
    - a) Manual
    - b) Automatic threshold selection
    - c) Random method
    - d) No automation
    - **Answer: b) Automatic threshold selection**

15. **Local/adaptive thresholding:**
    - a) Single threshold
    - b) Different thresholds for regions
    - c) Random thresholding
    - d) No thresholding
    - **Answer: b) Different thresholds for regions**

16. **Local thresholding advantages:**
    - a) Random advantages
    - b) Handles uneven illumination
    - c) No advantages
    - d) Only global
    - **Answer: b) Handles uneven illumination**

17. **Adaptive threshold based on:**
    - a) Random values
    - b) Local neighborhood statistics
    - c) No basis
    - d) Only global
    - **Answer: b) Local neighborhood statistics**

18. **Multi-level thresholding:**
    - a) Single threshold
    - b) Multiple thresholds (multiple classes)
    - c) Random thresholding
    - d) No thresholding
    - **Answer: b) Multiple thresholds (multiple classes)**

## Region-Based Segmentation

19. **Region growing:**
    - a) Random growing
    - b) Starts from seed, adds similar neighbors
    - c) No growing
    - d) Only splitting
    - **Answer: b) Starts from seed, adds similar neighbors**

20. **Region growing seed:**
    - a) Random pixel
    - b) Starting pixel(s) for region
    - c) No seed
    - d) All pixels
    - **Answer: b) Starting pixel(s) for region**

21. **Region growing homogeneity:**
    - a) Random criterion
    - b) Similarity criterion (intensity, color)
    - c) No criterion
    - d) Only random
    - **Answer: b) Similarity criterion (intensity, color)**

22. **Region splitting:**
    - a) Random splitting
    - b) Divides inhomogeneous regions
    - c) No splitting
    - d) Only merging
    - **Answer: b) Divides inhomogeneous regions**

23. **Region merging:**
    - a) Random merging
    - b) Combines similar adjacent regions
    - c) No merging
    - d) Only splitting
    - **Answer: b) Combines similar adjacent regions**

24. **Split-and-merge:**
    - a) Random method
    - b) Iteratively splits then merges regions
    - c) No method
    - d) Only one operation
    - **Answer: b) Iteratively splits then merges regions**

25. **Quadtree decomposition:**
    - a) Random decomposition
    - b) Recursive 4-way splitting
    - c) No decomposition
    - d) Only 2-way
    - **Answer: b) Recursive 4-way splitting**

26. **Watershed segmentation:**
    - a) Random segmentation
    - b) Treats image as topographic surface
    - c) No segmentation
    - d) Only thresholding
    - **Answer: b) Treats image as topographic surface**

27. **Watershed basins:**
    - a) Random basins
    - b) Regions separated by watershed lines
    - c) No basins
    - d) Only peaks
    - **Answer: b) Regions separated by watershed lines**

28. **Watershed markers:**
    - a) Random markers
    - b) Seed points to control segmentation
    - c) No markers
    - d) Only automatic
    - **Answer: b) Seed points to control segmentation**

29. **Watershed over-segmentation:**
    - a) No segmentation
    - b) Too many small regions
    - c) Random segmentation
    - d) Perfect segmentation
    - **Answer: b) Too many small regions**

30. **Marker-controlled watershed:**
    - a) Random control
    - b) Reduces over-segmentation
    - c) No control
    - d) Increases segments
    - **Answer: b) Reduces over-segmentation**

## Edge-Based Segmentation

31. **Edge detection for segmentation:**
    - a) Random detection
    - b) Finds boundaries, then groups regions
    - c) No detection
    - d) Only regions
    - **Answer: b) Finds boundaries, then groups regions**

32. **Edge linking:**
    - a) Random linking
    - b) Connects edge pixels into contours
    - c) No linking
    - d) Only detection
    - **Answer: b) Connects edge pixels into contours**

33. **Hough transform:**
    - a) Random transform
    - b) Detects parametric shapes (lines, circles)
    - c) No transform
    - d) Only edges
    - **Answer: b) Detects parametric shapes (lines, circles)**

34. **Hough space:**
    - a) Random space
    - b) Parameter space for voting
    - c) No space
    - d) Only image space
    - **Answer: b) Parameter space for voting**

35. **Line detection Hough:**
    - a) Random detection
    - b) ρ = x cos θ + y sin θ
    - c) No detection
    - d) Only circles
    - **Answer: b) ρ = x cos θ + y sin θ**

36. **Circle detection Hough:**
    - a) Random detection
    - b) (x-a)² + (y-b)² = r²
    - c) No detection
    - d) Only lines
    - **Answer: b) (x-a)² + (y-b)² = r²**

37. **Hough advantages:**
    - a) Random advantages
    - b) Robust to noise, gaps
    - c) No advantages
    - d) Only perfect images
    - **Answer: b) Robust to noise, gaps**

38. **Active contours (snakes):**
    - a) Random contours
    - b) Energy-minimizing curves
    - c) No contours
    - d) Only fixed
    - **Answer: b) Energy-minimizing curves**

39. **Snake energy:**
    - a) Random energy
    - b) Internal + external energy
    - c) No energy
    - d) Only one type
    - **Answer: b) Internal + external energy**

40. **Internal energy:**
    - a) Random energy
    - b) Contour smoothness/continuity
    - c) No energy
    - d) Only external
    - **Answer: b) Contour smoothness/continuity**

41. **External energy:**
    - a) Random energy
    - b) Image forces (edges, gradients)
    - c) No energy
    - d) Only internal
    - **Answer: b) Image forces (edges, gradients)**

42. **Level set methods:**
    - a) Random methods
    - b) Implicit contour representation
    - c) No methods
    - d) Only explicit
    - **Answer: b) Implicit contour representation**

43. **Level set advantages:**
    - a) Random advantages
    - b) Handles topology changes
    - c) No advantages
    - d) Fixed topology
    - **Answer: b) Handles topology changes**

## Clustering-Based Segmentation

44. **Clustering segmentation:**
    - a) Random clustering
    - b) Groups pixels by feature similarity
    - c) No grouping
    - d) Only spatial
    - **Answer: b) Groups pixels by feature similarity**

45. **K-means clustering:**
    - a) Random clustering
    - b) Partitions into K clusters
    - c) No clustering
    - d) Only 2 clusters
    - **Answer: b) Partitions into K clusters**

46. **K-means algorithm:**
    - a) Random algorithm
    - b) Iteratively updates cluster centers
    - c) No iteration
    - d) Single step
    - **Answer: b) Iteratively updates cluster centers**

47. **K-means requires:**
    - a) Random input
    - b) Predefined number of clusters K
    - c) No input
    - d) Automatic K
    - **Answer: b) Predefined number of clusters K**

48. **Mean shift clustering:**
    - a) Random clustering
    - b) Non-parametric, mode-seeking
    - c) No clustering
    - d) Only K-means
    - **Answer: b) Non-parametric, mode-seeking**

49. **Mean shift advantage:**
    - a) Random advantage
    - b) No predefined cluster count
    - c) No advantage
    - d) Requires K
    - **Answer: b) No predefined cluster count**

50. **Fuzzy C-means:**
    - a) Random clustering
    - b) Soft clustering (membership degrees)
    - c) No clustering
    - d) Only hard clustering
    - **Answer: b) Soft clustering (membership degrees)**

51. **DBSCAN:**
    - a) Random clustering
    - b) Density-based clustering
    - c) No clustering
    - d) Only K-means
    - **Answer: b) Density-based clustering**

52. **DBSCAN advantages:**
    - a) Random advantages
    - b) Finds arbitrary shapes, handles noise
    - c) No advantages
    - d) Only spherical
    - **Answer: b) Finds arbitrary shapes, handles noise**

## Graph-Based Segmentation

53. **Graph-based segmentation:**
    - a) Random segmentation
    - b) Pixels as nodes, edges as similarity
    - c) No segmentation
    - d) Only regions
    - **Answer: b) Pixels as nodes, edges as similarity**

54. **Graph cut:**
    - a) Random cut
    - b) Partitions graph by minimum cut
    - c) No cut
    - d) Only maximum
    - **Answer: b) Partitions graph by minimum cut**

55. **Normalized cut:**
    - a) Random cut
    - b) Balanced graph partitioning
    - c) No cut
    - d) Only minimum
    - **Answer: b) Balanced graph partitioning**

56. **GrabCut:**
    - a) Random method
    - b) Interactive foreground extraction
    - c) No method
    - d) Only automatic
    - **Answer: b) Interactive foreground extraction**

57. **GrabCut uses:**
    - a) Random model
    - b) Gaussian mixture models
    - c) No model
    - d) Only threshold
    - **Answer: b) Gaussian mixture models**

58. **Superpixels:**
    - a) Random pixels
    - b) Groups of similar pixels
    - c) No grouping
    - d) Single pixels
    - **Answer: b) Groups of similar pixels**

59. **Superpixel advantages:**
    - a) Random advantages
    - b) Reduces computational complexity
    - c) No advantages
    - d) Increases complexity
    - **Answer: b) Reduces computational complexity**

60. **SLIC superpixels:**
    - a) Random method
    - b) Simple Linear Iterative Clustering
    - c) No method
    - d) Only graph cut
    - **Answer: b) Simple Linear Iterative Clustering**

## Morphological Segmentation

61. **Morphological watershed:**
    - a) Random watershed
    - b) Uses morphological gradient
    - c) No morphology
    - d) Only intensity
    - **Answer: b) Uses morphological gradient**

62. **Morphological gradient:**
    - a) Random gradient
    - b) Dilation - Erosion
    - c) No gradient
    - d) Only addition
    - **Answer: b) Dilation - Erosion**

63. **Catchment basins:**
    - a) Random basins
    - b) Regions in watershed
    - c) No basins
    - d) Only peaks
    - **Answer: b) Regions in watershed**

64. **Morphological reconstruction:**
    - a) Random reconstruction
    - b) Iterative geodesic operations
    - c) No reconstruction
    - d) Only dilation
    - **Answer: b) Iterative geodesic operations**

65. **H-minima transform:**
    - a) Random transform
    - b) Suppresses shallow minima
    - c) No transform
    - d) Only maxima
    - **Answer: b) Suppresses shallow minima**

66. **Distance transform:**
    - a) Random transform
    - b) Distance to nearest background pixel
    - c) No transform
    - d) Only threshold
    - **Answer: b) Distance to nearest background pixel**

## Texture Segmentation

67. **Texture segmentation:**
    - a) Random segmentation
    - b) Based on texture features
    - c) No segmentation
    - d) Only intensity
    - **Answer: b) Based on texture features**

68. **Texture features:**
    - a) Random features
    - b) Contrast, energy, entropy, homogeneity
    - c) No features
    - d) Only intensity
    - **Answer: b) Contrast, energy, entropy, homogeneity**

69. **GLCM stands for:**
    - a) General Level Co-Matrix
    - b) Gray Level Co-occurrence Matrix
    - c) Random term
    - d) Gradient Level Co-Matrix
    - **Answer: b) Gray Level Co-occurrence Matrix**

70. **GLCM captures:**
    - a) Random information
    - b) Spatial relationships of intensities
    - c) No information
    - d) Only intensity
    - **Answer: b) Spatial relationships of intensities**

71. **Gabor filters:**
    - a) Random filters
    - b) Texture analysis filters
    - c) No filters
    - d) Only smoothing
    - **Answer: b) Texture analysis filters**

72. **LBP stands for:**
    - a) Large Binary Pattern
    - b) Local Binary Pattern
    - c) Random term
    - d) Level Binary Pattern
    - **Answer: b) Local Binary Pattern**

73. **LBP describes:**
    - a) Random description
    - b) Local texture patterns
    - c) No description
    - d) Only global
    - **Answer: b) Local texture patterns**

## Semantic Segmentation

74. **Semantic segmentation:**
    - a) Random segmentation
    - b) Pixel-wise classification
    - c) No segmentation
    - d) Only boundaries
    - **Answer: b) Pixel-wise classification**

75. **Instance segmentation:**
    - a) Random segmentation
    - b) Distinguishes individual object instances
    - c) No segmentation
    - d) Only semantic
    - **Answer: b) Distinguishes individual object instances**

76. **FCN stands for:**
    - a) Fast Convolutional Network
    - b) Fully Convolutional Network
    - c) Random term
    - d) Fixed Convolutional Network
    - **Answer: b) Fully Convolutional Network**

77. **U-Net architecture:**
    - a) Random architecture
    - b) Encoder-decoder with skip connections
    - c) No architecture
    - d) Only encoder
    - **Answer: b) Encoder-decoder with skip connections**

78. **U-Net used for:**
    - a) Random purpose
    - b) Biomedical image segmentation
    - c) No purpose
    - d) Only classification
    - **Answer: b) Biomedical image segmentation**

79. **Mask R-CNN:**
    - a) Random method
    - b) Instance segmentation network
    - c) No method
    - d) Only semantic
    - **Answer: b) Instance segmentation network**

80. **DeepLab:**
    - a) Random method
    - b) Semantic segmentation with atrous convolution
    - c) No method
    - d) Only instance
    - **Answer: b) Semantic segmentation with atrous convolution**

## Evaluation Metrics

81. **Segmentation accuracy:**
    - a) Random metric
    - b) Percentage of correctly classified pixels
    - c) No metric
    - d) Only count
    - **Answer: b) Percentage of correctly classified pixels**

82. **IoU stands for:**
    - a) Internal over Union
    - b) Intersection over Union
    - c) Random term
    - d) Instance over Union
    - **Answer: b) Intersection over Union**

83. **IoU formula:**
    - a) Random formula
    - b) (Area of Overlap) / (Area of Union)
    - c) No formula
    - d) Only overlap
    - **Answer: b) (Area of Overlap) / (Area of Union)**

84. **Dice coefficient:**
    - a) Random coefficient
    - b) 2 × |A ∩ B| / (|A| + |B|)
    - c) No coefficient
    - d) Only IoU
    - **Answer: b) 2 × |A ∩ B| / (|A| + |B|)**

85. **Precision in segmentation:**
    - a) Random metric
    - b) TP / (TP + FP)
    - c) No metric
    - d) Only recall
    - **Answer: b) TP / (TP + FP)**

86. **Recall in segmentation:**
    - a) Random metric
    - b) TP / (TP + FN)
    - c) No metric
    - d) Only precision
    - **Answer: b) TP / (TP + FN)**

87. **F1-score:**
    - a) Random score
    - b) Harmonic mean of precision and recall
    - c) No score
    - d) Only accuracy
    - **Answer: b) Harmonic mean of precision and recall**

88. **Boundary F-score:**
    - a) Random score
    - b) Evaluates boundary accuracy
    - c) No score
    - d) Only region
    - **Answer: b) Evaluates boundary accuracy**

89. **Under-segmentation error:**
    - a) Too many segments
    - b) Segments too large
    - c) Random error
    - d) Perfect segmentation
    - **Answer: b) Segments too large**

90. **Over-segmentation error:**
    - a) Too few segments
    - b) Segments too small
    - c) Random error
    - d) Perfect segmentation
    - **Answer: b) Segments too small**
