# Chapter 02: Drawing Algorithms - MCQs

## Line Drawing Basics

1. **The DDA algorithm stands for:**
   - a) Digital Differential Analyzer
   - b) Direct Digital Algorithm
   - c) Diagonal Drawing Algorithm
   - d) Dynamic Data Analysis
   - **Answer: a) Digital Differential Analyzer**

2. **The primary purpose of line drawing algorithms is to:**
   - a) Store images
   - b) Determine which pixels to illuminate to approximate a line
   - c) Compress graphics
   - d) Adjust brightness
   - **Answer: b) Determine which pixels to illuminate to approximate a line**

3. **Scan conversion is the process of:**
   - a) Scanning documents
   - b) Converting geometric primitives to raster form
   - c) Converting raster to vector
   - d) Image compression
   - **Answer: b) Converting geometric primitives to raster form**

4. **Which of these is NOT a line drawing algorithm?**
   - a) DDA
   - b) Bresenham's
   - c) Midpoint
   - d) Dijkstra's
   - **Answer: d) Dijkstra's**

## DDA Algorithm

5. **The DDA algorithm uses:**
   - a) Integer arithmetic only
   - b) Floating-point arithmetic
   - c) No arithmetic
   - d) Binary operations only
   - **Answer: b) Floating-point arithmetic**

6. **In DDA algorithm, if |dx| > |dy|, we increment:**
   - a) y by 1 each step
   - b) x by 1 each step
   - c) both x and y by 1
   - d) neither x nor y
   - **Answer: b) x by 1 each step**

7. **A disadvantage of DDA algorithm is:**
   - a) It's too fast
   - b) Requires floating-point operations and rounding
   - c) Only works for horizontal lines
   - d) Uses too little memory
   - **Answer: b) Requires floating-point operations and rounding**

8. **The DDA algorithm calculates either ∆x or ∆y based on:**
   - a) Color depth
   - b) The larger absolute value of dx or dy
   - c) Screen resolution
   - d) Refresh rate
   - **Answer: b) The larger absolute value of dx or dy**

9. **Time complexity of DDA algorithm is:**
   - a) O(1)
   - b) O(log n)
   - c) O(n)
   - d) O(n²)
   - **Answer: c) O(n)**

10. **In DDA, the slope of the line is computed as:**
    - a) dx/dy
    - b) dy/dx
    - c) (y2-y1)/(x2-x1)
    - d) (x2-x1)/(y2-y1)
    - **Answer: c) (y2-y1)/(x2-x1)**

## Bresenham's Line Algorithm

11. **Bresenham's line algorithm uses:**
    - a) Floating-point arithmetic
    - b) Integer arithmetic only
    - c) Complex numbers
    - d) Matrix operations
    - **Answer: b) Integer arithmetic only**

12. **The main advantage of Bresenham's algorithm over DDA is:**
    - a) Simpler code
    - b) Uses only integer additions and subtractions
    - c) Works only for positive slopes
    - d) Requires more memory
    - **Answer: b) Uses only integer additions and subtractions**

13. **Bresenham's algorithm is based on:**
    - a) Trigonometry
    - b) Decision parameter to choose next pixel
    - c) Random selection
    - d) Color interpolation
    - **Answer: b) Decision parameter to choose next pixel**

14. **The decision parameter in Bresenham's algorithm determines:**
    - a) Color of pixel
    - b) Brightness level
    - c) Which of two pixels is closer to the line
    - d) Line thickness
    - **Answer: c) Which of two pixels is closer to the line**

15. **Bresenham's algorithm is:**
    - a) Slower than DDA
    - b) Faster and more accurate than DDA
    - c) Less accurate than DDA
    - d) Only works for vertical lines
    - **Answer: b) Faster and more accurate than DDA**

16. **The initial decision parameter P₀ in Bresenham's algorithm is:**
    - a) 0
    - b) 2dy - dx
    - c) dx - dy
    - d) 1
    - **Answer: b) 2dy - dx**

17. **Bresenham's algorithm can be extended to:**
    - a) Lines only
    - b) Circles and ellipses
    - c) 3D objects only
    - d) Audio processing
    - **Answer: b) Circles and ellipses**

18. **In Bresenham's algorithm, if decision parameter Pk < 0:**
    - a) Choose upper pixel
    - b) Choose lower pixel
    - c) Choose both pixels
    - d) Stop the algorithm
    - **Answer: b) Choose lower pixel**

## Circle Drawing Algorithms

19. **The equation of a circle with center (h, k) and radius r is:**
    - a) (x-h)² + (y-k)² = r
    - b) (x-h)² + (y-k)² = r²
    - c) x² + y² = r
    - d) (x+h)² - (y+k)² = r²
    - **Answer: b) (x-h)² + (y-k)² = r²**

20. **Due to circle's symmetry, we only need to calculate:**
    - a) All points
    - b) Half the points
    - c) One octant (1/8) of the circle
    - d) One quadrant only
    - **Answer: c) One octant (1/8) of the circle**

