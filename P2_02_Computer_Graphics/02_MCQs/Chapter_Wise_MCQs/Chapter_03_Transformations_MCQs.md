# Chapter 03: Transformations - MCQs

## Basic Transformation Concepts

1. **Geometric transformations are used to:**
   - a) Change color only
   - b) Manipulate position, size, and orientation of objects
   - c) Delete objects
   - d) Save files
   - **Answer: b) Manipulate position, size, and orientation of objects**

2. **The three basic 2D transformations are:**
   - a) Scaling, Rotation, Translation
   - b) Copy, Paste, Delete
   - c) Zoom, Pan, Scroll
   - d) Import, Export, Save
   - **Answer: a) Scaling, Rotation, Translation**

3. **Homogeneous coordinates are used because:**
   - a) They are simpler
   - b) All transformations can be represented as matrix multiplication
   - c) They use less memory
   - d) They are colorful
   - **Answer: b) All transformations can be represented as matrix multiplication**

4. **In 2D homogeneous coordinates, a point (x, y) is represented as:**
   - a) [x, y]
   - b) [x, y, 0]
   - c) [x, y, 1]
   - d) [x, y, z]
   - **Answer: c) [x, y, 1]**

5. **A transformation matrix is applied to a point by:**
   - a) Addition
   - b) Subtraction
   - c) Matrix multiplication
   - d) Division
   - **Answer: c) Matrix multiplication**

## Translation

6. **Translation moves an object:**
   - a) Without changing size or orientation
   - b) With rotation
   - c) With scaling
   - d) With deformation
   - **Answer: a) Without changing size or orientation**

7. **The translation of point (x, y) by distances (tx, ty) results in:**
   - a) (x-tx, y-ty)
   - b) (x+tx, y+ty)
   - c) (x*tx, y*ty)
   - d) (x/tx, y/ty)
   - **Answer: b) (x+tx, y+ty)**

8. **Translation matrix in homogeneous coordinates is:**
   - a) [[1, 0, 0], [0, 1, 0], [0, 0, 1]]
   - b) [[1, 0, tx], [0, 1, ty], [0, 0, 1]]
   - c) [[tx, 0, 0], [0, ty, 0], [0, 0, 1]]
   - d) [[0, 0, tx], [0, 0, ty], [0, 0, 1]]
   - **Answer: b) [[1, 0, tx], [0, 1, ty], [0, 0, 1]]**

9. **Translation is a:**
   - a) Linear transformation
   - b) Rigid body transformation
   - c) Scaling transformation
   - d) Projective transformation
   - **Answer: b) Rigid body transformation**

10. **Inverse of translation by (tx, ty) is:**
    - a) Translation by (tx, ty)
    - b) Translation by (-tx, -ty)
    - c) Translation by (ty, tx)
    - d) No inverse exists
    - **Answer: b) Translation by (-tx, -ty)**

## Scaling

11. **Scaling transformation changes:**
    - a) Position only
    - b) Size of the object
    - c) Color only
    - d) Rotation angle
    - **Answer: b) Size of the object**

12. **Uniform scaling means:**
    - a) Different scale factors for x and y
    - b) Same scale factor for x and y
    - c) No scaling
    - d) Negative scaling
    - **Answer: b) Same scale factor for x and y**

13. **The scaling of point (x, y) with factors (sx, sy) relative to origin:**
    - a) (x+sx, y+sy)
    - b) (x-sx, y-sy)
    - c) (x*sx, y*sy)
    - d) (x/sx, y/sy)
    - **Answer: c) (x*sx, y*sy)**

14. **Scaling matrix in homogeneous coordinates is:**
    - a) [[sx, 0, 0], [0, sy, 0], [0, 0, 1]]
    - b) [[1, sx, 0], [sy, 1, 0], [0, 0, 1]]
    - c) [[sx, sy, 0], [0, 0, 1], [0, 0, 1]]
    - d) [[0, 0, sx], [0, 0, sy], [0, 0, 1]]
    - **Answer: a) [[sx, 0, 0], [0, sy, 0], [0, 0, 1]]**

15. **Scaling with sx = sy = 2 means:**
    - a) Object becomes half size
    - b) Object doubles in size
    - c) Object rotates
    - d) Object translates
    - **Answer: b) Object doubles in size**

16. **If scaling factor is less than 1:**
    - a) Object enlarges
    - b) Object reduces in size
    - c) Object rotates
    - d) No change
    - **Answer: b) Object reduces in size**

