# Chapter 04: Windowing and Clipping - MCQs

## Basic Concepts

1. **Clipping in computer graphics refers to:**
   - a) Cutting paper
   - b) Removing parts of objects outside viewing region
   - c) Copying objects
   - d) Coloring objects
   - **Answer: b) Removing parts of objects outside viewing region**

2. **A window in computer graphics is:**
   - a) Operating system window
   - b) World coordinate area selected for display
   - c) Monitor screen
   - d) Graphics card
   - **Answer: b) World coordinate area selected for display**

3. **A viewport is:**
   - a) World coordinate area
   - b) Display area where window contents are mapped
   - c) Input device
   - d) Output file
   - **Answer: b) Display area where window contents are mapped**

4. **The main purpose of clipping is to:**
   - a) Improve visual quality
   - b) Increase efficiency by not processing invisible parts
   - c) Change colors
   - d) Rotate objects
   - **Answer: b) Increase efficiency by not processing invisible parts**

5. **Clipping boundary is typically:**
   - a) Circular
   - b) Rectangular
   - c) Triangular
   - d) Hexagonal
   - **Answer: b) Rectangular**

## Point Clipping

6. **Point clipping involves:**
   - a) Rotating points
   - b) Determining if point lies inside clipping window
   - c) Scaling points
   - d) Translating points
   - **Answer: b) Determining if point lies inside clipping window**

7. **A point (x, y) is inside rectangular window [xmin, xmax] × [ymin, ymax] if:**
   - a) x > xmax
   - b) xmin ≤ x ≤ xmax AND ymin ≤ y ≤ ymax
   - c) y < ymin
   - d) x < xmin
   - **Answer: b) xmin ≤ x ≤ xmax AND ymin ≤ y ≤ ymax**

8. **Time complexity of point clipping is:**
   - a) O(1)
   - b) O(n)
   - c) O(n²)
   - d) O(log n)
   - **Answer: a) O(1)**

## Line Clipping Basics

9. **Line clipping determines:**
   - a) Line color
   - b) Which portion of line lies within clipping window
   - c) Line thickness
   - d) Line style
   - **Answer: b) Which portion of line lies within clipping window**

10. **For a line, possible clipping cases are:**
    - a) Completely inside only
    - b) Completely outside only
    - c) Completely inside, completely outside, or partially inside
    - d) No clipping needed
    - **Answer: c) Completely inside, completely outside, or partially inside**

11. **If both endpoints of a line are inside the window:**
    - a) Line is completely outside
    - b) Line is completely inside (accept)
    - c) Line must be clipped
    - d) Line is deleted
    - **Answer: b) Line is completely inside (accept)**

## Cohen-Sutherland Algorithm

12. **Cohen-Sutherland algorithm uses:**
    - a) Random selection
    - b) Region codes to efficiently clip lines
    - c) Matrix multiplication
    - d) Color codes
    - **Answer: b) Region codes to efficiently clip lines**

13. **In Cohen-Sutherland, the region code consists of:**
    - a) 2 bits
    - b) 4 bits
    - c) 8 bits
    - d) 16 bits
    - **Answer: b) 4 bits**

14. **The 4-bit region code in Cohen-Sutherland represents:**
    - a) Colors
    - b) Top, Bottom, Right, Left positions relative to window
    - c) Line thickness
    - d) Rotation angle
    - **Answer: b) Top, Bottom, Right, Left positions relative to window**

15. **Region code format in Cohen-Sutherland is:**
    - a) TBRL (Top, Bottom, Right, Left)
    - b) LRTB
    - c) RLBT
    - d) BTLR
    - **Answer: a) TBRL (Top, Bottom, Right, Left)**

16. **Region code 0000 indicates point is:**
    - a) Outside window
    - b) Inside window
    - c) On boundary
    - d) Undefined
    - **Answer: b) Inside window**

17. **If both endpoints have region code 0000:**
    - a) Line is completely outside
    - b) Line is completely inside (accept trivially)
    - c) Clipping needed
    - d) Line is invisible
    - **Answer: b) Line is completely inside (accept trivially)**

18. **If logical AND of both endpoint codes ≠ 0000:**
    - a) Line is completely inside
    - b) Line is completely outside (reject trivially)
    - c) Clipping needed
    - d) Cannot determine
    - **Answer: b) Line is completely outside (reject trivially)**

