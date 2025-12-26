# Chapter 02: Image Enhancement - MCQs

## Enhancement Basics

1. **Image enhancement:**
   - a) Random process
   - b) Improving visual appearance or usefulness
   - c) No improvement
   - d) Only compression
   - **Answer: b) Improving visual appearance or usefulness**

2. **Enhancement is:**
   - a) Objective
   - b) Subjective (application-dependent)
   - c) Random process
   - d) Always same
   - **Answer: b) Subjective (application-dependent)**

3. **Enhancement domains:**
   - a) Single domain
   - b) Spatial domain and frequency domain
   - c) Random domains
   - d) No domains
   - **Answer: b) Spatial domain and frequency domain**

4. **Spatial domain methods:**
   - a) Random methods
   - b) Operate directly on pixels
   - c) No operation
   - d) Only frequency
   - **Answer: b) Operate directly on pixels**

5. **Frequency domain methods:**
   - a) Random methods
   - b) Operate on Fourier transform
   - c) No operation
   - d) Only spatial
   - **Answer: b) Operate on Fourier transform**

## Point Processing

6. **Point processing:**
   - a) Random processing
   - b) Transformation based on single pixel value
   - c) No transformation
   - d) Only neighborhood
   - **Answer: b) Transformation based on single pixel value**

7. **Intensity transformation:**
   - a) Random transformation
   - b) s = T(r) where r=input, s=output
   - c) No transformation
   - d) Only spatial
   - **Answer: b) s = T(r) where r=input, s=output**

8. **Image negative:**
   - a) Random operation
   - b) s = L - 1 - r (inverts intensities)
   - c) No operation
   - d) Only positive
   - **Answer: b) s = L - 1 - r (inverts intensities)**

9. **Log transformation:**
   - a) Random transformation
   - b) s = c × log(1 + r)
   - c) No transformation
   - d) Only linear
   - **Answer: b) s = c × log(1 + r)**

10. **Log transformation expands:**
    - a) Bright values
    - b) Dark values, compresses bright
    - c) Random values
    - d) No expansion
    - **Answer: b) Dark values, compresses bright**

11. **Power-law (gamma) transformation:**
    - a) Random transformation
    - b) s = c × r^γ
    - c) No transformation
    - d) Only log
    - **Answer: b) s = c × r^γ**

12. **Gamma < 1:**
    - a) Darkens image
    - b) Brightens image (expands dark)
    - c) Random effect
    - d) No effect
    - **Answer: b) Brightens image (expands dark)**

13. **Gamma > 1:**
    - a) Brightens image
    - b) Darkens image (compresses dark)
    - c) Random effect
    - d) No effect
    - **Answer: b) Darkens image (compresses dark)**

14. **Gamma correction:**
    - a) Random correction
    - b) Compensates for display nonlinearity
    - c) No correction
    - d) Only brightness
    - **Answer: b) Compensates for display nonlinearity**

15. **Piecewise-linear transformation:**
    - a) Random transformation
    - b) Multiple linear segments
    - c) No transformation
    - d) Single segment
    - **Answer: b) Multiple linear segments**

16. **Contrast stretching:**
    - a) Random stretching
    - b) Expands intensity range
    - c) No expansion
    - d) Only compression
    - **Answer: b) Expands intensity range**

17. **Intensity level slicing:**
    - a) Random slicing
    - b) Highlights specific intensity range
    - c) No highlighting
    - d) Only full range
    - **Answer: b) Highlights specific intensity range**

18. **Bit-plane slicing:**
    - a) Random slicing
    - b) Separates image into bit planes
    - c) No separation
    - d) Only intensity
    - **Answer: b) Separates image into bit planes**

19. **Most significant bit plane:**
    - a) Random plane
    - b) Contains most visual information
    - c) No information
    - d) Least significant
    - **Answer: b) Contains most visual information**

20. **Least significant bit plane:**
    - a) Most information
    - b) Contains subtle details/noise
    - c) Random information
    - d) No details
    - **Answer: b) Contains subtle details/noise**

## Histogram Processing

21. **Histogram equalization purpose:**
    - a) Random purpose
    - b) Uniform histogram, enhanced contrast
    - c) No purpose
    - d) Only compression
    - **Answer: b) Uniform histogram, enhanced contrast**

22. **Histogram equalization is:**
    - a) Local operation
    - b) Global operation
    - c) Random operation
    - d) No operation
    - **Answer: b) Global operation**

23. **Histogram specification:**
    - a) Random specification
    - b) Matches desired histogram shape
    - c) No matching
    - d) Only equalization
    - **Answer: b) Matches desired histogram shape**