17. **Scaling about an arbitrary point (xf, yf) requires:**
    - a) Single transformation
    - b) Translation to origin, scale, translate back
    - c) Only scaling
    - d) Only translation
    - **Answer: b) Translation to origin, scale, translate back**

18. **Negative scaling factors cause:**
    - a) Enlargement
    - b) Reflection
    - c) Translation
    - d) No effect
    - **Answer: b) Reflection**

## Rotation

19. **Rotation transformation changes:**
    - a) Size only
    - b) Orientation of the object
    - c) Color only
    - d) Position only (without orientation change)
    - **Answer: b) Orientation of the object**

20. **Positive rotation angle in 2D graphics is typically:**
    - a) Clockwise
    - b) Counter-clockwise
    - c) No rotation
    - d) Vertical only
    - **Answer: b) Counter-clockwise**

21. **Rotation of point (x, y) by angle θ about origin gives:**
    - a) (x cos θ - y sin θ, x sin θ + y cos θ)
    - b) (x + θ, y + θ)
    - c) (x * θ, y * θ)
    - d) (x - θ, y - θ)
    - **Answer: a) (x cos θ - y sin θ, x sin θ + y cos θ)**

22. **Rotation matrix for angle θ about origin is:**
    - a) [[cos θ, -sin θ, 0], [sin θ, cos θ, 0], [0, 0, 1]]
    - b) [[sin θ, cos θ, 0], [cos θ, sin θ, 0], [0, 0, 1]]
    - c) [[1, 0, θ], [0, 1, θ], [0, 0, 1]]
    - d) [[θ, 0, 0], [0, θ, 0], [0, 0, 1]]
    - **Answer: a) [[cos θ, -sin θ, 0], [sin θ, cos θ, 0], [0, 0, 1]]**

23. **Rotation by 90° counter-clockwise transforms (x, y) to:**
    - a) (y, x)
    - b) (-y, x)
    - c) (x, -y)
    - d) (-x, -y)
    - **Answer: b) (-y, x)**

24. **Rotation by 180° transforms (x, y) to:**
    - a) (x, y)
    - b) (-x, -y)
    - c) (y, x)
    - d) (-y, -x)
    - **Answer: b) (-x, -y)**

25. **To rotate about an arbitrary point (xr, yr):**
    - a) Rotate directly
    - b) Translate to origin, rotate, translate back
    - c) Scale first
    - d) Reflect first
    - **Answer: b) Translate to origin, rotate, translate back**

26. **Rotation preserves:**
    - a) Position
    - b) Distances and angles
    - c) Size only
    - d) Nothing
    - **Answer: b) Distances and angles**

## Reflection

27. **Reflection is a transformation that:**
    - a) Enlarges objects
    - b) Creates mirror image
    - c) Rotates objects
    - d) Translates objects
    - **Answer: b) Creates mirror image**

28. **Reflection about x-axis transforms (x, y) to:**
    - a) (-x, y)
    - b) (x, -y)
    - c) (-x, -y)
    - d) (y, x)
    - **Answer: b) (x, -y)**

29. **Reflection about y-axis transforms (x, y) to:**
    - a) (-x, y)
    - b) (x, -y)
    - c) (-x, -y)
    - d) (y, x)
    - **Answer: a) (-x, y)**

30. **Reflection about origin transforms (x, y) to:**
    - a) (x, y)
    - b) (-x, -y)
    - c) (y, x)
    - d) (-y, -x)
    - **Answer: b) (-x, -y)**

31. **Reflection matrix about x-axis is:**
    - a) [[1, 0, 0], [0, -1, 0], [0, 0, 1]]
    - b) [[-1, 0, 0], [0, 1, 0], [0, 0, 1]]
    - c) [[0, 1, 0], [1, 0, 0], [0, 0, 1]]
    - d) [[-1, 0, 0], [0, -1, 0], [0, 0, 1]]
    - **Answer: a) [[1, 0, 0], [0, -1, 0], [0, 0, 1]]**

32. **Reflection about line y = x transforms (x, y) to:**
    - a) (x, y)
    - b) (-x, -y)
    - c) (y, x)
    - d) (-y, -x)
    - **Answer: c) (y, x)**

## Shearing

33. **Shearing transformation:**
    - a) Preserves area
    - b) Changes shape but preserves area
    - c) Changes only color
    - d) Has no effect
    - **Answer: b) Changes shape but preserves area**

