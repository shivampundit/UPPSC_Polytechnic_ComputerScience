# Chapter 05: Image Compression and Recognition - MCQs

## Compression Basics

1. **Image compression:**
   - a) Random process
   - b) Reducing image size/storage
   - c) No reduction
   - d) Only enlargement
   - **Answer: b) Reducing image size/storage**

2. **Compression ratio:**
   - a) Random ratio
   - b) Original size / Compressed size
   - c) No ratio
   - d) Compressed / Original
   - **Answer: b) Original size / Compressed size**

3. **Data redundancy:**
   - a) Random redundancy
   - b) Unnecessary or duplicated information
   - c) No redundancy
   - d) All necessary
   - **Answer: b) Unnecessary or duplicated information**

4. **Types of redundancy:**
   - a) Single type
   - b) Coding, spatial, temporal
   - c) Random types
   - d) No types
   - **Answer: b) Coding, spatial, temporal**

5. **Coding redundancy:**
   - a) Random redundancy
   - b) Inefficient code assignment
   - c) No redundancy
   - d) Only spatial
   - **Answer: b) Inefficient code assignment**

6. **Spatial redundancy:**
   - a) Random redundancy
   - b) Correlation between neighboring pixels
   - c) No redundancy
   - d) Only temporal
   - **Answer: b) Correlation between neighboring pixels**

7. **Temporal redundancy:**
   - a) Random redundancy
   - b) Similarity between consecutive frames
   - c) No redundancy
   - d) Only spatial
   - **Answer: b) Similarity between consecutive frames**

8. **Psychovisual redundancy:**
   - a) Random redundancy
   - b) Information ignored by human vision
   - c) No redundancy
   - d) All visible
   - **Answer: b) Information ignored by human vision**

## Lossless vs Lossy

9. **Lossless compression:**
   - a) Random compression
   - b) Perfect reconstruction possible
   - c) No reconstruction
   - d) Data loss
   - **Answer: b) Perfect reconstruction possible**

10. **Lossy compression:**
    - a) Perfect reconstruction
    - b) Some data lost, approximate reconstruction
    - c) Random compression
    - d) No loss
    - **Answer: b) Some data lost, approximate reconstruction**

11. **Lossless suitable for:**
    - a) Random images
    - b) Medical, legal, text documents
    - c) No images
    - d) Only photos
    - **Answer: b) Medical, legal, text documents**

12. **Lossy suitable for:**
    - a) Medical images
    - b) Photos, video (acceptable quality loss)
    - c) Random images
    - d) No images
    - **Answer: b) Photos, video (acceptable quality loss)**

13. **Lossless compression ratio:**
    - a) Very high
    - b) Lower than lossy (2:1 to 10:1)
    - c) Random ratio
    - d) 100:1
    - **Answer: b) Lower than lossy (2:1 to 10:1)**

14. **Lossy compression ratio:**
    - a) Very low
    - b) Higher than lossless (10:1 to 100:1+)
    - c) Random ratio
    - d) 2:1
    - **Answer: b) Higher than lossless (10:1 to 100:1+)**

## Huffman Coding

15. **Huffman coding:**
    - a) Random coding
    - b) Variable-length prefix coding
    - c) No coding
    - d) Fixed length
    - **Answer: b) Variable-length prefix coding**

16. **Huffman coding is:**
    - a) Lossy
    - b) Lossless
    - c) Random compression
    - d) No compression
    - **Answer: b) Lossless**

17. **Huffman coding uses:**
    - a) Random tree
    - b) Binary tree based on probabilities
    - c) No tree
    - d) Only array
    - **Answer: b) Binary tree based on probabilities**

18. **Huffman frequent symbols:**
    - a) Long codes
    - b) Shorter codes
    - c) Random codes
    - d) Same length
    - **Answer: b) Shorter codes**

19. **Huffman rare symbols:**
    - a) Short codes
    - b) Longer codes
    - c) Random codes
    - d) Same length
    - **Answer: b) Longer codes**

20. **Huffman is:**
    - a) Random coding
    - b) Optimal for symbol-by-symbol coding
    - c) No optimization
    - d) Sub-optimal
    - **Answer: b) Optimal for symbol-by-symbol coding**

## Run-Length Encoding

21. **RLE (Run-Length Encoding):**
    - a) Random encoding
    - b) Encodes consecutive identical values
    - c) No encoding
    - d) Only Huffman
    - **Answer: b) Encodes consecutive identical values**

