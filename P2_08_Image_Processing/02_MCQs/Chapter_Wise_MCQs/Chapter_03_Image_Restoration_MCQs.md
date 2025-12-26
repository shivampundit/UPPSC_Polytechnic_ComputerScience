# Chapter 03: Image Restoration - MCQs

## Restoration Basics

1. **Image restoration:**
   - a) Subjective process
   - b) Objective process using degradation model
   - c) Random process
   - d) Only enhancement
   - **Answer: b) Objective process using degradation model**

2. **Restoration vs Enhancement:**
   - a) Same process
   - b) Restoration uses degradation model, enhancement subjective
   - c) Random difference
   - d) No difference
   - **Answer: b) Restoration uses degradation model, enhancement subjective**

3. **Degradation model:**
   - a) Random model
   - b) g(x,y) = H[f(x,y)] + η(x,y)
   - c) No model
   - d) Only noise
   - **Answer: b) g(x,y) = H[f(x,y)] + η(x,y)**

4. **In degradation model, g(x,y) is:**
   - a) Random image
   - b) Degraded/observed image
   - c) No image
   - d) Only noise
   - **Answer: b) Degraded/observed image**

5. **In degradation model, f(x,y) is:**
   - a) Degraded image
   - b) Original image
   - c) Random image
   - d) Only noise
   - **Answer: b) Original image**

6. **In degradation model, H is:**
   - a) Random operator
   - b) Degradation operator/PSF
   - c) No operator
   - d) Only noise
   - **Answer: b) Degradation operator/PSF**

7. **In degradation model, η(x,y) is:**
   - a) Random term
   - b) Additive noise
   - c) No noise
   - d) Only blur
   - **Answer: b) Additive noise**

8. **PSF stands for:**
   - a) Picture System Function
   - b) Point Spread Function
   - c) Random term
   - d) Pixel Spread Function
   - **Answer: b) Point Spread Function**

## Noise Models

9. **Additive noise:**
   - a) Random noise
   - b) Added to signal: g = f + η
   - c) No addition
   - d) Only multiplicative
   - **Answer: b) Added to signal: g = f + η**

10. **Multiplicative noise:**
    - a) Random noise
    - b) Multiplied with signal: g = f × η
    - c) No multiplication
    - d) Only additive
    - **Answer: b) Multiplied with signal: g = f × η**

11. **White noise:**
    - a) Random noise
    - b) Equal power at all frequencies
    - c) No power
    - d) Only low frequency
    - **Answer: b) Equal power at all frequencies**

12. **Gaussian white noise:**
    - a) Random noise
    - b) Normal distribution, white spectrum
    - c) No noise
    - d) Only impulse
    - **Answer: b) Normal distribution, white spectrum**

13. **Shot noise:**
    - a) Random noise
    - b) Discrete nature of photons/electrons
    - c) No noise
    - d) Only Gaussian
    - **Answer: b) Discrete nature of photons/electrons**

14. **Quantization noise:**
    - a) Random noise
    - b) Error from digitizing continuous values
    - c) No noise
    - d) Only Gaussian
    - **Answer: b) Error from digitizing continuous values**

15. **Speckle noise:**
    - a) Random noise
    - b) Multiplicative noise (radar, ultrasound)
    - c) No noise
    - d) Only additive
    - **Answer: b) Multiplicative noise (radar, ultrasound)**

## Noise Reduction

16. **Mean filter for noise:**
    - a) Random filter
    - b) Reduces Gaussian noise, blurs edges
    - c) No effect
    - d) Only sharpens
    - **Answer: b) Reduces Gaussian noise, blurs edges**

17. **Median filter best for:**
    - a) Gaussian noise
    - b) Impulse/salt-and-pepper noise
    - c) Random noise
    - d) No noise
    - **Answer: b) Impulse/salt-and-pepper noise**

18. **Adaptive filter:**
    - a) Fixed filter
    - b) Adjusts behavior based on local statistics
    - c) Random filter
    - d) No adaptation
    - **Answer: b) Adjusts behavior based on local statistics**

19. **Adaptive local noise reduction:**
    - a) Random reduction
    - b) Uses local mean and variance
    - c) No reduction
    - d) Only global
    - **Answer: b) Uses local mean and variance**

20. **Wiener filter:**
    - a) Random filter
    - b) MSE-optimal linear filter
    - c) No filter
    - d) Only median
    - **Answer: b) MSE-optimal linear filter**

21. **Wiener filter requires:**
    - a) Random information
    - b) Power spectra of signal and noise
    - c) No information
    - d) Only image
    - **Answer: b) Power spectra of signal and noise**

