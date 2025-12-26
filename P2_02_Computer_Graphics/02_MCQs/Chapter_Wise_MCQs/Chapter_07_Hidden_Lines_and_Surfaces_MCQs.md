# Chapter 07: Hidden Lines and Surfaces - MCQs

## Basic Concepts

1. **Hidden surface removal is necessary because:**
   - a) All surfaces should be visible
   - b) Occluded surfaces should not be displayed for realism
   - c) To increase processing time
   - d) Colors need adjustment
   - **Answer: b) Occluded surfaces should not be displayed for realism**

2. **Visible surface determination is also called:**
   - a) Color determination
   - b) Hidden surface removal
   - c) Texture mapping
   - d) Resolution scaling
   - **Answer: b) Hidden surface removal**

3. **Hidden line removal applies to:**
   - a) Solid shaded objects
   - b) Wireframe models
   - c) Textures only
   - d) Colors only
   - **Answer: b) Wireframe models**

4. **Hidden surface removal algorithms work in:**
   - a) 2D space only
   - b) Object space or image space
   - c) Color space only
   - d) No specific space
   - **Answer: b) Object space or image space**

5. **Object space algorithms:**
   - a) Work on pixels
   - b) Compare objects/polygons with each other
   - c) Don't remove hidden surfaces
   - d) Only work in 2D
   - **Answer: b) Compare objects/polygons with each other**

6. **Image space algorithms:**
   - a) Compare objects directly
   - b) Work at pixel level on projected image
   - c) Don't use pixels
   - d) Are never used
   - **Answer: b) Work at pixel level on projected image**

7. **Depth complexity refers to:**
   - a) Object size
   - b) Number of surfaces that can potentially be visible at a pixel
   - c) Color depth
   - d) Screen resolution
   - **Answer: b) Number of surfaces that can potentially be visible at a pixel**

## Back-Face Culling

8. **Back-face culling removes:**
   - a) Front-facing polygons
   - b) Polygons facing away from viewer
   - c) All polygons
   - d) Visible polygons
   - **Answer: b) Polygons facing away from viewer**

9. **Back-face culling uses:**
   - a) Random selection
   - b) Dot product of surface normal and viewing direction
   - c) Color comparison
   - d) Size comparison
   - **Answer: b) Dot product of surface normal and viewing direction**

10. **For back-face culling, if N · V < 0 (where N is normal, V is view direction):**
    - a) Surface is back-facing (cull it)
    - b) Surface is front-facing
    - c) Surface is invisible
    - d) Cannot determine
    - **Answer: a) Surface is back-facing (cull it)**

11. **Back-face culling alone is sufficient for:**
    - a) All objects
    - b) Single convex objects
    - c) Concave objects
    - d) Overlapping objects
    - **Answer: b) Single convex objects**

12. **Back-face culling typically eliminates approximately:**
    - a) 10% of polygons
    - b) 50% of polygons
    - c) 90% of polygons
    - d) 0% of polygons
    - **Answer: b) 50% of polygons**

## Depth Buffer (Z-Buffer) Algorithm

13. **Z-buffer algorithm is an:**
    - a) Object space algorithm
    - b) Image space algorithm
    - c) Color space algorithm
    - d) Time space algorithm
    - **Answer: b) Image space algorithm**

14. **Z-buffer algorithm maintains:**
    - a) Only color buffer
    - b) Frame buffer and depth buffer
    - c) No buffers
    - d) Single buffer
    - **Answer: b) Frame buffer and depth buffer**

15. **Z-buffer stores:**
    - a) Colors
    - b) Depth (z-coordinate) of closest surface at each pixel
    - c) Normals
    - d) Textures
    - **Answer: b) Depth (z-coordinate) of closest surface at each pixel**

16. **Z-buffer is initialized to:**
    - a) 0
    - b) Maximum depth (far plane)
    - c) Random values
    - d) -1
    - **Answer: b) Maximum depth (far plane)**

17. **Frame buffer is initialized to:**
    - a) Random colors
    - b) Background color
    - c) White
    - d) No initialization
    - **Answer: b) Background color**