24. **Histogram matching:**
    - a) Random matching
    - b) Same as histogram specification
    - c) No matching
    - d) Only equalization
    - **Answer: b) Same as histogram specification**

25. **Local histogram equalization:**
    - a) Random operation
    - b) Applies equalization to neighborhoods
    - c) No operation
    - d) Only global
    - **Answer: b) Applies equalization to neighborhoods**

26. **Adaptive histogram equalization (AHE):**
    - a) Random method
    - b) Local histogram processing
    - c) No adaptation
    - d) Only global
    - **Answer: b) Local histogram processing**

27. **CLAHE stands for:**
    - a) Central Limited AHE
    - b) Contrast Limited Adaptive Histogram Equalization
    - c) Random term
    - d) Color Limited AHE
    - **Answer: b) Contrast Limited Adaptive Histogram Equalization**

28. **CLAHE prevents:**
    - a) Random problem
    - b) Over-amplification of noise
    - c) No prevention
    - d) Only enhancement
    - **Answer: b) Over-amplification of noise**

## Spatial Filtering

29. **Spatial filter:**
    - a) Random filter
    - b) Mask/kernel applied to neighborhood
    - c) No filter
    - d) Only frequency
    - **Answer: b) Mask/kernel applied to neighborhood**

30. **Linear spatial filter:**
    - a) Random filter
    - b) Weighted sum of neighborhood
    - c) No filter
    - d) Only nonlinear
    - **Answer: b) Weighted sum of neighborhood**

31. **Convolution:**
    - a) Random operation
    - b) Sliding kernel over image
    - c) No operation
    - d) Only correlation
    - **Answer: b) Sliding kernel over image**

32. **Correlation:**
    - a) Random operation
    - b) Similar to convolution (kernel not flipped)
    - c) No operation
    - d) Only convolution
    - **Answer: b) Similar to convolution (kernel not flipped)**

33. **Smoothing filters:**
    - a) Random filters
    - b) Reduce noise, blur image
    - c) No effect
    - d) Only sharpen
    - **Answer: b) Reduce noise, blur image**

34. **Averaging (box) filter:**
    - a) Random filter
    - b) All coefficients equal (1/n)
    - c) No filter
    - d) Only Gaussian
    - **Answer: b) All coefficients equal (1/n)**

35. **Gaussian filter:**
    - a) Random filter
    - b) Weighted average (Gaussian distribution)
    - c) No filter
    - d) Only averaging
    - **Answer: b) Weighted average (Gaussian distribution)**

36. **Gaussian filter advantage:**
    - a) Random advantage
    - b) Less edge blurring than averaging
    - c) No advantage
    - d) Same as averaging
    - **Answer: b) Less edge blurring than averaging**

37. **Median filter:**
    - a) Linear filter
    - b) Nonlinear (median of neighborhood)
    - c) Random filter
    - d) Only mean
    - **Answer: b) Nonlinear (median of neighborhood)**

38. **Median filter best for:**
    - a) Random noise
    - b) Salt-and-pepper noise
    - c) No noise
    - d) Only Gaussian
    - **Answer: b) Salt-and-pepper noise**

39. **Order-statistic filters:**
    - a) Linear filters
    - b) Nonlinear (based on ranking)
    - c) Random filters
    - d) Only median
    - **Answer: b) Nonlinear (based on ranking)**

40. **Max filter:**
    - a) Random filter
    - b) Maximum value in neighborhood
    - c) No filter
    - d) Only min
    - **Answer: b) Maximum value in neighborhood**

41. **Min filter:**
    - a) Random filter
    - b) Minimum value in neighborhood
    - c) No filter
    - d) Only max
    - **Answer: b) Minimum value in neighborhood**

42. **Midpoint filter:**
    - a) Random filter
    - b) (max + min) / 2
    - c) No filter
    - d) Only median
    - **Answer: b) (max + min) / 2**

## Sharpening Filters

43. **Sharpening filters:**
    - a) Random filters
    - b) Enhance edges and details
    - c) No enhancement
    - d) Only blur
    - **Answer: b) Enhance edges and details**

44. **Laplacian operator:**
    - a) Random operator
    - b) Second derivative (edge detection)
    - c) No derivative
    - d) Only first
    - **Answer: b) Second derivative (edge detection)**

45. **Laplacian formula:**
    - a) Random formula
    - b) ∂²f/∂x² + ∂²f/∂y²
    - c) No formula
    - d) Only first derivative
    - **Answer: b) ∂²f/∂x² + ∂²f/∂y²**