22. **RLE is:**
    - a) Lossy
    - b) Lossless
    - c) Random compression
    - d) No compression
    - **Answer: b) Lossless**

23. **RLE effective for:**
    - a) Random images
    - b) Images with long runs (binary, simple)
    - c) No images
    - d) Complex photos
    - **Answer: b) Images with long runs (binary, simple)**

24. **RLE format:**
    - a) Random format
    - b) (value, count) pairs
    - c) No format
    - d) Only value
    - **Answer: b) (value, count) pairs**

25. **RLE in JPEG:**
    - a) Not used
    - b) Used for AC coefficients
    - c) Random use
    - d) Only DC
    - **Answer: b) Used for AC coefficients**

## LZW Compression

26. **LZW stands for:**
    - a) Long Zero Wavelet
    - b) Lempel-Ziv-Welch
    - c) Random term
    - d) Linear Zero Width
    - **Answer: b) Lempel-Ziv-Welch**

27. **LZW is:**
    - a) Lossy
    - b) Lossless dictionary-based
    - c) Random compression
    - d) No dictionary
    - **Answer: b) Lossless dictionary-based**

28. **LZW builds:**
    - a) Random structure
    - b) Dictionary of patterns dynamically
    - c) No dictionary
    - d) Only static
    - **Answer: b) Dictionary of patterns dynamically**

29. **LZW used in:**
    - a) Random formats
    - b) GIF, TIFF
    - c) No formats
    - d) Only JPEG
    - **Answer: b) GIF, TIFF**

30. **LZW patent:**
    - a) No patent
    - b) Previously patented (now expired)
    - c) Random status
    - d) Still active
    - **Answer: b) Previously patented (now expired)**

## Transform Coding

31. **Transform coding:**
    - a) Random coding
    - b) Transforms data, quantizes coefficients
    - c) No coding
    - d) Only spatial
    - **Answer: b) Transforms data, quantizes coefficients**

32. **Transform coding is:**
    - a) Lossless
    - b) Typically lossy
    - c) Random compression
    - d) No compression
    - **Answer: b) Typically lossy**

33. **Popular transform:**
    - a) Random transform
    - b) DCT (Discrete Cosine Transform)
    - c) No transform
    - d) Only FFT
    - **Answer: b) DCT (Discrete Cosine Transform)**

34. **DCT advantages:**
    - a) Random advantages
    - b) Energy compaction, decorrelation
    - c) No advantages
    - d) Only spatial
    - **Answer: b) Energy compaction, decorrelation**

35. **Energy compaction:**
    - a) Random concept
    - b) Most energy in few coefficients
    - c) No compaction
    - d) Uniform distribution
    - **Answer: b) Most energy in few coefficients**

36. **Quantization:**
    - a) Random process
    - b) Reducing precision of values
    - c) No reduction
    - d) Only encoding
    - **Answer: b) Reducing precision of values**

37. **Quantization is:**
    - a) Lossless
    - b) Lossy step
    - c) Random process
    - d) Reversible
    - **Answer: b) Lossy step**

38. **Quantization step size:**
    - a) Random size
    - b) Controls compression vs quality
    - c) No control
    - d) Fixed always
    - **Answer: b) Controls compression vs quality**

## JPEG Compression

39. **JPEG stands for:**
    - a) Just Picture Expert Group
    - b) Joint Photographic Experts Group
    - c) Random term
    - d) Java Picture Expert Group
    - **Answer: b) Joint Photographic Experts Group**

40. **JPEG is:**
    - a) Lossless
    - b) Lossy (also has lossless mode)
    - c) Random compression
    - d) No compression
    - **Answer: b) Lossy (also has lossless mode)**

41. **JPEG steps:**
    - a) Random steps
    - b) Color transform, DCT, quantization, entropy coding
    - c) No steps
    - d) Single step
    - **Answer: b) Color transform, DCT, quantization, entropy coding**

42. **JPEG color space:**
    - a) RGB
    - b) YCbCr (luminance-chrominance)
    - c) Random space
    - d) Only grayscale
    - **Answer: b) YCbCr (luminance-chrominance)**

43. **JPEG block size:**
    - a) Random size
    - b) 8×8 pixels
    - c) No blocks
    - d) 16×16
    - **Answer: b) 8×8 pixels**

44. **JPEG DCT:**
    - a) Random transform
    - b) Applied to 8×8 blocks
    - c) No transform
    - d) Full image
    - **Answer: b) Applied to 8×8 blocks**