19. **If both endpoint codes are 0000 OR logical AND ≠ 0000:**
    - a) Continue to detailed clipping
    - b) Trivially accept or reject
    - c) Delete line
    - d) Rotate line
    - **Answer: b) Trivially accept or reject**

20. **Cohen-Sutherland divides space into:**
    - a) 4 regions
    - b) 8 regions
    - c) 9 regions
    - d) 16 regions
    - **Answer: c) 9 regions**

21. **In Cohen-Sutherland, if bit 3 (top bit) is 1:**
    - a) Point is below ymin
    - b) Point is above ymax
    - c) Point is left of xmin
    - d) Point is right of xmax
    - **Answer: b) Point is above ymax**

22. **In Cohen-Sutherland, if bit 0 (left bit) is 1:**
    - a) Point is left of xmin
    - b) Point is right of xmax
    - c) Point is above ymax
    - d) Point is below ymin
    - **Answer: a) Point is left of xmin**

23. **Cohen-Sutherland algorithm is:**
    - a) Very slow
    - b) Efficient for simple accept/reject cases
    - c) Not used in practice
    - d) Only for circles
    - **Answer: b) Efficient for simple accept/reject cases**

24. **The major advantage of Cohen-Sutherland is:**
    - a) Complex calculations
    - b) Fast trivial acceptance and rejection
    - c) Slow performance
    - d) Limited applicability
    - **Answer: b) Fast trivial acceptance and rejection**

## Cyrus-Beck Algorithm

25. **Cyrus-Beck algorithm is used for:**
    - a) Circle clipping
    - b) Line clipping against convex polygon
    - c) Point clipping only
    - d) Color adjustment
    - **Answer: b) Line clipping against convex polygon**

26. **Cyrus-Beck algorithm uses:**
    - a) Region codes
    - b) Parametric line representation
    - c) Slope-intercept form
    - d) Polar coordinates
    - **Answer: b) Parametric line representation**

27. **In Cyrus-Beck, line is represented as:**
    - a) y = mx + c
    - b) P(t) = P1 + t(P2 - P1), 0 ≤ t ≤ 1
    - c) ax + by + c = 0
    - d) x² + y² = r²
    - **Answer: b) P(t) = P1 + t(P2 - P1), 0 ≤ t ≤ 1**

28. **Cyrus-Beck algorithm calculates:**
    - a) Color values
    - b) Parameter values at boundary intersections
    - c) Rotation angles
    - d) Scale factors
    - **Answer: b) Parameter values at boundary intersections**

29. **Cyrus-Beck works with:**
    - a) Only rectangular windows
    - b) Any convex polygon window
    - c) Concave polygons only
    - d) Circles only
    - **Answer: b) Any convex polygon window**

30. **In Cyrus-Beck, potentially entering (PE) points have:**
    - a) Negative dot product with normal
    - b) Positive dot product with normal
    - c) Zero dot product
    - d) Undefined dot product
    - **Answer: a) Negative dot product with normal**

31. **In Cyrus-Beck, potentially leaving (PL) points have:**
    - a) Negative dot product with normal
    - b) Positive dot product with normal
    - c) Zero dot product
    - d) Undefined dot product
    - **Answer: b) Positive dot product with normal**

## Liang-Barsky Algorithm

32. **Liang-Barsky algorithm is:**
    - a) Slower than Cohen-Sutherland
    - b) Faster parametric line clipping for rectangles
    - c) Used for circles only
    - d) Not practical
    - **Answer: b) Faster parametric line clipping for rectangles**

33. **Liang-Barsky algorithm uses:**
    - a) Region codes
    - b) Parametric equations and inequalities
    - c) Trigonometric functions
    - d) Random values
    - **Answer: b) Parametric equations and inequalities**

34. **In Liang-Barsky, parameters u1 and u2 represent:**
    - a) Colors
    - b) Entry and exit points of clipped line
    - c) Rotation angles
    - d) Scale factors
    - **Answer: b) Entry and exit points of clipped line**

35. **Liang-Barsky initially sets:**
    - a) u1 = 0, u2 = 1
    - b) u1 = 1, u2 = 0
    - c) u1 = u2 = 0
    - d) u1 = u2 = 1
    - **Answer: a) u1 = 0, u2 = 1**

