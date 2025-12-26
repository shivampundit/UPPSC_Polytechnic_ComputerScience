# Chapter 06: Curves and Surfaces - MCQs

## Basic Curve Concepts

1. **Parametric curves are defined using:**
   - a) y = f(x) only
   - b) Parameter t: x = f(t), y = g(t)
   - c) Random values
   - d) No parameters
   - **Answer: b) Parameter t: x = f(t), y = g(t)**

2. **The parameter t in parametric curves typically ranges from:**
   - a) -∞ to +∞
   - b) 0 to 1
   - c) 1 to 100
   - d) -1 to 0
   - **Answer: b) 0 to 1**

3. **Advantages of parametric representation include:**
   - a) Limited to simple curves
   - b) Can represent vertical lines and complex curves easily
   - c) More difficult than implicit form
   - d) No advantages
   - **Answer: b) Can represent vertical lines and complex curves easily**

4. **A spline is:**
   - a) Straight line only
   - b) Piecewise polynomial curve
   - c) Circle
   - d) Random curve
   - **Answer: b) Piecewise polynomial curve**

5. **Control points in curve design:**
   - a) Have no effect
   - b) Influence or determine curve shape
   - c) Only affect color
   - d) Are not used
   - **Answer: b) Influence or determine curve shape**

## Polynomial Curves

6. **A cubic polynomial has degree:**
   - a) 1
   - b) 2
   - c) 3
   - d) 4
   - **Answer: c) 3**

7. **Higher degree polynomials:**
   - a) Give less control
   - b) May cause unwanted oscillations
   - c) Are always better
   - d) Are not used
   - **Answer: b) May cause unwanted oscillations**

8. **Cubic curves are popular because they:**
   - a) Are too simple
   - b) Provide good control with reasonable complexity
   - c) Cannot form curves
   - d) Are outdated
   - **Answer: b) Provide good control with reasonable complexity**

9. **A cubic polynomial curve segment requires:**
   - a) 1 coefficient
   - b) 2 coefficients
   - c) 3 coefficients
   - d) 4 coefficients per dimension
   - **Answer: d) 4 coefficients per dimension**

## Interpolation vs Approximation

10. **Interpolating curves:**
    - a) Don't pass through control points
    - b) Pass through all control points
    - c) Ignore control points
    - d) Are not real curves
    - **Answer: b) Pass through all control points**

11. **Approximating curves:**
    - a) Pass through all control points
    - b) Pass near but not necessarily through control points
    - c) Ignore control points
    - d) Are straight lines
    - **Answer: b) Pass near but not necessarily through control points**

12. **An advantage of approximating curves is:**
    - a) Always more accurate
    - b) Better control of overall shape without oscillations
    - c) Always worse than interpolation
    - d) No advantages
    - **Answer: b) Better control of overall shape without oscillations**

## Hermite Curves

13. **Hermite curves are defined by:**
    - a) Only positions
    - b) Positions and tangent vectors at endpoints
    - c) Random points
    - d) Center point only
    - **Answer: b) Positions and tangent vectors at endpoints**

14. **A cubic Hermite curve requires:**
    - a) 1 point
    - b) 2 points only
    - c) 2 points and 2 tangent vectors
    - d) 10 points
    - **Answer: c) 2 points and 2 tangent vectors**

15. **Hermite basis functions are:**
    - a) Linear
    - b) Cubic polynomials
    - c) Exponential
    - d) Logarithmic
    - **Answer: b) Cubic polynomials**

16. **Hermite curves provide:**
    - a) No control
    - b) Local control through tangents
    - c) Global control only
    - d) Random curves
    - **Answer: b) Local control through tangents**

## Bezier Curves

17. **Bezier curves were developed by:**
    - a) Pierre Bézier
    - b) Isaac Newton
    - c) Albert Einstein
    - d) Alan Turing
    - **Answer: a) Pierre Bézier**

18. **Bezier curves are defined using:**
    - a) Only 2 points
    - b) Control points and Bernstein polynomials
    - c) Random values
    - d) No points
    - **Answer: b) Control points and Bernstein polynomials**

19. **A cubic Bezier curve uses:**
    - a) 2 control points
    - b) 3 control points
    - c) 4 control points
    - d) 10 control points
    - **Answer: c) 4 control points**

20. **Bezier curves always:**
    - a) Pass through all control points
    - b) Pass through first and last control points
    - c) Pass through no control points
    - d) Are straight lines
    - **Answer: b) Pass through first and last control points**

21. **Interior control points of Bezier curves:**
    - a) Lie on the curve
    - b) Influence curve shape but curve doesn't pass through them
    - c) Have no effect
    - d) Define straight lines
    - **Answer: b) Influence curve shape but curve doesn't pass through them**