21. **Bresenham's circle algorithm uses:**
    - a) Floating-point calculations
    - b) Integer arithmetic and decision parameter
    - c) Trigonometric functions
    - d) Matrix multiplication
    - **Answer: b) Integer arithmetic and decision parameter**

22. **The midpoint circle algorithm determines pixel positions by:**
    - a) Random selection
    - b) Evaluating decision parameter at midpoint
    - c) Color matching
    - d) Brightness levels
    - **Answer: b) Evaluating decision parameter at midpoint**

23. **In midpoint circle algorithm, if Pk < 0:**
    - a) Choose E pixel (x+1, y)
    - b) Choose SE pixel (x+1, y-1)
    - c) Stop algorithm
    - d) Choose same pixel
    - **Answer: a) Choose E pixel (x+1, y)**

24. **The 8-way symmetry of a circle allows us to plot:**
    - a) 2 points for each calculated point
    - b) 4 points for each calculated point
    - c) 8 points for each calculated point
    - d) 16 points for each calculated point
    - **Answer: c) 8 points for each calculated point**

25. **For a circle centered at origin, if (x, y) is on the circle, which points are also on the circle?**
    - a) (y, x), (-x, y), (-y, x)
    - b) (y, x), (-x, y), (x, -y), (-x, -y), (y, -x), (-y, x), (-y, -x)
    - c) Only (x, -y)
    - d) None of the above
    - **Answer: b) (y, x), (-x, y), (x, -y), (-x, -y), (y, -x), (-y, x), (-y, -x)**

## Ellipse Drawing

26. **An ellipse has:**
    - a) One axis of symmetry
    - b) Two axes of symmetry
    - c) Three axes of symmetry
    - d) No symmetry
    - **Answer: b) Two axes of symmetry**

27. **The standard equation of an ellipse centered at origin is:**
    - a) x²/a² + y²/b² = 1
    - b) x² + y² = r²
    - c) x/a + y/b = 1
    - d) xy = ab
    - **Answer: a) x²/a² + y²/b² = 1**

28. **In the ellipse equation x²/a² + y²/b² = 1, 'a' and 'b' represent:**
    - a) Center coordinates
    - b) Semi-major and semi-minor axes
    - c) Rotation angles
    - d) Color values
    - **Answer: b) Semi-major and semi-minor axes**

29. **The midpoint ellipse algorithm uses:**
    - a) Floating-point arithmetic
    - b) Integer decision parameters
    - c) Trigonometric tables
    - d) Random values
    - **Answer: b) Integer decision parameters**

30. **Due to ellipse symmetry, we calculate points in:**
    - a) All four quadrants
    - b) One quadrant and reflect to others
    - c) Two quadrants
    - d) Eight octants
    - **Answer: b) One quadrant and reflect to others**

31. **The ellipse midpoint algorithm divides the ellipse into:**
    - a) Two regions based on slope
    - b) Four equal parts
    - c) Eight equal parts
    - d) No divisions
    - **Answer: a) Two regions based on slope**

32. **Region 1 of ellipse algorithm continues while:**
    - a) 2b²x < 2a²y
    - b) x < y
    - c) slope > 1
    - d) Always continues
    - **Answer: a) 2b²x < 2a²y**

## Polynomial and Parametric Curves

33. **A parametric representation of a line is given by:**
    - a) y = mx + c
    - b) x = x₁ + t(x₂-x₁), y = y₁ + t(y₂-y₁)
    - c) ax + by + c = 0
    - d) x² + y² = r²
    - **Answer: b) x = x₁ + t(x₂-x₁), y = y₁ + t(y₂-y₁)**

34. **In parametric equations, parameter 't' typically ranges from:**
    - a) -∞ to +∞
    - b) 0 to 1
    - c) 1 to 10
    - d) 0 to 360
    - **Answer: b) 0 to 1**

35. **Parametric equations are useful for:**
    - a) Simple lines only
    - b) Complex curves and animations
    - c) Text rendering only
    - d) Audio processing
    - **Answer: b) Complex curves and animations**

## Polygon Filling

36. **Scan-line polygon fill algorithm works by:**
    - a) Filling randomly
    - b) Filling line by line using intersection points
    - c) Filling from center outward
    - d) Not filling at all
    - **Answer: b) Filling line by line using intersection points**

37. **Boundary fill algorithm requires:**
    - a) No starting point
    - b) A seed point inside the region
    - c) Complete color map
    - d) No boundary
    - **Answer: b) A seed point inside the region**

38. **Flood fill algorithm is used when:**
    - a) Boundary is not well-defined
    - b) Interior needs to be replaced
    - c) Both boundary and interior color need replacement
    - d) No filling is needed
    - **Answer: c) Both boundary and interior color need replacement**

39. **4-connected approach in fill algorithms considers:**
    - a) 4 diagonal neighbors
    - b) 4 orthogonal neighbors (up, down, left, right)
    - c) 8 neighbors
    - d) 2 neighbors
    - **Answer: b) 4 orthogonal neighbors (up, down, left, right)**