22. **Bilateral filter:**
    - a) Random filter
    - b) Edge-preserving smoothing filter
    - c) No filter
    - d) Only mean
    - **Answer: b) Edge-preserving smoothing filter**

23. **Bilateral filter considers:**
    - a) Random factors
    - b) Spatial and intensity similarity
    - c) No factors
    - d) Only spatial
    - **Answer: b) Spatial and intensity similarity**

24. **Non-local means filter:**
    - a) Random filter
    - b) Uses similar patches in entire image
    - c) No filter
    - d) Only local
    - **Answer: b) Uses similar patches in entire image**

## Inverse Filtering

25. **Inverse filter:**
    - a) Random filter
    - b) F̂ = G/H (frequency domain)
    - c) No filter
    - d) Only forward
    - **Answer: b) F̂ = G/H (frequency domain)**

26. **Inverse filter problem:**
    - a) Random problem
    - b) Amplifies noise at H=0 or small
    - c) No problem
    - d) Perfect restoration
    - **Answer: b) Amplifies noise at H=0 or small**

27. **Direct inverse filtering:**
    - a) Random filtering
    - b) Simple division in frequency domain
    - c) No filtering
    - d) Only spatial
    - **Answer: b) Simple division in frequency domain**

28. **Pseudo-inverse filter:**
    - a) Random filter
    - b) Limited inverse (threshold small H values)
    - c) No filter
    - d) Full inverse
    - **Answer: b) Limited inverse (threshold small H values)**

29. **Constrained least squares:**
    - a) Random method
    - b) Balances smoothness and fidelity
    - c) No method
    - d) Only inverse
    - **Answer: b) Balances smoothness and fidelity**

30. **Regularization:**
    - a) Random process
    - b) Adds constraint to stabilize solution
    - c) No process
    - d) Only inversion
    - **Answer: b) Adds constraint to stabilize solution**

## Wiener Filtering

31. **Wiener filter formula:**
    - a) Random formula
    - b) F̂ = [H*/|H|²+K] × G
    - c) No formula
    - d) Only inverse
    - **Answer: b) F̂ = [H*/|H|²+K] × G**

32. **K in Wiener filter:**
    - a) Random constant
    - b) Noise-to-signal power ratio
    - c) No constant
    - d) Only gain
    - **Answer: b) Noise-to-signal power ratio**

33. **When K=0 in Wiener:**
    - a) Random result
    - b) Reduces to inverse filter
    - c) No filtering
    - d) Maximum smoothing
    - **Answer: b) Reduces to inverse filter**

34. **Large K in Wiener:**
    - a) No smoothing
    - b) More smoothing, less noise amplification
    - c) Random effect
    - d) Perfect restoration
    - **Answer: b) More smoothing, less noise amplification**

35. **Wiener filter is:**
    - a) Nonlinear
    - b) Linear MSE-optimal
    - c) Random filter
    - d) No optimization
    - **Answer: b) Linear MSE-optimal**

36. **Wiener filter assumes:**
    - a) Random assumptions
    - b) Stationary processes, known statistics
    - c) No assumptions
    - d) Only noise
    - **Answer: b) Stationary processes, known statistics**

## Motion Blur

37. **Motion blur caused by:**
    - a) Random cause
    - b) Relative motion during exposure
    - c) No motion
    - d) Only noise
    - **Answer: b) Relative motion during exposure**

38. **Uniform linear motion PSF:**
    - a) Random PSF
    - b) Sinc function in frequency domain
    - c) No PSF
    - d) Only Gaussian
    - **Answer: b) Sinc function in frequency domain**

39. **Motion blur length parameter:**
    - a) Random parameter
    - b) Distance moved during exposure
    - c) No parameter
    - d) Only angle
    - **Answer: b) Distance moved during exposure**

40. **Motion blur angle parameter:**
    - a) Random parameter
    - b) Direction of motion
    - c) No parameter
    - d) Only length
    - **Answer: b) Direction of motion**

41. **Atmospheric turbulence blur:**
    - a) Random blur
    - b) Due to temperature variations
    - c) No blur
    - d) Only motion
    - **Answer: b) Due to temperature variations**

42. **Out-of-focus blur:**
    - a) Random blur
    - b) Defocus PSF (circular)
    - c) No blur
    - d) Only motion
    - **Answer: b) Defocus PSF (circular)**

## Blind Deconvolution

43. **Blind deconvolution:**
    - a) Random deconvolution
    - b) Restoring without knowing PSF
    - c) No restoration
    - d) Known PSF
    - **Answer: b) Restoring without knowing PSF**

44. **Blind deconvolution estimates:**
    - a) Random estimates
    - b) Both image and PSF
    - c) No estimates
    - d) Only image
    - **Answer: b) Both image and PSF**