22. **Bezier curves lie within:**
    - a) Nowhere specific
    - b) Convex hull of control points
    - c) Outside control points
    - d) Random region
    - **Answer: b) Convex hull of control points**

23. **Bernstein polynomials satisfy:**
    - a) No properties
    - b) Partition of unity (sum to 1)
    - c) Sum to 0
    - d) Are negative
    - **Answer: b) Partition of unity (sum to 1)**

24. **The degree of a Bezier curve with n+1 control points is:**
    - a) n+1
    - b) n
    - c) n-1
    - d) 2n
    - **Answer: b) n**

25. **Quadratic Bezier curves use:**
    - a) 2 control points
    - b) 3 control points
    - c) 4 control points
    - d) 5 control points
    - **Answer: b) 3 control points**

26. **Linear Bezier curve is simply:**
    - a) Curved line
    - b) Straight line between two points
    - c) Circle
    - d) Ellipse
    - **Answer: b) Straight line between two points**

27. **De Casteljau's algorithm is used for:**
    - a) Deleting curves
    - b) Evaluating and subdividing Bezier curves
    - c) Coloring curves
    - d) No practical use
    - **Answer: b) Evaluating and subdividing Bezier curves**

28. **Bezier curve continuity at junction of segments:**
    - a) Is automatic
    - b) Requires careful control point placement
    - c) Is impossible
    - d) Is not important
    - **Answer: b) Requires careful control point placement**

## B-Splines

29. **B-Spline stands for:**
    - a) Basic Spline or Basis Spline
    - b) Big Spline
    - c) Binary Spline
    - d) Boolean Spline
    - **Answer: a) Basic Spline or Basis Spline**

30. **B-Splines provide:**
    - a) Global control only
    - b) Local control (moving one control point affects only nearby curve)
    - c) No control
    - d) Random control
    - **Answer: b) Local control (moving one control point affects only nearby curve)**

31. **Compared to Bezier curves, B-Splines:**
    - a) Have less flexibility
    - b) Offer better local control
    - c) Are simpler
    - d) Are not useful
    - **Answer: b) Offer better local control**

32. **B-Spline basis functions are:**
    - a) Global
    - b) Local and have limited support
    - c) Undefined
    - d) Random
    - **Answer: b) Local and have limited support**

33. **A knot vector in B-Splines:**
    - a) Is not needed
    - b) Defines parameter values for basis functions
    - c) Is always uniform
    - d) Is a physical knot
    - **Answer: b) Defines parameter values for basis functions**

34. **Uniform B-Splines have:**
    - a) Random knot spacing
    - b) Equally spaced knots
    - c) No knots
    - d) One knot only
    - **Answer: b) Equally spaced knots**

35. **Non-uniform B-Splines have:**
    - a) Equal knot spacing
    - b) Unequal knot spacing
    - c) No knots
    - d) Infinite knots
    - **Answer: b) Unequal knot spacing**

36. **Open uniform B-Splines:**
    - a) Never touch control points
    - b) Pass through first and last control points
    - c) Are closed curves
    - d) Have no endpoints
    - **Answer: b) Pass through first and last control points**

37. **The order k of a B-Spline determines:**
    - a) Number of control points
    - b) Degree (k-1) and continuity
    - c) Color
    - d) Nothing
    - **Answer: b) Degree (k-1) and continuity**

38. **Cubic B-Splines have:**
    - a) C⁰ continuity
    - b) C¹ continuity
    - c) C² continuity
    - d) No continuity
    - **Answer: c) C² continuity**

## NURBS

39. **NURBS stands for:**
    - a) Non-Uniform Rational B-Splines
    - b) New Universal Rendering Basic System
    - c) Numeric Uniform Rational Basis
    - d) Normal Universal Rendering Basis Splines
    - **Answer: a) Non-Uniform Rational B-Splines**

40. **NURBS add to B-Splines:**
    - a) Nothing new
    - b) Weights to control points for more flexibility
    - c) More complexity without benefit
    - d) Random parameters
    - **Answer: b) Weights to control points for more flexibility**

41. **NURBS can exactly represent:**
    - a) Only straight lines
    - b) Conic sections (circles, ellipses, parabolas, hyperbolas)
    - c) Nothing exactly
    - d) Only parabolas
    - **Answer: b) Conic sections (circles, ellipses, parabolas, hyperbolas)**

42. **Regular B-Splines are a special case of NURBS with:**
    - a) All weights = 0
    - b) All weights = 1
    - c) Random weights
    - d) No weights
    - **Answer: b) All weights = 1**

43. **NURBS are widely used in:**
    - a) Simple 2D drawing only
    - b) CAD/CAM and 3D modeling
    - c) Text editing
    - d) Audio processing
    - **Answer: b) CAD/CAM and 3D modeling**

44. **Weights in NURBS affect:**
    - a) Nothing
    - b) How much curve is pulled toward control points
    - c) Only color
    - d) Only speed
    - **Answer: b) How much curve is pulled toward control points**