45. **JPEG DC coefficient:**
    - a) Random coefficient
    - b) Average intensity of block
    - c) No coefficient
    - d) Only high frequency
    - **Answer: b) Average intensity of block**

46. **JPEG AC coefficients:**
    - a) Average intensity
    - b) Higher frequency components
    - c) Random coefficients
    - d) Only DC
    - **Answer: b) Higher frequency components**

47. **JPEG quality factor:**
    - a) Random factor
    - b) Controls quantization (0-100)
    - c) No control
    - d) Fixed
    - **Answer: b) Controls quantization (0-100)**

48. **JPEG artifacts:**
    - a) Random artifacts
    - b) Blocking, ringing
    - c) No artifacts
    - d) Perfect quality
    - **Answer: b) Blocking, ringing**

49. **JPEG 2000:**
    - a) Random format
    - b) Uses wavelet transform
    - c) No transform
    - d) Only DCT
    - **Answer: b) Uses wavelet transform**

50. **JPEG 2000 advantages:**
    - a) Random advantages
    - b) Better quality, scalability, ROI coding
    - c) No advantages
    - d) Worse quality
    - **Answer: b) Better quality, scalability, ROI coding**

## PNG Compression

51. **PNG stands for:**
    - a) Picture Network Graphics
    - b) Portable Network Graphics
    - c) Random term
    - d) Picture New Graphics
    - **Answer: b) Portable Network Graphics**

52. **PNG is:**
    - a) Lossy
    - b) Lossless
    - c) Random compression
    - d) No compression
    - **Answer: b) Lossless**

53. **PNG supports:**
    - a) Random features
    - b) Transparency, various bit depths
    - c) No features
    - d) Only 8-bit
    - **Answer: b) Transparency, various bit depths**

54. **PNG uses:**
    - a) Random compression
    - b) Deflate (LZ77 + Huffman)
    - c) No compression
    - d) Only DCT
    - **Answer: b) Deflate (LZ77 + Huffman)**

55. **PNG filtering:**
    - a) Random filtering
    - b) Predictive filtering before compression
    - c) No filtering
    - d) Only after
    - **Answer: b) Predictive filtering before compression**

## Video Compression

56. **Video compression:**
    - a) Random compression
    - b) Spatial + temporal redundancy removal
    - c) No compression
    - d) Only spatial
    - **Answer: b) Spatial + temporal redundancy removal**

57. **I-frame:**
    - a) Random frame
    - b) Intra-coded (complete image)
    - c) No frame
    - d) Only predicted
    - **Answer: b) Intra-coded (complete image)**

58. **P-frame:**
    - a) Random frame
    - b) Predicted from previous frames
    - c) No frame
    - d) Complete image
    - **Answer: b) Predicted from previous frames**

59. **B-frame:**
    - a) Random frame
    - b) Bidirectional prediction
    - c) No frame
    - d) Only forward
    - **Answer: b) Bidirectional prediction**

60. **Motion compensation:**
    - a) Random compensation
    - b) Exploits temporal redundancy
    - c) No compensation
    - d) Only spatial
    - **Answer: b) Exploits temporal redundancy**

61. **Motion vectors:**
    - a) Random vectors
    - b) Describe block motion
    - c) No vectors
    - d) Only spatial
    - **Answer: b) Describe block motion**

62. **H.264/AVC:**
    - a) Random standard
    - b) Video coding standard
    - c) No standard
    - d) Only audio
    - **Answer: b) Video coding standard**

63. **H.265/HEVC:**
    - a) Random standard
    - b) High Efficiency Video Coding
    - c) No standard
    - d) Older than H.264
    - **Answer: b) High Efficiency Video Coding**

## Feature Detection

64. **Feature detection:**
    - a) Random detection
    - b) Identifying distinctive image points
    - c) No detection
    - d) Only full image
    - **Answer: b) Identifying distinctive image points**

65. **Corner detection:**
    - a) Random detection
    - b) Identifies points with high gradient change
    - c) No detection
    - d) Only edges
    - **Answer: b) Identifies points with high gradient change**

66. **Harris corner detector:**
    - a) Random detector
    - b) Measures corner response function
    - c) No detector
    - d) Only edges
    - **Answer: b) Measures corner response function**

67. **SIFT stands for:**
    - a) Simple Image Feature Transform
    - b) Scale-Invariant Feature Transform
    - c) Random term
    - d) Spatial Image Feature Transform
    - **Answer: b) Scale-Invariant Feature Transform**

68. **SIFT features:**
    - a) Random features
    - b) Invariant to scale, rotation
    - c) No invariance
    - d) Only translation
    - **Answer: b) Invariant to scale, rotation**

