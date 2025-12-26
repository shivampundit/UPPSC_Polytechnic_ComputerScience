# Chapter 05: 3D Geometry and Projections - MCQs

## 3D Coordinate Systems

1. **A 3D coordinate system uses:**
   - a) x and y axes only
   - b) x, y, and z axes
   - c) Only z axis
   - d) No axes
   - **Answer: b) x, y, and z axes**

2. **Right-handed coordinate system means:**
   - a) x × y = -z
   - b) x × y = z
   - c) y × z = x
   - d) All cross products are zero
   - **Answer: b) x × y = z**

3. **Left-handed coordinate system means:**
   - a) x × y = z
   - b) x × y = -z
   - c) No specific rule
   - d) Only 2D systems
   - **Answer: b) x × y = -z**

4. **In a right-handed system with thumb pointing along +x and index along +y:**
   - a) Middle finger points along -z
   - b) Middle finger points along +z
   - c) No third direction
   - d) Middle finger points along +x
   - **Answer: b) Middle finger points along +z**

5. **OpenGL primarily uses:**
   - a) Left-handed system
   - b) Right-handed system
   - c) No coordinate system
   - d) Polar coordinates only
   - **Answer: b) Right-handed system**

## 3D Representations

6. **A 3D point in homogeneous coordinates is represented as:**
   - a) (x, y, z)
   - b) (x, y, z, w)
   - c) (x, y)
   - d) (w, x, y)
   - **Answer: b) (x, y, z, w)**

7. **For a regular 3D point, w is typically:**
   - a) 0
   - b) 1
   - c) -1
   - d) ∞
   - **Answer: b) 1**

8. **A vector in 3D (direction without position) has w =:**
   - a) 1
   - b) 0
   - c) -1
   - d) 2
   - **Answer: b) 0**

9. **Converting homogeneous (x, y, z, w) to Cartesian gives:**
   - a) (x, y, z)
   - b) (x/w, y/w, z/w)
   - c) (xw, yw, zw)
   - d) (w, w, w)
   - **Answer: b) (x/w, y/w, z/w)**

## 3D Geometric Primitives

10. **Common 3D primitives include:**
    - a) Points, lines, polygons only
    - b) Points, lines, polygons, polyhedra
    - c) Only spheres
    - d) Only cubes
    - **Answer: b) Points, lines, polygons, polyhedra**

11. **A polygon mesh is:**
    - a) Single polygon
    - b) Collection of polygons representing 3D surface
    - c) 2D structure only
    - d) Texture map
    - **Answer: b) Collection of polygons representing 3D surface**

12. **A polyhedron is:**
    - a) 2D shape
    - b) 3D solid bounded by polygonal faces
    - c) Curved surface
    - d) Single point
    - **Answer: b) 3D solid bounded by polygonal faces**

13. **Euler's formula for polyhedra states:**
    - a) V + F = E + 2
    - b) V - E + F = 2
    - c) V + E + F = 0
    - d) V × E × F = 2
    - **Answer: b) V - E + F = 2 (where V=vertices, E=edges, F=faces)**

14. **For a cube, V - E + F equals:**
    - a) 0
    - b) 1
    - c) 2
    - d) 3
    - **Answer: c) 2**

## 3D Transformations

15. **3D translation by (tx, ty, tz) transforms (x, y, z, 1) using:**
    - a) 3×3 matrix
    - b) 4×4 matrix
    - c) 2×2 matrix
    - d) No matrix
    - **Answer: b) 4×4 matrix**

16. **3D rotation can occur about:**
    - a) Origin only
    - b) x-axis, y-axis, or z-axis
    - c) Single axis only
    - d) No rotation possible
    - **Answer: b) x-axis, y-axis, or z-axis**

17. **Rotation about z-axis by angle θ affects:**
    - a) Only z coordinate
    - b) x and y coordinates
    - c) All coordinates equally
    - d) No coordinates
    - **Answer: b) x and y coordinates**

18. **Rotation about x-axis by angle θ affects:**
    - a) x coordinate
    - b) y and z coordinates
    - c) Only y coordinate
    - d) No coordinates
    - **Answer: b) y and z coordinates**

19. **3D scaling with factors (sx, sy, sz) transforms (x, y, z) to:**
    - a) (x+sx, y+sy, z+sz)
    - b) (x*sx, y*sy, z*sz)
    - c) (x-sx, y-sy, z-sz)
    - d) (x/sx, y/sy, z/sz)
    - **Answer: b) (x*sx, y*sy, z*sz)**