45. **Higher weight on a control point:**
    - a) Pushes curve away
    - b) Pulls curve closer to that point
    - c) Has no effect
    - d) Deletes the point
    - **Answer: b) Pulls curve closer to that point**

## Curve Continuity

46. **C⁰ continuity (positional continuity) means:**
    - a) No connection
    - b) Curves join at endpoints
    - c) Tangents match
    - d) Curvature matches
    - **Answer: b) Curves join at endpoints**

47. **C¹ continuity means:**
    - a) Only positions match
    - b) Positions and tangent vectors match
    - c) Curvature matches
    - d) No continuity
    - **Answer: b) Positions and tangent vectors match**

48. **C² continuity means:**
    - a) Only positions match
    - b) Positions, tangents, and curvature match
    - c) Nothing matches
    - d) Only tangents match
    - **Answer: b) Positions, tangents, and curvature match**

49. **G¹ continuity (geometric) is:**
    - a) Same as C¹
    - b) Tangent directions match but not necessarily magnitudes
    - c) No continuity
    - d) Stronger than C²
    - **Answer: b) Tangent directions match but not necessarily magnitudes**

50. **For smooth appearance, curves typically need:**
    - a) C⁰ continuity
    - b) At least C¹ or G¹ continuity
    - c) No continuity
    - d) Discontinuity
    - **Answer: b) At least C¹ or G¹ continuity**

## Parametric Surfaces

51. **A parametric surface is defined by:**
    - a) One parameter
    - b) Two parameters (u, v): P(u,v) = [x(u,v), y(u,v), z(u,v)]
    - c) No parameters
    - d) Three parameters
    - **Answer: b) Two parameters (u, v): P(u,v) = [x(u,v), y(u,v), z(u,v)]**

52. **Bezier surfaces are formed from:**
    - a) Random points
    - b) 2D grid of control points
    - c) Single line
    - d) No control points
    - **Answer: b) 2D grid of control points**

53. **A bicubic Bezier patch uses:**
    - a) 4 control points
    - b) 9 control points
    - c) 16 control points (4×4 grid)
    - d) 25 control points
    - **Answer: c) 16 control points (4×4 grid)**

54. **Bezier surfaces are evaluated using:**
    - a) Single parameter
    - b) Tensor product of Bezier curves
    - c) Random method
    - d) No method
    - **Answer: b) Tensor product of Bezier curves**

55. **B-Spline surfaces offer:**
    - a) No advantages
    - b) Local control over surfaces
    - c) Less flexibility
    - d) Simple shapes only
    - **Answer: b) Local control over surfaces**

56. **NURBS surfaces are used for:**
    - a) Simple boxes only
    - b) Complex free-form surfaces in CAD
    - c) 2D graphics only
    - d) Text rendering
    - **Answer: b) Complex free-form surfaces in CAD**

## Surface Representations

57. **Polygon mesh is:**
    - a) Single polygon
    - b) Collection of polygons approximating surface
    - c) Curved surface
    - d) Point cloud
    - **Answer: b) Collection of polygons approximating surface**

58. **Advantages of polygon meshes include:**
    - a) Perfect smoothness
    - b) Simple rendering and processing
    - c) Infinite detail
    - d) No advantages
    - **Answer: b) Simple rendering and processing**

59. **Disadvantages of polygon meshes:**
    - a) Too smooth
    - b) Approximation can show facets, large data for smoothness
    - c) Too small
    - d) No disadvantages
    - **Answer: b) Approximation can show facets, large data for smoothness**

60. **Subdivision surfaces:**
    - a) Reduce mesh detail
    - b) Recursively refine mesh for smoother surface
    - c) Delete surfaces
    - d) Simplify to single polygon
    - **Answer: b) Recursively refine mesh for smoother surface**

## Surface of Revolution

61. **Surface of revolution is created by:**
    - a) Random process
    - b) Rotating a curve about an axis
    - c) Translation
    - d) Scaling
    - **Answer: b) Rotating a curve about an axis**

62. **Examples of surfaces of revolution include:**
    - a) Only cubes
    - b) Spheres, cylinders, cones, vases
    - c) Only flat surfaces
    - d) No real examples
    - **Answer: b) Spheres, cylinders, cones, vases**

63. **To create surface of revolution:**
    - a) Need 3D curve
    - b) Need 2D profile curve and axis of rotation
    - c) Need nothing
    - d) Need random data
    - **Answer: b) Need 2D profile curve and axis of rotation**

## Swept Surfaces

64. **Swept surface is created by:**
    - a) Doing nothing
    - b) Moving a profile curve along a path
    - c) Random generation
    - d) Deleting surfaces
    - **Answer: b) Moving a profile curve along a path**