40. **8-connected approach in fill algorithms considers:**
    - a) 4 neighbors
    - b) 8 neighbors including diagonals
    - c) 16 neighbors
    - d) 2 neighbors
    - **Answer: b) 8 neighbors including diagonals**

41. **Scan-line fill algorithm uses:**
    - a) Recursive approach
    - b) Edge table and active edge table
    - c) Random filling
    - d) Color interpolation only
    - **Answer: b) Edge table and active edge table**

42. **The parity check method in polygon filling:**
    - a) Checks if number of intersections is odd or even
    - b) Checks color parity
    - c) Verifies symmetry
    - d) Counts vertices
    - **Answer: a) Checks if number of intersections is odd or even**

## Pattern Filling

43. **Pattern filling involves:**
    - a) Solid color only
    - b) Repeating a pattern or texture
    - c) Random colors
    - d) Gradients only
    - **Answer: b) Repeating a pattern or texture**

44. **Tiling in pattern fill means:**
    - a) Breaking the pattern
    - b) Repeating pattern to cover area
    - c) Rotating the pattern
    - d) Inverting colors
    - **Answer: b) Repeating pattern to cover area**

## Thick Lines and Line Styles

45. **To draw thick lines, we can:**
    - a) Draw multiple parallel thin lines
    - b) Use only one algorithm
    - c) Cannot draw thick lines
    - d) Change monitor settings
    - **Answer: a) Draw multiple parallel thin lines**

46. **Dashed lines are created by:**
    - a) Drawing continuous lines
    - b) Drawing segments with gaps
    - c) Changing colors only
    - d) Using different algorithms
    - **Answer: b) Drawing segments with gaps**

47. **A pen or brush attribute in graphics affects:**
    - a) Line thickness and style
    - b) Screen resolution
    - c) Refresh rate
    - d) Color depth only
    - **Answer: a) Line thickness and style**

## Antialiasing in Line Drawing

48. **Antialiasing in line drawing:**
    - a) Makes lines thicker
    - b) Reduces jagged edges by adjusting pixel intensities
    - c) Changes line color
    - d) Increases drawing speed
    - **Answer: b) Reduces jagged edges by adjusting pixel intensities**

49. **Jaggies or staircase effect occurs due to:**
    - a) High resolution
    - b) Discrete pixel positions
    - c) Bright colors
    - d) Fast refresh rate
    - **Answer: b) Discrete pixel positions**

50. **Supersampling is an antialiasing technique that:**
    - a) Reduces sample rate
    - b) Renders at higher resolution and downsamples
    - c) Uses single pixel sampling
    - d) Ignores aliasing
    - **Answer: b) Renders at higher resolution and downsamples**

## Advanced Concepts

51. **The Wu's line algorithm provides:**
    - a) Thicker lines
    - b) Antialiased lines with intensity adjustment
    - c) Colored lines only
    - d) Faster aliased lines
    - **Answer: b) Antialiased lines with intensity adjustment**

52. **Gupta-Sproull algorithm is used for:**
    - a) Circle drawing
    - b) Antialiased line drawing
    - c) Polygon filling
    - d) Text rendering
    - **Answer: b) Antialiased line drawing**

53. **Which algorithm is most efficient for drawing multiple circles with same radius?**
    - a) Drawing each separately
    - b) Midpoint circle with precomputed values
    - c) Using trigonometric functions each time
    - d) Random approach
    - **Answer: b) Midpoint circle with precomputed values**

54. **The incremental method in drawing algorithms:**
    - a) Recalculates all values each step
    - b) Uses previous step's results for next step
    - c) Skips calculations
    - d) Uses random values
    - **Answer: b) Uses previous step's results for next step**

55. **Recursive subdivision is used in:**
    - a) Line drawing only
    - b) Curve approximation and rendering
    - c) Color adjustment
    - d) Screen refresh
    - **Answer: b) Curve approximation and rendering**

56. **The advantage of integer-based algorithms is:**
    - a) More accurate results
    - b) Faster execution and no rounding errors
    - c) Better colors
    - d) Higher resolution
    - **Answer: b) Faster execution and no rounding errors**

57. **Coherence in scan conversion means:**
    - a) Random pixel values
    - b) Adjacent pixels have similar properties
    - c) Different colors
    - d) No relationship
    - **Answer: b) Adjacent pixels have similar properties**

58. **Edge coherence is used in:**
    - a) Isolated pixel operations
    - b) Scan-line algorithms for efficiency
    - c) Audio processing
    - d) Text editing
    - **Answer: b) Scan-line algorithms for efficiency**

59. **The winding number algorithm determines:**
    - a) Line slope
    - b) Whether point is inside polygon
    - c) Circle radius
    - d) Color value
    - **Answer: b) Whether point is inside polygon**

60. **Rasterization is the process of:**
    - a) Converting vector graphics to raster
    - b) Compressing images
    - c) Editing text
    - d) Playing audio
    - **Answer: a) Converting vector graphics to raster**