18. **In Z-buffer algorithm, for each pixel, if new depth < stored depth:**
    - a) Ignore new surface
    - b) Update depth and color (new surface is closer)
    - c) Delete pixel
    - d) Error occurs
    - **Answer: b) Update depth and color (new surface is closer)**

19. **Advantages of Z-buffer algorithm:**
    - a) High memory usage
    - b) Simple, handles any surface type
    - c) Very slow
    - d) Complex implementation
    - **Answer: b) Simple, handles any surface type**

20. **Disadvantages of Z-buffer algorithm:**
    - a) Too simple
    - b) Requires large memory for depth buffer
    - c) Too fast
    - d) No disadvantages
    - **Answer: b) Requires large memory for depth buffer**

21. **Z-buffer memory requirement for W×H resolution is:**
    - a) W bytes
    - b) H bytes
    - c) W×H depth values
    - d) W+H bytes
    - **Answer: c) W×H depth values**

22. **Z-buffer algorithm processes polygons in:**
    - a) Sorted order only
    - b) Any order
    - c) Back-to-front only
    - d) Front-to-back only
    - **Answer: b) Any order**

23. **Z-fighting occurs when:**
    - a) Objects are far apart
    - b) Two surfaces have nearly same depth
    - c) Objects are different colors
    - d) Buffers are empty
    - **Answer: b) Two surfaces have nearly same depth**

## Painter's Algorithm

24. **Painter's algorithm is also called:**
    - a) Depth sort algorithm
    - b) Z-buffer algorithm
    - c) Ray tracing
    - d) Scan line algorithm
    - **Answer: a) Depth sort algorithm**

25. **Painter's algorithm works by:**
    - a) Random painting
    - b) Sorting polygons by depth and rendering back-to-front
    - c) Not rendering anything
    - d) Only rendering front polygons
    - **Answer: b) Sorting polygons by depth and rendering back-to-front**

26. **Painter's algorithm is named after:**
    - a) A specific person
    - b) Painter's technique of painting background first
    - c) Paint software
    - d) Color theory
    - **Answer: b) Painter's technique of painting background first**

27. **Main problem with painter's algorithm is:**
    - a) Too fast
    - b) Cyclic overlaps cannot be handled simply
    - c) Uses too little memory
    - d) Too simple
    - **Answer: b) Cyclic overlaps cannot be handled simply**

28. **Cyclic overlap means:**
    - a) No overlaps
    - b) A overlaps B, B overlaps C, C overlaps A
    - c) Simple ordering exists
    - d) One polygon only
    - **Answer: b) A overlaps B, B overlaps C, C overlaps A**

29. **For painter's algorithm, sorting is based on:**
    - a) Color
    - b) Depth (z-coordinate)
    - c) Size
    - d) Shape
    - **Answer: b) Depth (z-coordinate)**

30. **Painter's algorithm is an:**
    - a) Image space algorithm
    - b) Object space algorithm
    - c) Hybrid algorithm
    - d) No specific type
    - **Answer: b) Object space algorithm**

31. **To handle cyclic overlaps, painter's algorithm may:**
    - a) Give up
    - b) Split polygons
    - c) Ignore them
    - d) Delete polygons
    - **Answer: b) Split polygons**

## Scan-Line Algorithm

32. **Scan-line algorithm processes:**
    - a) Entire image at once
    - b) One scan line at a time
    - c) Random pixels
    - d) No pixels
    - **Answer: b) One scan line at a time**

33. **Scan-line algorithm maintains:**
    - a) No data structures
    - b) Active edge table and active polygon list
    - c) Only colors
    - d) Single value
    - **Answer: b) Active edge table and active polygon list**

34. **Scan-line algorithm determines visibility:**
    - a) For entire image first
    - b) Along each scan line using depth
    - c) Randomly
    - d) Never determines visibility
    - **Answer: b) Along each scan line using depth**

35. **Advantage of scan-line algorithm:**
    - a) Very simple
    - b) Memory efficient, processes line by line
    - c) Very slow
    - d) No advantages
    - **Answer: b) Memory efficient, processes line by line**