34. **X-shear keeps y-coordinate fixed and shifts:**
    - a) y proportional to x
    - b) x proportional to y
    - c) both x and y
    - d) neither x nor y
    - **Answer: b) x proportional to y**

35. **Y-shear keeps x-coordinate fixed and shifts:**
    - a) y proportional to x
    - b) x proportional to y
    - c) both x and y
    - d) neither x nor y
    - **Answer: a) y proportional to x**

36. **X-shear transformation matrix with parameter shx is:**
    - a) [[1, shx, 0], [0, 1, 0], [0, 0, 1]]
    - b) [[1, 0, 0], [shx, 1, 0], [0, 0, 1]]
    - c) [[shx, 0, 0], [0, 1, 0], [0, 0, 1]]
    - d) [[1, 0, shx], [0, 1, 0], [0, 0, 1]]
    - **Answer: a) [[1, shx, 0], [0, 1, 0], [0, 0, 1]]**

37. **Y-shear transformation with parameter shy transforms (x, y) to:**
    - a) (x + shy*y, y)
    - b) (x, y + shy*x)
    - c) (x*shy, y)
    - d) (x, y*shy)
    - **Answer: b) (x, y + shy*x)**

## Composite Transformations

38. **Composite transformation is:**
    - a) Single transformation
    - b) Sequence of transformations
    - c) No transformation
    - d) Color transformation
    - **Answer: b) Sequence of transformations**

39. **Matrix multiplication for transformations is:**
    - a) Commutative (order doesn't matter)
    - b) Non-commutative (order matters)
    - c) Always gives identity
    - d) Not possible
    - **Answer: b) Non-commutative (order matters)**

40. **To apply transformations T1 followed by T2, the composite matrix is:**
    - a) T1 × T2
    - b) T2 × T1
    - c) T1 + T2
    - d) T1 - T2
    - **Answer: b) T2 × T1**

41. **The advantage of composite transformation matrix is:**
    - a) Larger file size
    - b) Single matrix multiplication instead of multiple
    - c) Slower processing
    - d) Less accuracy
    - **Answer: b) Single matrix multiplication instead of multiple**

42. **Identity transformation matrix is:**
    - a) [[0, 0, 0], [0, 0, 0], [0, 0, 1]]
    - b) [[1, 1, 1], [1, 1, 1], [0, 0, 1]]
    - c) [[1, 0, 0], [0, 1, 0], [0, 0, 1]]
    - d) [[1, 0, 1], [0, 1, 1], [0, 0, 1]]
    - **Answer: c) [[1, 0, 0], [0, 1, 0], [0, 0, 1]]**

43. **Identity transformation:**
    - a) Rotates object
    - b) Scales object
    - c) Leaves object unchanged
    - d) Deletes object
    - **Answer: c) Leaves object unchanged**

## 3D Transformations

44. **In 3D homogeneous coordinates, a point (x, y, z) is represented as:**
    - a) [x, y, z]
    - b) [x, y, z, 0]
    - c) [x, y, z, 1]
    - d) [x, y, z, w]
    - **Answer: c) [x, y, z, 1]**

45. **3D transformation matrices are of size:**
    - a) 3×3
    - b) 4×4
    - c) 2×2
    - d) 5×5
    - **Answer: b) 4×4**

46. **3D translation by (tx, ty, tz) transforms (x, y, z) to:**
    - a) (x*tx, y*ty, z*tz)
    - b) (x+tx, y+ty, z+tz)
    - c) (x-tx, y-ty, z-tz)
    - d) (x/tx, y/ty, z/tz)
    - **Answer: b) (x+tx, y+ty, z+tz)**

47. **3D scaling with factors (sx, sy, sz) transforms (x, y, z) to:**
    - a) (x+sx, y+sy, z+sz)
    - b) (x*sx, y*sy, z*sz)
    - c) (x-sx, y-sy, z-sz)
    - d) (x/sx, y/sy, z/sz)
    - **Answer: b) (x*sx, y*sy, z*sz)**

48. **Rotation in 3D can be about:**
    - a) x-axis only
    - b) y-axis only
    - c) z-axis only
    - d) x-axis, y-axis, or z-axis
    - **Answer: d) x-axis, y-axis, or z-axis**

49. **Rotation about z-axis in 3D:**
    - a) Changes z-coordinate
    - b) Keeps z-coordinate fixed
    - c) Deletes z-coordinate
    - d) Doubles z-coordinate
    - **Answer: b) Keeps z-coordinate fixed**