45. **Iterative blind deconvolution:**
    - a) Random iteration
    - b) Alternates between image and PSF estimation
    - c) No iteration
    - d) Single step
    - **Answer: b) Alternates between image and PSF estimation**

46. **Maximum likelihood estimation:**
    - a) Random estimation
    - b) Statistical estimation method
    - c) No estimation
    - d) Only filtering
    - **Answer: b) Statistical estimation method**

47. **Richardson-Lucy algorithm:**
    - a) Random algorithm
    - b) Iterative ML deconvolution
    - c) No algorithm
    - d) Only single step
    - **Answer: b) Iterative ML deconvolution**

48. **Richardson-Lucy assumes:**
    - a) Gaussian noise
    - b) Poisson noise
    - c) Random noise
    - d) No noise
    - **Answer: b) Poisson noise**

## Geometric Transformations

49. **Geometric transformation:**
    - a) Random transformation
    - b) Changes spatial relationships of pixels
    - c) No transformation
    - d) Only intensity
    - **Answer: b) Changes spatial relationships of pixels**

50. **Affine transformation:**
    - a) Random transformation
    - b) Preserves parallel lines
    - c) No transformation
    - d) Only rotation
    - **Answer: b) Preserves parallel lines**

51. **Affine includes:**
    - a) Single operation
    - b) Translation, rotation, scaling, shear
    - c) Random operations
    - d) No operations
    - **Answer: b) Translation, rotation, scaling, shear**

52. **Projective transformation:**
    - a) Random transformation
    - b) Perspective transformation
    - c) No transformation
    - d) Only affine
    - **Answer: b) Perspective transformation**

53. **Image warping:**
    - a) Random warping
    - b) Non-rigid geometric transformation
    - c) No warping
    - d) Only rigid
    - **Answer: b) Non-rigid geometric transformation**

54. **Forward mapping:**
    - a) Random mapping
    - b) Maps source to destination coordinates
    - c) No mapping
    - d) Only backward
    - **Answer: b) Maps source to destination coordinates**

55. **Backward mapping:**
    - a) Random mapping
    - b) Maps destination to source coordinates
    - c) No mapping
    - d) Only forward
    - **Answer: b) Maps destination to source coordinates**

56. **Backward mapping advantage:**
    - a) Random advantage
    - b) No holes in output image
    - c) No advantage
    - d) Only forward
    - **Answer: b) No holes in output image**

## Interpolation

57. **Interpolation:**
    - a) Random process
    - b) Estimating values at non-grid locations
    - c) No estimation
    - d) Only sampling
    - **Answer: b) Estimating values at non-grid locations**

58. **Nearest neighbor interpolation:**
    - a) Random interpolation
    - b) Uses closest pixel value
    - c) No interpolation
    - d) Only bilinear
    - **Answer: b) Uses closest pixel value**

59. **Nearest neighbor quality:**
    - a) Best quality
    - b) Fastest but blocky artifacts
    - c) Random quality
    - d) Perfect
    - **Answer: b) Fastest but blocky artifacts**

60. **Bilinear interpolation:**
    - a) Random interpolation
    - b) Linear interpolation in 2D (4 neighbors)
    - c) No interpolation
    - d) Only 1 neighbor
    - **Answer: b) Linear interpolation in 2D (4 neighbors)**

61. **Bicubic interpolation:**
    - a) Random interpolation
    - b) Cubic interpolation (16 neighbors)
    - c) No interpolation
    - d) Only 4 neighbors
    - **Answer: b) Cubic interpolation (16 neighbors)**

62. **Bicubic quality:**
    - a) Worst quality
    - b) Smoother, better quality than bilinear
    - c) Random quality
    - d) Same as nearest
    - **Answer: b) Smoother, better quality than bilinear**

63. **Lanczos interpolation:**
    - a) Random interpolation
    - b) Sinc-based interpolation
    - c) No interpolation
    - d) Only nearest
    - **Answer: b) Sinc-based interpolation**

## Image Registration

64. **Image registration:**
    - a) Random registration
    - b) Aligning multiple images
    - c) No alignment
    - d) Only single image
    - **Answer: b) Aligning multiple images**

65. **Registration applications:**
    - a) Random applications
    - b) Medical imaging, remote sensing, panorama
    - c) No applications
    - d) Only display
    - **Answer: b) Medical imaging, remote sensing, panorama**

66. **Feature-based registration:**
    - a) Random registration
    - b) Uses corresponding features/points
    - c) No features
    - d) Only intensity
    - **Answer: b) Uses corresponding features/points**