69. **SURF stands for:**
    - a) Simple Updated Robust Features
    - b) Speeded Up Robust Features
    - c) Random term
    - d) Spatial Updated Robust Features
    - **Answer: b) Speeded Up Robust Features**

70. **ORB stands for:**
    - a) Oriented Random Bits
    - b) Oriented FAST and Rotated BRIEF
    - c) Random term
    - d) Original Rotation Bits
    - **Answer: b) Oriented FAST and Rotated BRIEF**

71. **ORB advantage:**
    - a) Random advantage
    - b) Fast, free alternative to SIFT/SURF
    - c) No advantage
    - d) Slower
    - **Answer: b) Fast, free alternative to SIFT/SURF**

## Object Recognition

72. **Object recognition:**
    - a) Random recognition
    - b) Identifying objects in images
    - c) No recognition
    - d) Only detection
    - **Answer: b) Identifying objects in images**

73. **Object detection:**
    - a) Random detection
    - b) Locating objects (bounding boxes)
    - c) No detection
    - d) Only classification
    - **Answer: b) Locating objects (bounding boxes)**

74. **Template matching:**
    - a) Random matching
    - b) Compares template with image regions
    - c) No matching
    - d) Only learning
    - **Answer: b) Compares template with image regions**

75. **Feature matching:**
    - a) Random matching
    - b) Matches features between images
    - c) No matching
    - d) Only template
    - **Answer: b) Matches features between images**

76. **Bag of Words (BoW):**
    - a) Random model
    - b) Represents image as histogram of features
    - c) No model
    - d) Only deep learning
    - **Answer: b) Represents image as histogram of features**

77. **HOG stands for:**
    - a) High Order Gradients
    - b) Histogram of Oriented Gradients
    - c) Random term
    - d) Horizontal Oriented Gradients
    - **Answer: b) Histogram of Oriented Gradients**

78. **HOG used for:**
    - a) Random purpose
    - b) Object detection (pedestrians)
    - c) No purpose
    - d) Only compression
    - **Answer: b) Object detection (pedestrians)**

## Machine Learning for Recognition

79. **SVM stands for:**
    - a) Simple Vector Machine
    - b) Support Vector Machine
    - c) Random term
    - d) Spatial Vector Machine
    - **Answer: b) Support Vector Machine**

80. **SVM is:**
    - a) Random classifier
    - b) Binary classifier (can be multi-class)
    - c) No classifier
    - d) Only regression
    - **Answer: b) Binary classifier (can be multi-class)**

81. **CNN stands for:**
    - a) Central Neural Network
    - b) Convolutional Neural Network
    - c) Random term
    - d) Connected Neural Network
    - **Answer: b) Convolutional Neural Network**

82. **CNN advantage for images:**
    - a) Random advantage
    - b) Spatial hierarchy learning
    - c) No advantage
    - d) Only fully connected
    - **Answer: b) Spatial hierarchy learning**

83. **CNN layers:**
    - a) Random layers
    - b) Convolution, pooling, fully connected
    - c) No layers
    - d) Single type
    - **Answer: b) Convolution, pooling, fully connected**

84. **Pooling layer:**
    - a) Random layer
    - b) Down-samples feature maps
    - c) No sampling
    - d) Only convolution
    - **Answer: b) Down-samples feature maps**

85. **Max pooling:**
    - a) Random pooling
    - b) Takes maximum in window
    - c) No pooling
    - d) Only average
    - **Answer: b) Takes maximum in window**

86. **Transfer learning:**
    - a) Random learning
    - b) Uses pre-trained model for new task
    - c) No learning
    - d) From scratch only
    - **Answer: b) Uses pre-trained model for new task**

87. **ImageNet:**
    - a) Random dataset
    - b) Large-scale image dataset
    - c) No dataset
    - d) Small dataset
    - **Answer: b) Large-scale image dataset**

88. **AlexNet, VGG, ResNet:**
    - a) Random names
    - b) Famous CNN architectures
    - c) No architectures
    - d) Only AlexNet
    - **Answer: b) Famous CNN architectures**

## Face Recognition

89. **Face detection:**
    - a) Random detection
    - b) Locating faces in images
    - c) No detection
    - d) Only recognition
    - **Answer: b) Locating faces in images**

90. **Face recognition:**
    - a) Random recognition
    - b) Identifying specific individuals
    - c) No recognition
    - d) Only detection
    - **Answer: b) Identifying specific individuals**