36. **Scan-line algorithm is:**
    - a) Pure object space
    - b) Pure image space
    - c) Hybrid (uses both object and image space concepts)
    - d) Neither
    - **Answer: c) Hybrid (uses both object and image space concepts)**

## BSP Tree Algorithm

37. **BSP stands for:**
    - a) Binary Search Process
    - b) Binary Space Partitioning
    - c) Broad Space Processing
    - d) Basic Surface Processing
    - **Answer: b) Binary Space Partitioning**

38. **BSP tree divides space using:**
    - a) Random planes
    - b) Splitting planes (usually polygon planes)
    - c) No divisions
    - d) Color boundaries
    - **Answer: b) Splitting planes (usually polygon planes)**

39. **BSP tree is built:**
    - a) At rendering time
    - b) Once as preprocessing step
    - c) Never built
    - d) Every frame
    - **Answer: b) Once as preprocessing step**

40. **Rendering with BSP tree involves:**
    - a) Random traversal
    - b) Traversing tree in specific order based on viewpoint
    - c) No traversal
    - d) Traversing twice
    - **Answer: b) Traversing tree in specific order based on viewpoint**

41. **BSP tree handles:**
    - a) Simple scenes only
    - b) Complex scenes with arbitrary viewpoints
    - c) 2D only
    - d) No scenes
    - **Answer: b) Complex scenes with arbitrary viewpoints**

42. **For viewpoint in front of BSP node's plane:**
    - a) Render back first, then front
    - b) Render front first, then back
    - c) Render neither
    - d) Render both together
    - **Answer: a) Render back first, then front**

43. **BSP tree may require:**
    - a) No polygon splitting
    - b) Splitting polygons during tree construction
    - c) Deleting polygons
    - d) Rotating polygons
    - **Answer: b) Splitting polygons during tree construction**

44. **BSP tree is useful for:**
    - a) Static scenes
    - b) Both static and dynamic viewpoints in static scenes
    - c) Dynamic objects only
    - d) No practical use
    - **Answer: b) Both static and dynamic viewpoints in static scenes**

## Area Subdivision

45. **Area subdivision (Warnock's algorithm) works by:**
    - a) Processing entire screen at once
    - b) Recursively subdividing screen area
    - c) Not subdividing
    - d) Random processing
    - **Answer: b) Recursively subdividing screen area**

46. **Area subdivision continues until:**
    - a) Forever
    - b) Area is simple enough to resolve visibility
    - c) First subdivision
    - d) Never stops
    - **Answer: b) Area is simple enough to resolve visibility**

47. **Area subdivision is an:**
    - a) Object space algorithm
    - b) Image space algorithm
    - c) Hybrid algorithm
    - d) No specific type
    - **Answer: b) Image space algorithm**

48. **Area subdivision typically divides area into:**
    - a) 2 parts
    - b) 4 quadrants
    - c) 8 parts
    - d) 3 parts
    - **Answer: b) 4 quadrants**

49. **Base cases for area subdivision include:**
    - a) Only one case
    - b) Empty, single surface, simple visibility determination
    - c) No base cases
    - d) Infinite cases
    - **Answer: b) Empty, single surface, simple visibility determination**

## Ray Casting

50. **Ray casting involves:**
    - a) Random rays
    - b) Shooting rays from viewpoint through pixels
    - c) No rays
    - d) Circular rays
    - **Answer: b) Shooting rays from viewpoint through pixels**

51. **Ray casting determines:**
    - a) Random colors
    - b) First surface intersected by ray
    - c) All surfaces
    - d) No surfaces
    - **Answer: b) First surface intersected by ray**

52. **Ray casting is used in:**
    - a) Simple 2D graphics
    - b) Ray tracing and volume rendering
    - c) Text editing
    - d) Audio processing
    - **Answer: b) Ray tracing and volume rendering**

53. **For each pixel, ray casting:**
    - a) Shoots no rays
    - b) Shoots at least one ray
    - c) Shoots infinite rays
    - d) Shoots negative rays
    - **Answer: b) Shoots at least one ray**

54. **Ray-object intersection requires:**
    - a) No computation
    - b) Solving geometric equations
    - c) Random guessing
    - d) Color matching
    - **Answer: b) Solving geometric equations**