65. **Extrusion is a type of:**
    - a) Deletion
    - b) Swept surface with straight path
    - c) Rotation
    - d) Reflection
    - **Answer: b) Swept surface with straight path**

66. **Tube or pipe surfaces are:**
    - a) Simple polygons
    - b) Swept surfaces with circular profile
    - c) Flat surfaces
    - d) Not real surfaces
    - **Answer: b) Swept surfaces with circular profile**

## Coons Patches

67. **Coons patch is defined by:**
    - a) Center point
    - b) Four boundary curves
    - c) Random curves
    - d) No boundaries
    - **Answer: b) Four boundary curves**

68. **Coons patches are used for:**
    - a) Simple shapes only
    - b) Creating surfaces from boundary specifications
    - c) Deleting surfaces
    - d) No practical use
    - **Answer: b) Creating surfaces from boundary specifications**

69. **Bilinear Coons patch uses:**
    - a) Cubic interpolation
    - b) Linear interpolation in both directions
    - c) No interpolation
    - d) Random methods
    - **Answer: b) Linear interpolation in both directions**

## Surface Normal

70. **Surface normal is:**
    - a) Parallel to surface
    - b) Perpendicular to surface at a point
    - c) Inside surface
    - d) Random vector
    - **Answer: b) Perpendicular to surface at a point**

71. **Surface normal is calculated using:**
    - a) Addition
    - b) Cross product of tangent vectors
    - c) Dot product
    - d) Division
    - **Answer: b) Cross product of tangent vectors**

72. **Surface normals are important for:**
    - a) Nothing
    - b) Lighting and shading calculations
    - c) Deleting surfaces
    - d) Color selection only
    - **Answer: b) Lighting and shading calculations**

73. **For parametric surface P(u,v), normal is:**
    - a) P(u,v)
    - b) (∂P/∂u) × (∂P/∂v)
    - c) (∂P/∂u) + (∂P/∂v)
    - d) (∂P/∂u) - (∂P/∂v)
    - **Answer: b) (∂P/∂u) × (∂P/∂v)**

## Implicit Surfaces

74. **Implicit surface is defined by:**
    - a) Parametric equations
    - b) Equation f(x,y,z) = 0
    - c) Random values
    - d) No equation
    - **Answer: b) Equation f(x,y,z) = 0**

75. **Sphere of radius r at origin is defined implicitly as:**
    - a) x + y + z = r
    - b) x² + y² + z² = r²
    - c) x² + y² + z² = r
    - d) xyz = r
    - **Answer: b) x² + y² + z² = r²**

76. **Advantage of implicit surfaces:**
    - a) Easy to render
    - b) Easy to determine inside/outside
    - c) Always parametric
    - d) No advantages
    - **Answer: b) Easy to determine inside/outside**

77. **Disadvantage of implicit surfaces:**
    - a) Too simple
    - b) Difficult to render directly
    - c) Too small
    - d) No disadvantages
    - **Answer: b) Difficult to render directly**

## Advanced Surface Concepts

78. **Tensor product surfaces:**
    - a) Use single parameter
    - b) Combine curves in two parametric directions
    - c) Are flat only
    - d) Cannot be created
    - **Answer: b) Combine curves in two parametric directions**

79. **Trimmed surfaces:**
    - a) Full untrimmed surfaces
    - b) Surfaces with portions removed/trimmed
    - c) Enlarged surfaces
    - d) Non-existent
    - **Answer: b) Surfaces with portions removed/trimmed**

80. **Level of detail (LOD) for surfaces:**
    - a) Single detail level only
    - b) Multiple representations at different complexities
    - c) No detail
    - d) Maximum detail always
    - **Answer: b) Multiple representations at different complexities**

81. **Blending surfaces:**
    - a) Separate surfaces
    - b) Smoothly connect two surfaces
    - c) Delete surfaces
    - d) Have no purpose
    - **Answer: b) Smoothly connect two surfaces**

82. **Metaballs or blobby objects:**
    - a) Discrete polygons
    - b) Implicit surfaces with blending fields
    - c) Sharp edges
    - d) 2D only
    - **Answer: b) Implicit surfaces with blending fields**

83. **Fractal surfaces:**
    - a) Perfectly smooth
    - b) Have self-similar detail at multiple scales
    - c) Are simple planes
    - d) Cannot exist
    - **Answer: b) Have self-similar detail at multiple scales**

84. **Procedural surfaces:**
    - a) Defined by explicit data only
    - b) Generated by algorithms and functions
    - c) Cannot be modified
    - d) Are static only
    - **Answer: b) Generated by algorithms and functions**

85. **Catmull-Clark subdivision:**
    - a) Simplifies meshes
    - b) Smoothing scheme for subdivision surfaces
    - c) Deletes surfaces
    - d) Creates sharp edges
    - **Answer: b) Smoothing scheme for subdivision surfaces**