20. **Uniform 3D scaling means:**
    - a) sx = sy = sz
    - b) sx ≠ sy ≠ sz
    - c) sx = 0
    - d) No scaling
    - **Answer: a) sx = sy = sz**

## Projections - Basic Concepts

21. **Projection in computer graphics:**
    - a) Makes objects larger
    - b) Transforms 3D objects to 2D view plane
    - c) Rotates objects only
    - d) Deletes objects
    - **Answer: b) Transforms 3D objects to 2D view plane**

22. **The two main types of projections are:**
    - a) Parallel and Perspective
    - b) Left and Right
    - c) Top and Bottom
    - d) Front and Back
    - **Answer: a) Parallel and Perspective**

23. **In parallel projection, projectors are:**
    - a) Converging
    - b) Parallel to each other
    - c) Curved
    - d) Circular
    - **Answer: b) Parallel to each other**

24. **In perspective projection, projectors:**
    - a) Are parallel
    - b) Converge at center of projection
    - c) Are perpendicular
    - d) Don't exist
    - **Answer: b) Converge at center of projection**

25. **Perspective projection provides:**
    - a) Unrealistic view
    - b) Realistic view with depth perception
    - c) Distorted view always
    - d) No depth information
    - **Answer: b) Realistic view with depth perception**

26. **Parallel projection preserves:**
    - a) Relative proportions (no foreshortening based on distance)
    - b) Nothing
    - c) Colors only
    - d) Textures only
    - **Answer: a) Relative proportions (no foreshortening based on distance)**

## Parallel Projections

27. **Orthographic projection is a type of:**
    - a) Perspective projection
    - b) Parallel projection
    - c) Curved projection
    - d) No projection
    - **Answer: b) Parallel projection**

28. **In orthographic projection, projectors are:**
    - a) Perpendicular to projection plane
    - b) At 45° to projection plane
    - c) Parallel to projection plane
    - d) Circular
    - **Answer: a) Perpendicular to projection plane**

29. **Orthographic projections include:**
    - a) Only front view
    - b) Front, top, and side views
    - c) Single view only
    - d) No specific views
    - **Answer: b) Front, top, and side views**

30. **Axonometric projections are:**
    - a) Perspective projections
    - b) Orthographic projections showing multiple faces
    - c) Oblique projections
    - d) No projections
    - **Answer: b) Orthographic projections showing multiple faces**

31. **Three types of axonometric projections are:**
    - a) Isometric, Dimetric, Trimetric
    - b) Front, Side, Top
    - c) Left, Right, Center
    - d) Near, Far, Middle
    - **Answer: a) Isometric, Dimetric, Trimetric**

32. **In isometric projection:**
    - a) All three axes make different angles with projection plane
    - b) All three axes make equal angles with projection plane
    - c) Only two axes are visible
    - d) No axes are shown
    - **Answer: b) All three axes make equal angles with projection plane**

33. **In isometric projection, foreshortening along all axes is:**
    - a) Different
    - b) Equal
    - c) Zero
    - d) Infinite
    - **Answer: b) Equal**

34. **Isometric angles between axes are typically:**
    - a) 90° each
    - b) 120° each
    - c) 45° each
    - d) 180° each
    - **Answer: b) 120° each**

35. **In dimetric projection:**
    - a) All axes have equal foreshortening
    - b) Two axes have equal foreshortening
    - c) No axes have equal foreshortening
    - d) Only one axis is visible
    - **Answer: b) Two axes have equal foreshortening**

36. **In trimetric projection:**
    - a) All three axes have equal foreshortening
    - b) Two axes have equal foreshortening
    - c) All three axes have different foreshortening
    - d) No foreshortening occurs
    - **Answer: c) All three axes have different foreshortening**

37. **Oblique projection is characterized by:**
    - a) Projectors perpendicular to plane
    - b) Projectors at an oblique angle to projection plane
    - c) Converging projectors
    - d) Circular projectors
    - **Answer: b) Projectors at an oblique angle to projection plane**

38. **In cavalier projection (oblique):**
    - a) No foreshortening of perpendicular lines
    - b) 50% foreshortening
    - c) 100% foreshortening
    - d) Random foreshortening
    - **Answer: a) No foreshortening of perpendicular lines**

39. **In cabinet projection (oblique):**
    - a) No foreshortening
    - b) 50% foreshortening of perpendicular lines
    - c) 100% foreshortening
    - d) Variable foreshortening
    - **Answer: b) 50% foreshortening of perpendicular lines**