## Ray Tracing

55. **Ray tracing extends ray casting with:**
    - a) Nothing
    - b) Reflection, refraction, shadows
    - c) Less features
    - d) Only colors
    - **Answer: b) Reflection, refraction, shadows**

56. **Ray tracing can produce:**
    - a) Simple images only
    - b) Highly realistic images with global illumination effects
    - c) No images
    - d) Text only
    - **Answer: b) Highly realistic images with global illumination effects**

57. **Primary rays in ray tracing:**
    - a) Are not important
    - b) Go from eye through pixels to scene
    - c) Start at objects
    - d) Don't exist
    - **Answer: b) Go from eye through pixels to scene**

58. **Secondary rays in ray tracing include:**
    - a) No rays
    - b) Reflected, refracted, shadow rays
    - c) Only primary rays
    - d) Random rays
    - **Answer: b) Reflected, refracted, shadow rays**

59. **Shadow rays are cast:**
    - a) Randomly
    - b) From intersection point toward light sources
    - c) Away from lights
    - d) Nowhere
    - **Answer: b) From intersection point toward light sources**

60. **If shadow ray hits object before reaching light:**
    - a) Point is fully lit
    - b) Point is in shadow
    - c) Point is deleted
    - d) Cannot determine
    - **Answer: b) Point is in shadow**

61. **Ray tracing is computationally:**
    - a) Very fast
    - b) Expensive/slow
    - c) No computation needed
    - d) Instant
    - **Answer: b) Expensive/slow**

62. **Ray tracing is typically used for:**
    - a) Real-time games
    - b) Offline rendering and high-quality images
    - c) Simple wireframes
    - d) Text display
    - **Answer: b) Offline rendering and high-quality images**

63. **Modern real-time ray tracing is possible due to:**
    - a) Slower computers
    - b) Powerful GPUs and hardware acceleration
    - c) Less detailed scenes
    - d) Magic
    - **Answer: b) Powerful GPUs and hardware acceleration**

## Depth Sorting and Priority

64. **Depth sorting aims to:**
    - a) Random order
    - b) Order polygons by depth for rendering
    - c) No ordering
    - d) Sort by color
    - **Answer: b) Order polygons by depth for rendering**

65. **Newell's algorithm is used for:**
    - a) Deleting polygons
    - b) Resolving depth order ambiguities
    - c) Adding colors
    - d) Rotating objects
    - **Answer: b) Resolving depth order ambiguities**

66. **Depth sorting tests include:**
    - a) Only one test
    - b) Multiple tests (extent, plane equations, etc.)
    - c) No tests
    - d) Color tests only
    - **Answer: b) Multiple tests (extent, plane equations, etc.)**

## Comparison of Algorithms

67. **Z-buffer is best for:**
    - a) Wireframes only
    - b) Hardware implementation and simple scenes
    - c) Complex theoretical analysis
    - d) Nothing
    - **Answer: b) Hardware implementation and simple scenes**

68. **BSP trees are best for:**
    - a) Dynamic scenes
    - b) Static scenes with moving viewpoint
    - c) No scenes
    - d) 2D only
    - **Answer: b) Static scenes with moving viewpoint**

69. **Ray tracing is best for:**
    - a) Real-time low-quality
    - b) High-quality offline rendering
    - c) Simple 2D graphics
    - d) Text rendering
    - **Answer: b) High-quality offline rendering**

70. **Painter's algorithm is simplest but fails with:**
    - a) Simple scenes
    - b) Cyclic overlaps
    - c) All scenes
    - d) No scenes
    - **Answer: b) Cyclic overlaps**

## Transparency and Blending

71. **For transparent objects, hidden surface removal must:**
    - a) Remove all transparent surfaces
    - b) Blend colors of multiple surfaces
    - c) Show only opaque surfaces
    - d) Ignore transparency
    - **Answer: b) Blend colors of multiple surfaces**

72. **Alpha blending uses:**
    - a) Only RGB
    - b) RGBA with alpha channel for transparency
    - c) Grayscale
    - d) No channels
    - **Answer: b) RGBA with alpha channel for transparency**