36. **If u1 > u2 in Liang-Barsky:**
    - a) Line is accepted
    - b) Line is completely outside (reject)
    - c) Continue processing
    - d) Rotate line
    - **Answer: b) Line is completely outside (reject)**

37. **Liang-Barsky is more efficient than Cohen-Sutherland when:**
    - a) All lines are inside
    - b) Lines require multiple clipping iterations
    - c) No lines present
    - d) Only points are clipped
    - **Answer: b) Lines require multiple clipping iterations**

## Polygon Clipping

38. **Polygon clipping produces:**
    - a) Always a single polygon
    - b) One or more polygons or nothing
    - c) Only points
    - d) Only lines
    - **Answer: b) One or more polygons or nothing**

39. **Sutherland-Hodgeman algorithm clips polygon against:**
    - a) Circular window
    - b) Each edge of rectangular window successively
    - c) All edges simultaneously
    - d) No clipping
    - **Answer: b) Each edge of rectangular window successively**

40. **Sutherland-Hodgeman algorithm processes:**
    - a) One vertex at a time
    - b) Pairs of vertices (edges) at a time
    - c) All vertices together
    - d) No vertices
    - **Answer: b) Pairs of vertices (edges) at a time**

41. **In Sutherland-Hodgeman, four cases are:**
    - a) All inside
    - b) Both inside, both outside, first inside-second outside, first outside-second inside
    - c) All outside
    - d) All on boundary
    - **Answer: b) Both inside, both outside, first inside-second outside, first outside-second inside**

42. **If both vertices are inside in Sutherland-Hodgeman:**
    - a) Discard both
    - b) Output second vertex
    - c) Output intersection
    - d) Output nothing
    - **Answer: b) Output second vertex**

43. **If first vertex is inside and second outside:**
    - a) Output second vertex
    - b) Output intersection point only
    - c) Output both
    - d) Output nothing
    - **Answer: b) Output intersection point only**

44. **If first vertex is outside and second inside:**
    - a) Output nothing
    - b) Output intersection and second vertex
    - c) Output first vertex
    - d) Discard all
    - **Answer: b) Output intersection and second vertex**

45. **If both vertices are outside in Sutherland-Hodgeman:**
    - a) Output both
    - b) Output intersection
    - c) Output nothing
    - d) Output one vertex
    - **Answer: c) Output nothing**

46. **Sutherland-Hodgeman works for:**
    - a) Concave polygons only
    - b) Convex clip regions
    - c) Curved boundaries
    - d) 3D objects only
    - **Answer: b) Convex clip regions**

47. **For concave polygon clipping:**
    - a) Sutherland-Hodgeman always works
    - b) May produce extra edges or incorrect results
    - c) No algorithm exists
    - d) Use point clipping
    - **Answer: b) May produce extra edges or incorrect results**

48. **Weiler-Atherton algorithm is used for:**
    - a) Line clipping only
    - b) Arbitrary polygon clipping (concave polygons)
    - c) Point clipping
    - d) Circle clipping
    - **Answer: b) Arbitrary polygon clipping (concave polygons)**

## Text Clipping

49. **Text clipping can be done at:**
    - a) Character level only
    - b) Character or string level
    - c) Never clipped
    - d) Word level only
    - **Answer: b) Character or string level**

50. **All-or-none string clipping:**
    - a) Clips each character
    - b) Displays string only if completely inside
    - c) Always clips strings
    - d) Never displays strings
    - **Answer: b) Displays string only if completely inside**

51. **All-or-none character clipping:**
    - a) Displays character only if completely inside
    - b) Always clips all characters
    - c) Never clips characters
    - d) Displays partial characters
    - **Answer: a) Displays character only if completely inside**

52. **Character component clipping:**
    - a) Displays complete characters only
    - b) Clips character boundaries as geometric primitives
    - c) Never clips text
    - d) Deletes all text
    - **Answer: b) Clips character boundaries as geometric primitives**

## Curve Clipping

53. **Curve clipping is more complex because:**
    - a) Curves are simpler than lines
    - b) Curves require parametric or iterative methods
    - c) Curves don't need clipping
    - d) Curves are always inside
    - **Answer: b) Curves require parametric or iterative methods**