40. **Oblique projection typically shows:**
    - a) All faces distorted
    - b) Front face true size and shape
    - c) No faces clearly
    - d) Only edges
    - **Answer: b) Front face true size and shape**

## Perspective Projections

41. **Perspective projection is characterized by:**
    - a) Parallel projectors
    - b) Projectors converging at center of projection
    - c) No projectors
    - d) Perpendicular projectors
    - **Answer: b) Projectors converging at center of projection**

42. **In perspective projection, distant objects appear:**
    - a) Larger
    - b) Smaller
    - c) Same size
    - d) Invisible
    - **Answer: b) Smaller**

43. **Vanishing points are:**
    - a) Random points
    - b) Points where parallel lines appear to converge
    - c) Starting points
    - d) Center points of objects
    - **Answer: b) Points where parallel lines appear to converge**

44. **One-point perspective has:**
    - a) No vanishing points
    - b) One vanishing point
    - c) Two vanishing points
    - d) Three vanishing points
    - **Answer: b) One vanishing point**

45. **Two-point perspective has:**
    - a) One vanishing point
    - b) Two vanishing points
    - c) Three vanishing points
    - d) No vanishing points
    - **Answer: b) Two vanishing points**

46. **Three-point perspective has:**
    - a) Two vanishing points
    - b) Three vanishing points
    - c) Four vanishing points
    - d) No vanishing points
    - **Answer: b) Three vanishing points**

47. **One-point perspective is typically used when:**
    - a) Object faces are at random angles
    - b) One face is parallel to projection plane
    - c) All faces are at 45°
    - d) Object is invisible
    - **Answer: b) One face is parallel to projection plane**

48. **The center of projection (COP) is:**
    - a) On the object
    - b) Location of viewer/camera
    - c) On projection plane
    - d) At infinity
    - **Answer: b) Location of viewer/camera**

49. **View plane (projection plane) is:**
    - a) Behind COP
    - b) Between COP and object
    - c) Inside the object
    - d) At infinity
    - **Answer: b) Between COP and object**

50. **Distance from COP to view plane affects:**
    - a) Nothing
    - b) Amount of perspective distortion
    - c) Color only
    - d) Object size (original size)
    - **Answer: b) Amount of perspective distortion**

## Viewing Pipeline

51. **The 3D viewing pipeline transforms from:**
    - a) World to screen coordinates
    - b) Object → World → View → Projection → Screen coordinates
    - c) Random coordinates
    - d) No transformation
    - **Answer: b) Object → World → View → Projection → Screen coordinates**

52. **Modeling transformation:**
    - a) Views the scene
    - b) Positions objects in world coordinates
    - c) Projects to 2D
    - d) Clips objects
    - **Answer: b) Positions objects in world coordinates**

53. **Viewing transformation:**
    - a) Positions objects
    - b) Positions camera/viewer in scene
    - c) Projects to 2D
    - d) Rasterizes
    - **Answer: b) Positions camera/viewer in scene**

54. **Projection transformation:**
    - a) Positions objects
    - b) Projects 3D to 2D
    - c) Clips only
    - d) Adds colors
    - **Answer: b) Projects 3D to 2D**

55. **Viewport transformation:**
    - a) Creates viewports
    - b) Maps to screen coordinates
    - c) Deletes objects
    - d) Rotates view
    - **Answer: b) Maps to screen coordinates**

## Viewing Coordinates

56. **View reference point (VRP) is:**
    - a) Origin of world coordinates
    - b) Origin of viewing coordinate system
    - c) Screen center
    - d) Random point
    - **Answer: b) Origin of viewing coordinate system**

57. **View plane normal (VPN) vector:**
    - a) Is parallel to view plane
    - b) Is perpendicular to view plane
    - c) Doesn't exist
    - d) Is inside view plane
    - **Answer: b) Is perpendicular to view plane**

58. **View up vector (VUP) indicates:**
    - a) Down direction
    - b) Up direction in viewing coordinates
    - c) Left direction
    - d) Forward direction
    - **Answer: b) Up direction in viewing coordinates**

59. **The viewing coordinate system typically uses:**
    - a) u, v, n axes
    - b) Only x, y axes
    - c) No axes
    - d) r, θ, φ axes
    - **Answer: a) u, v, n axes**

60. **The n-axis in viewing coordinates typically points:**
    - a) Up
    - b) Towards viewer (opposite to viewing direction)
    - c) Down
    - d) Left
    - **Answer: b) Towards viewer (opposite to viewing direction)**

## Projection Mathematics