73. **For correct transparency, objects should be rendered:**
    - a) Front-to-back
    - b) Back-to-front
    - c) Random order
    - d) Not rendered
    - **Answer: b) Back-to-front**

74. **Alpha value of 0 means:**
    - a) Fully opaque
    - b) Fully transparent
    - c) Semi-transparent
    - d) Invisible color
    - **Answer: b) Fully transparent**

75. **Alpha value of 1 means:**
    - a) Fully transparent
    - b) Fully opaque
    - c) Semi-transparent
    - d) No color
    - **Answer: b) Fully opaque**

## Advanced Concepts

76. **Occlusion culling:**
    - a) Adds objects
    - b) Removes objects blocked by other objects
    - c) Colors objects
    - d) Scales objects
    - **Answer: b) Removes objects blocked by other objects**

77. **Portal rendering:**
    - a) Renders everything
    - b) Uses portals/openings to determine visible areas
    - c) Renders nothing
    - d) Only for 2D
    - **Answer: b) Uses portals/openings to determine visible areas**

78. **Hierarchical Z-buffer:**
    - a) Single Z-buffer
    - b) Multi-resolution Z-buffer for faster culling
    - c) No Z-buffer
    - d) Inverted Z-buffer
    - **Answer: b) Multi-resolution Z-buffer for faster culling**

79. **Early Z-test (depth test):**
    - a) Tests after shading
    - b) Tests before shading to reject hidden fragments
    - c) No testing
    - d) Tests randomly
    - **Answer: b) Tests before shading to reject hidden fragments**

80. **Deferred shading:**
    - a) Shades all fragments
    - b) Determines visibility first, then shades only visible fragments
    - c) Never shades
    - d) Random shading
    - **Answer: b) Determines visibility first, then shades only visible fragments**

81. **Z-prepass:**
    - a) Skips depth test
    - b) First pass to fill Z-buffer, second pass to shade
    - c) Single pass only
    - d) No passes
    - **Answer: b) First pass to fill Z-buffer, second pass to shade**

82. **Depth peeling:**
    - a) Removes depth buffer
    - b) Renders layers of surfaces for transparency
    - c) Adds depth
    - d) No effect
    - **Answer: b) Renders layers of surfaces for transparency**

83. **Order-independent transparency (OIT):**
    - a) Requires sorting
    - b) Handles transparency without sorting
    - c) Cannot handle transparency
    - d) Only for opaque objects
    - **Answer: b) Handles transparency without sorting**

84. **Visibility in curved surfaces:**
    - a) Same as polygons
    - b) More complex, may require subdivision
    - c) Impossible
    - d) Always visible
    - **Answer: b) More complex, may require subdivision**

85. **Hardware Z-buffer is implemented in:**
    - a) Software only
    - b) GPU hardware for speed
    - c) CPU only
    - d) Not implemented
    - **Answer: b) GPU hardware for speed**

86. **Screen-space ambient occlusion (SSAO):**
    - a) Removes all shadows
    - b) Approximates ambient occlusion in screen space
    - c) Brightens everything
    - d) No effect
    - **Answer: b) Approximates ambient occlusion in screen space**

87. **Hidden surface removal in CAD typically uses:**
    - a) Ray tracing only
    - b) Various algorithms depending on needs (Z-buffer, BSP, etc.)
    - c) No removal
    - d) Random algorithms
    - **Answer: b) Various algorithms depending on needs (Z-buffer, BSP, etc.)**

88. **Silhouette edges:**
    - a) Interior edges
    - b) Edges on boundary between front and back faces
    - c) All edges
    - d) No edges
    - **Answer: b) Edges on boundary between front and back faces**

89. **For non-photorealistic rendering (NPR), visible surfaces:**
    - a) Are treated identically to realistic rendering
    - b) May be stylized with outlines and special shading
    - c) Are ignored
    - d) Are always textured
    - **Answer: b) May be stylized with outlines and special shading**

90. **The general problem of hidden surface removal is:**
    - a) Trivial
    - b) Fundamental to realistic 3D graphics
    - c) Not important
    - d) Solved completely without trade-offs
    - **Answer: b) Fundamental to realistic 3D graphics**