67. **Intensity-based registration:**
    - a) Random registration
    - b) Optimizes similarity metric
    - c) No optimization
    - d) Only features
    - **Answer: b) Optimizes similarity metric**

68. **Similarity metrics:**
    - a) Single metric
    - b) MSE, correlation, mutual information
    - c) Random metrics
    - d) No metrics
    - **Answer: b) MSE, correlation, mutual information**

69. **Mutual information:**
    - a) Random information
    - b) Statistical dependence measure
    - c) No information
    - d) Only correlation
    - **Answer: b) Statistical dependence measure**

70. **Control points:**
    - a) Random points
    - b) Corresponding points in images
    - c) No points
    - d) Only one image
    - **Answer: b) Corresponding points in images**

## Super-Resolution

71. **Super-resolution:**
    - a) Random resolution
    - b) Increasing image resolution beyond sensor
    - c) No increase
    - d) Only downsampling
    - **Answer: b) Increasing image resolution beyond sensor**

72. **Super-resolution approaches:**
    - a) Single approach
    - b) Multiple frames, learning-based
    - c) Random approaches
    - d) No approaches
    - **Answer: b) Multiple frames, learning-based**

73. **Multi-frame super-resolution:**
    - a) Random method
    - b) Combines sub-pixel shifted images
    - c) No combination
    - d) Only single frame
    - **Answer: b) Combines sub-pixel shifted images**

74. **Learning-based super-resolution:**
    - a) Random learning
    - b) Uses trained models/neural networks
    - c) No learning
    - d) Only classical
    - **Answer: b) Uses trained models/neural networks**

75. **Upsampling:**
    - a) Random process
    - b) Increasing image size
    - c) No increase
    - d) Only downsampling
    - **Answer: b) Increasing image size**

76. **Downsampling:**
    - a) Random process
    - b) Decreasing image size
    - c) No decrease
    - d) Only upsampling
    - **Answer: b) Decreasing image size**

## Deblurring Techniques

77. **Deblurring:**
    - a) Random process
    - b) Removing blur from image
    - c) No removal
    - d) Only adding blur
    - **Answer: b) Removing blur from image**

78. **Deconvolution:**
    - a) Random process
    - b) Inverse of convolution
    - c) No process
    - d) Only convolution
    - **Answer: b) Inverse of convolution**

79. **Total variation regularization:**
    - a) Random regularization
    - b) Preserves edges while denoising
    - c) No regularization
    - d) Only smoothing
    - **Answer: b) Preserves edges while denoising**

80. **Sparse coding:**
    - a) Random coding
    - b) Represents image with few basis elements
    - c) No coding
    - d) Only dense
    - **Answer: b) Represents image with few basis elements**

81. **Dictionary learning:**
    - a) Random learning
    - b) Learning sparse representation basis
    - c) No learning
    - d) Only predefined
    - **Answer: b) Learning sparse representation basis**

## Inpainting

82. **Image inpainting:**
    - a) Random process
    - b) Filling missing or damaged regions
    - c) No filling
    - d) Only removal
    - **Answer: b) Filling missing or damaged regions**

83. **Inpainting applications:**
    - a) Random applications
    - b) Restoration, object removal, scratch removal
    - c) No applications
    - d) Only display
    - **Answer: b) Restoration, object removal, scratch removal**

84. **Texture synthesis:**
    - a) Random synthesis
    - b) Generating texture patterns
    - c) No synthesis
    - d) Only removal
    - **Answer: b) Generating texture patterns**

85. **Exemplar-based inpainting:**
    - a) Random inpainting
    - b) Copies patches from known regions
    - c) No copying
    - d) Only diffusion
    - **Answer: b) Copies patches from known regions**

86. **Diffusion-based inpainting:**
    - a) Random inpainting
    - b) Propagates information from boundaries
    - c) No propagation
    - d) Only patches
    - **Answer: b) Propagates information from boundaries**

## Degradation Estimation

87. **PSF estimation:**
    - a) Random estimation
    - b) Determining blur kernel
    - c) No estimation
    - d) Known PSF
    - **Answer: b) Determining blur kernel**

88. **Cepstrum method:**
    - a) Random method
    - b) Uses inverse FFT of log spectrum
    - c) No method
    - d) Only spatial
    - **Answer: b) Uses inverse FFT of log spectrum**

89. **Parametric PSF estimation:**
    - a) Random estimation
    - b) Estimates PSF parameters (motion length, angle)
    - c) No estimation
    - d) Non-parametric only
    - **Answer: b) Estimates PSF parameters (motion length, angle)**

90. **Noise estimation:**
    - a) Random estimation
    - b) Determining noise characteristics/variance
    - c) No estimation
    - d) Known noise
    - **Answer: b) Determining noise characteristics/variance**