46. **Laplacian kernel sum:**
    - a) Positive
    - b) Zero
    - c) Random sum
    - d) Negative
    - **Answer: b) Zero**

47. **Unsharp masking:**
    - a) Random masking
    - b) Original + (Original - Blurred)
    - c) No masking
    - d) Only blur
    - **Answer: b) Original + (Original - Blurred)**

48. **High-boost filtering:**
    - a) Random filtering
    - b) Amplified unsharp masking
    - c) No filtering
    - d) Only low-pass
    - **Answer: b) Amplified unsharp masking**

49. **First derivative:**
    - a) Random derivative
    - b) Gradient magnitude (edge strength)
    - c) No derivative
    - d) Only second
    - **Answer: b) Gradient magnitude (edge strength)**

50. **Sobel operator:**
    - a) Random operator
    - b) First derivative approximation
    - c) No operator
    - d) Only second
    - **Answer: b) First derivative approximation**

51. **Prewitt operator:**
    - a) Random operator
    - b) First derivative (similar to Sobel)
    - c) No operator
    - d) Only second
    - **Answer: b) First derivative (similar to Sobel)**

52. **Roberts operator:**
    - a) Random operator
    - b) Diagonal gradient (2×2 kernels)
    - c) No operator
    - d) Only 3×3
    - **Answer: b) Diagonal gradient (2×2 kernels)**

## Frequency Domain Filtering

53. **Frequency domain filtering:**
    - a) Random filtering
    - b) Multiply FFT by filter, inverse FFT
    - c) No filtering
    - d) Only spatial
    - **Answer: b) Multiply FFT by filter, inverse FFT**

54. **Low-pass filter:**
    - a) Random filter
    - b) Passes low frequencies, blocks high
    - c) No filter
    - d) Only high
    - **Answer: b) Passes low frequencies, blocks high**

55. **Low-pass filter effect:**
    - a) Sharpens image
    - b) Smooths/blurs image
    - c) Random effect
    - d) No effect
    - **Answer: b) Smooths/blurs image**

56. **High-pass filter:**
    - a) Random filter
    - b) Passes high frequencies, blocks low
    - c) No filter
    - d) Only low
    - **Answer: b) Passes high frequencies, blocks low**

57. **High-pass filter effect:**
    - a) Blurs image
    - b) Sharpens, enhances edges
    - c) Random effect
    - d) No effect
    - **Answer: b) Sharpens, enhances edges**

58. **Band-pass filter:**
    - a) Random filter
    - b) Passes specific frequency band
    - c) No filter
    - d) All frequencies
    - **Answer: b) Passes specific frequency band**

59. **Band-reject (notch) filter:**
    - a) Random filter
    - b) Blocks specific frequency band
    - c) No filter
    - d) All frequencies
    - **Answer: b) Blocks specific frequency band**

60. **Ideal low-pass filter:**
    - a) Random filter
    - b) Sharp cutoff at frequency D₀
    - c) No filter
    - d) Smooth transition
    - **Answer: b) Sharp cutoff at frequency D₀**

61. **Ideal filter problem:**
    - a) Random problem
    - b) Ringing artifacts
    - c) No problem
    - d) Perfect filter
    - **Answer: b) Ringing artifacts**

62. **Butterworth filter:**
    - a) Random filter
    - b) Smooth transition, no ringing
    - c) No filter
    - d) Sharp cutoff
    - **Answer: b) Smooth transition, no ringing**

63. **Gaussian low-pass filter:**
    - a) Random filter
    - b) Gaussian function, no ringing
    - c) No filter
    - d) Sharp cutoff
    - **Answer: b) Gaussian function, no ringing**

64. **Homomorphic filtering:**
    - a) Random filtering
    - b) Separates illumination and reflectance
    - c) No filtering
    - d) Only spatial
    - **Answer: b) Separates illumination and reflectance**

## Color Image Enhancement

65. **Color enhancement methods:**
    - a) Single method
    - b) Per-channel, HSV/HSI manipulation
    - c) Random methods
    - d) No methods
    - **Answer: b) Per-channel, HSV/HSI manipulation**

66. **RGB channel processing:**
    - a) Random processing
    - b) Apply enhancement to each channel
    - c) No processing
    - d) Only one channel
    - **Answer: b) Apply enhancement to each channel**

67. **HSV enhancement:**
    - a) Random enhancement
    - b) Adjust H, S, V independently
    - c) No enhancement
    - d) Only RGB
    - **Answer: b) Adjust H, S, V independently**