54. **One approach to curve clipping is:**
    - a) Ignore curves
    - b) Approximate curve with line segments and clip
    - c) Don't display curves
    - d) Only display curves
    - **Answer: b) Approximate curve with line segments and clip**

55. **Circle clipping can use:**
    - a) Line clipping directly
    - b) Specialized algorithms or bound rectangle
    - c) No clipping
    - d) Point clipping only
    - **Answer: b) Specialized algorithms or bound rectangle**

## Advanced Clipping Concepts

56. **3D clipping involves:**
    - a) 2D clipping only
    - b) Clipping against 3D viewing volume
    - c) No clipping
    - d) Color clipping
    - **Answer: b) Clipping against 3D viewing volume**

57. **View frustum is:**
    - a) 2D rectangle
    - b) 3D truncated pyramid defining visible region
    - c) Circle
    - d) Point
    - **Answer: b) 3D truncated pyramid defining visible region**

58. **Clipping planes in 3D are:**
    - a) Only front and back
    - b) Near, far, left, right, top, bottom
    - c) None needed
    - d) Only left and right
    - **Answer: b) Near, far, left, right, top, bottom**

59. **Back-face culling is:**
    - a) Type of clipping
    - b) Removing polygons facing away from viewer
    - c) Adding faces
    - d) Coloring faces
    - **Answer: b) Removing polygons facing away from viewer**

60. **Scissoring is:**
    - a) Cutting paper
    - b) Fast hardware-based rectangular clipping
    - c) Slow software clipping
    - d) No clipping
    - **Answer: b) Fast hardware-based rectangular clipping**

61. **Z-clipping refers to:**
    - a) X-axis clipping
    - b) Y-axis clipping
    - c) Depth clipping in 3D
    - d) No clipping
    - **Answer: c) Depth clipping in 3D**

62. **Guard band clipping:**
    - a) Prevents all clipping
    - b) Extends clipping region to reduce calculations
    - c) Removes guard band
    - d) Adds colors
    - **Answer: b) Extends clipping region to reduce calculations**

## Window-Viewport Mapping

63. **Window-to-viewport mapping:**
    - a) Closes windows
    - b) Maps world coordinates to screen coordinates
    - c) Opens windows
    - d) Deletes viewports
    - **Answer: b) Maps world coordinates to screen coordinates**

64. **Aspect ratio is:**
    - a) Width × Height
    - b) Width / Height
    - c) Width + Height
    - d) Width - Height
    - **Answer: b) Width / Height**

65. **To maintain aspect ratio during mapping:**
    - a) Ignore ratios
    - b) Scale factors for width and height must be equal
    - c) Use different scale factors
    - d) Don't map
    - **Answer: b) Scale factors for width and height must be equal**

66. **If window aspect ratio ≠ viewport aspect ratio:**
    - a) Objects appear distorted
    - b) Objects appear normal
    - c) No display
    - d) Colors change
    - **Answer: a) Objects appear distorted**

67. **Mapping from window (xw, yw) to viewport (xv, yv) uses:**
    - a) Addition only
    - b) Scaling and translation
    - c) Rotation only
    - d) No transformation
    - **Answer: b) Scaling and translation**

68. **Viewport transformation matrix is derived from:**
    - a) Random values
    - b) Window and viewport boundaries
    - c) Color values
    - d) User input only
    - **Answer: b) Window and viewport boundaries**

69. **Multiple viewports allow:**
    - a) Single view only
    - b) Multiple views of same scene or different scenes
    - c) No views
    - d) Color adjustment only
    - **Answer: b) Multiple views of same scene or different scenes**

70. **Panning operation:**
    - a) Zooms in
    - b) Translates viewing window without changing size
    - c) Rotates view
    - d) Deletes window
    - **Answer: b) Translates viewing window without changing size**

71. **Zooming operation:**
    - a) Translates only
    - b) Changes window size (scales view)
    - c) Rotates view
    - d) Changes colors
    - **Answer: b) Changes window size (scales view)**

72. **Zoom in means:**
    - a) Enlarging window
    - b) Reducing window size (appears closer)
    - c) No change
    - d) Deleting objects
    - **Answer: b) Reducing window size (appears closer)**