50. **Euler angles represent:**
    - a) 2D rotation
    - b) 3D rotation using three angles
    - c) Translation only
    - d) Scaling only
    - **Answer: b) 3D rotation using three angles**

51. **Gimbal lock is a problem in:**
    - a) Translation
    - b) Scaling
    - c) Euler angle rotations
    - d) Reflection
    - **Answer: c) Euler angle rotations**

52. **Quaternions are used in 3D graphics for:**
    - a) Color representation
    - b) Smooth rotation interpolation
    - c) Translation only
    - d) Scaling only
    - **Answer: b) Smooth rotation interpolation**

## Matrix Properties

53. **An orthogonal matrix satisfies:**
    - a) M × M = I
    - b) M × M^T = I
    - c) M + M^T = I
    - d) M - M^T = I
    - **Answer: b) M × M^T = I**

54. **Rotation and reflection matrices are:**
    - a) Singular
    - b) Orthogonal
    - c) Diagonal
    - d) Upper triangular
    - **Answer: b) Orthogonal**

55. **The determinant of a rotation matrix is:**
    - a) 0
    - b) -1
    - c) 1
    - d) 2
    - **Answer: c) 1**

56. **The determinant of a reflection matrix is:**
    - a) 0
    - b) -1
    - c) 1
    - d) 2
    - **Answer: b) -1**

57. **A transformation preserving distances is called:**
    - a) Affine
    - b) Isometric or rigid
    - c) Projective
    - d) Non-linear
    - **Answer: b) Isometric or rigid**

58. **Affine transformations preserve:**
    - a) Nothing
    - b) Parallelism and ratio of distances
    - c) Only colors
    - d) Only angles
    - **Answer: b) Parallelism and ratio of distances**

## Transformation Applications

59. **Window-to-viewport transformation is used for:**
    - a) Deleting windows
    - b) Mapping world coordinates to screen coordinates
    - c) Closing applications
    - d) Audio processing
    - **Answer: b) Mapping world coordinates to screen coordinates**

60. **Viewing transformation:**
    - a) Positions objects in world
    - b) Positions camera/viewer in scene
    - c) Deletes objects
    - d) Changes colors only
    - **Answer: b) Positions camera/viewer in scene**

61. **Modeling transformation:**
    - a) Creates CAD models
    - b) Positions and orients objects in world
    - c) Renders images
    - d) Compresses files
    - **Answer: b) Positions and orients objects in world**

62. **Projection transformation:**
    - a) Enlarges objects
    - b) Projects 3D objects onto 2D plane
    - c) Adds colors
    - d) Removes objects
    - **Answer: b) Projects 3D objects onto 2D plane**

63. **Viewport transformation:**
    - a) Creates new viewports
    - b) Maps normalized coordinates to device coordinates
    - c) Deletes viewports
    - d) Changes resolution
    - **Answer: b) Maps normalized coordinates to device coordinates**

64. **Hierarchical transformations are used in:**
    - a) Simple objects only
    - b) Complex scenes with parent-child relationships
    - c) Text editing
    - d) Audio processing
    - **Answer: b) Complex scenes with parent-child relationships**

65. **Local coordinate system:**
    - a) Is the same as world coordinates
    - b) Is attached to individual objects
    - c) Doesn't exist
    - d) Is used for audio only
    - **Answer: b) Is attached to individual objects**

66. **Inverse transformation is used to:**
    - a) Delete objects
    - b) Undo or reverse a transformation
    - c) Duplicate objects
    - d) Change colors
    - **Answer: b) Undo or reverse a transformation**

67. **The inverse of rotation by θ is:**
    - a) Rotation by θ
    - b) Rotation by -θ
    - c) Translation by θ
    - d) Scaling by θ
    - **Answer: b) Rotation by -θ**

68. **The inverse of scaling by (sx, sy) is:**
    - a) Scaling by (sx, sy)
    - b) Scaling by (-sx, -sy)
    - c) Scaling by (1/sx, 1/sy)
    - d) No inverse exists
    - **Answer: c) Scaling by (1/sx, 1/sy)**

69. **Concatenation of transformations means:**
    - a) Deleting transformations
    - b) Combining multiple transformations into one
    - c) Separating transformations
    - d) Ignoring transformations
    - **Answer: b) Combining multiple transformations into one**

70. **In computer animation, interpolation between transformations is used for:**
    - a) Static images
    - b) Smooth transitions and motion
    - c) Color adjustment
    - d) File compression
    - **Answer: b) Smooth transitions and motion**