68. **Adjusting V channel:**
    - a) Random adjustment
    - b) Changes brightness
    - c) No change
    - d) Only color
    - **Answer: b) Changes brightness**

69. **Adjusting S channel:**
    - a) Random adjustment
    - b) Changes color intensity
    - c) No change
    - d) Only brightness
    - **Answer: b) Changes color intensity**

70. **Adjusting H channel:**
    - a) Random adjustment
    - b) Changes hue/color
    - c) No change
    - d) Only brightness
    - **Answer: b) Changes hue/color**

## Noise Models

71. **Gaussian noise:**
    - a) Random noise
    - b) Normal distribution noise
    - c) No noise
    - d) Only impulse
    - **Answer: b) Normal distribution noise**

72. **Salt-and-pepper noise:**
    - a) Random noise
    - b) Random white and black pixels
    - c) No noise
    - d) Only Gaussian
    - **Answer: b) Random white and black pixels**

73. **Impulse noise:**
    - a) Random noise
    - b) Salt-and-pepper noise
    - c) No noise
    - d) Only Gaussian
    - **Answer: b) Salt-and-pepper noise**

74. **Uniform noise:**
    - a) Random noise
    - b) Equally likely values in range
    - c) No noise
    - d) Only Gaussian
    - **Answer: b) Equally likely values in range**

75. **Rayleigh noise:**
    - a) Random noise
    - b) Rayleigh distribution
    - c) No noise
    - d) Only Gaussian
    - **Answer: b) Rayleigh distribution**

76. **Periodic noise:**
    - a) Random noise
    - b) Spatially periodic patterns
    - c) No noise
    - d) Only Gaussian
    - **Answer: b) Spatially periodic patterns**

## Morphological Operations

77. **Morphological operations:**
    - a) Random operations
    - b) Shape-based image processing
    - c) No operations
    - d) Only intensity
    - **Answer: b) Shape-based image processing**

78. **Structuring element:**
    - a) Random element
    - b) Probe/kernel for morphological ops
    - c) No element
    - d) Only pixel
    - **Answer: b) Probe/kernel for morphological ops**

79. **Erosion:**
    - a) Random operation
    - b) Shrinks objects, removes small details
    - c) No operation
    - d) Only dilate
    - **Answer: b) Shrinks objects, removes small details**

80. **Dilation:**
    - a) Random operation
    - b) Expands objects, fills gaps
    - c) No operation
    - d) Only erode
    - **Answer: b) Expands objects, fills gaps**

81. **Opening:**
    - a) Random operation
    - b) Erosion followed by dilation
    - c) No operation
    - d) Only closing
    - **Answer: b) Erosion followed by dilation**

82. **Closing:**
    - a) Random operation
    - b) Dilation followed by erosion
    - c) No operation
    - d) Only opening
    - **Answer: b) Dilation followed by erosion**

83. **Opening removes:**
    - a) Large objects
    - b) Small protrusions, noise
    - c) Random removal
    - d) Nothing
    - **Answer: b) Small protrusions, noise**

84. **Closing fills:**
    - a) Random areas
    - b) Small holes, connects objects
    - c) No filling
    - d) Large holes
    - **Answer: b) Small holes, connects objects**

## Edge Detection

85. **Edge detection:**
    - a) Random detection
    - b) Identifies boundaries/discontinuities
    - c) No detection
    - d) Only smooth
    - **Answer: b) Identifies boundaries/discontinuities**

86. **Canny edge detector:**
    - a) Random detector
    - b) Multi-stage optimal edge detector
    - c) No detector
    - d) Only Sobel
    - **Answer: b) Multi-stage optimal edge detector**

87. **Canny stages:**
    - a) Single stage
    - b) Smoothing, gradient, non-max suppression, hysteresis
    - c) Random stages
    - d) No stages
    - **Answer: b) Smoothing, gradient, non-max suppression, hysteresis**

88. **Marr-Hildreth edge detector:**
    - a) Random detector
    - b) Laplacian of Gaussian (LoG)
    - c) No detector
    - d) Only Canny
    - **Answer: b) Laplacian of Gaussian (LoG)**

89. **Zero-crossing:**
    - a) Random crossing
    - b) Laplacian changes sign (edge location)
    - c) No crossing
    - d) Only positive
    - **Answer: b) Laplacian changes sign (edge location)**

90. **Hysteresis thresholding:**
    - a) Single threshold
    - b) Two thresholds (high and low)
    - c) Random thresholding
    - d) No threshold
    - **Answer: b) Two thresholds (high and low)**