61. **Orthographic projection onto xy-plane simply:**
    - a) Keeps x and y, sets z = 0
    - b) Keeps only z
    - c) Rotates point
    - d) Scales point
    - **Answer: a) Keeps x and y, sets z = 0**

62. **Perspective projection division involves:**
    - a) No division
    - b) Dividing by z-coordinate (or distance)
    - c) Multiplying by z
    - d) Dividing by x
    - **Answer: b) Dividing by z-coordinate (or distance)**

63. **For perspective projection, point (x, y, z) projects to:**
    - a) (x, y)
    - b) (x*d/z, y*d/z) where d is distance to projection plane
    - c) (x+z, y+z)
    - d) (x-z, y-z)
    - **Answer: b) (x*d/z, y*d/z) where d is distance to projection plane**

64. **In perspective projection, as z increases (object farther):**
    - a) Projected size increases
    - b) Projected size decreases
    - c) No change
    - d) Object disappears
    - **Answer: b) Projected size decreases**

## View Volume and Clipping

65. **View volume is:**
    - a) 2D area
    - b) 3D region visible in projection
    - c) Single point
    - d) Color space
    - **Answer: b) 3D region visible in projection**

66. **For parallel projection, view volume is typically:**
    - a) Pyramid
    - b) Rectangular parallelepiped (box)
    - c) Sphere
    - d) Cylinder
    - **Answer: b) Rectangular parallelepiped (box)**

67. **For perspective projection, view volume is:**
    - a) Rectangular box
    - b) Truncated pyramid (frustum)
    - c) Sphere
    - d) Cylinder
    - **Answer: b) Truncated pyramid (frustum)**

68. **Near clipping plane:**
    - a) Is farthest from viewer
    - b) Is closest to viewer
    - c) Doesn't exist
    - d) Is at infinity
    - **Answer: b) Is closest to viewer**

69. **Far clipping plane:**
    - a) Is closest to viewer
    - b) Is farthest from viewer (but finite distance)
    - c) Is same as near plane
    - d) Doesn't exist
    - **Answer: b) Is farthest from viewer (but finite distance)**

70. **Objects outside view volume are:**
    - a) Displayed normally
    - b) Clipped (not displayed)
    - c) Enlarged
    - d) Colored red
    - **Answer: b) Clipped (not displayed)**

## Advanced Concepts

71. **Field of view (FOV) in perspective projection:**
    - a) Is always 180°
    - b) Determines how much of scene is visible
    - c) Is always 90°
    - d) Doesn't affect view
    - **Answer: b) Determines how much of scene is visible**

72. **Wider FOV:**
    - a) Shows less of scene
    - b) Shows more of scene with more distortion
    - c) Shows nothing
    - d) Shows same amount
    - **Answer: b) Shows more of scene with more distortion**

73. **Typical FOV for realistic perspective is:**
    - a) 10°-20°
    - b) 45°-60°
    - c) 120°-180°
    - d) 360°
    - **Answer: b) 45°-60°**

74. **Aspect ratio of view:**
    - a) Width of view volume / Height of view volume
    - b) Height / Width
    - c) Depth / Width
    - d) Volume / Area
    - **Answer: a) Width of view volume / Height of view volume**

75. **Normalized device coordinates (NDC) range typically:**
    - a) 0 to 255
    - b) -1 to +1 or 0 to 1
    - c) 0 to ∞
    - d) -∞ to +∞
    - **Answer: b) -1 to +1 or 0 to 1**

76. **Canonical view volume is:**
    - a) Original view volume
    - b) Standardized cube or box after normalization
    - c) Spherical volume
    - d) Infinite volume
    - **Answer: b) Standardized cube or box after normalization**

77. **Look-at point in viewing:**
    - a) Is behind the viewer
    - b) Is the point viewer is looking at
    - c) Is above viewer
    - d) Doesn't exist
    - **Answer: b) Is the point viewer is looking at**

78. **Camera/viewing frustum culling:**
    - a) Adds objects
    - b) Removes objects outside view frustum
    - c) Colors objects
    - d) Rotates objects
    - **Answer: b) Removes objects outside view frustum**

79. **Stereo projection involves:**
    - a) Single view
    - b) Two slightly different views for 3D perception
    - c) No views
    - d) Top view only
    - **Answer: b) Two slightly different views for 3D perception**

80. **Fisheye projection:**
    - a) Is standard perspective
    - b) Is ultra-wide angle projection with distortion
    - c) Is orthographic
    - d) Shows no image
    - **Answer: b) Is ultra-wide angle projection with distortion**
