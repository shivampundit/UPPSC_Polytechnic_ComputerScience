# Chapter 03: Transformations

## Objectives
- Apply 2D/3D transformations using homogeneous coordinates.
- Compose transformations via matrix multiplication in correct order.
- Use reflections and shears, and perform pivot/fixed-point operations.

## Theory

### Homogeneous Coordinates
- Augment 2D points (x, y) → (x, y, 1); 3D points (x, y, z) → (x, y, z, 1).
- Enables translation as matrix multiplication; supports composition via multiplication.

### 2D Transformations (Matrices)
- Translation T(tx, ty): Adds offsets.
- Rotation R(θ) about origin: cosθ −sinθ; sinθ cosθ.
- Scaling S(sx, sy): Multiplies coordinates.
- Reflection: Across axes/lines via appropriate matrices (e.g., reflect across x-axis: y → −y).
- Shear: Shx, Shy to skew coordinates.

Composite Transformations
- Order matters: Post-multiply by the next transform; use column-vector convention consistently.
- Pivot rotation about (xr, yr): Translate to origin → rotate → translate back.
- Fixed-point scaling: Translate to fixed point → scale → translate back.

### 3D Transformations
- Translation: Add (tx, ty, tz).
- Rotation: About x/y/z axes; arbitrary-axis rotation using Rodrigues’ formula.
- Scaling: Uniform/non-uniform.
- Reflection and Shear in 3D: About planes (e.g., xy-plane) and along axes.

### Coordinate Systems & Change of Basis
- World, View, and Object coordinates; switching via transformation matrices.
- Camera transform: Position/orientation of the viewer.

## Key Terms
- Homogeneous coordinates, Composition, Pivot, Fixed point, Rodrigues, Shear, Reflection.

## Quick Revision
- Use homogeneous matrices for translation.
- Order of transforms changes result.
- Pivot/fixed-point require translate → op → translate back.

## Exam Tips
- Show matrix multiplication order clearly; state vector convention.
- Provide a small numeric example for composite transforms.

## Practice Questions
1. Derive rotation matrix and apply to a point (2, 1) by 45°.
2. Perform scaling by (2, 0.5) about pivot (1, 1) for a triangle.
3. Explain arbitrary-axis rotation in 3D with a compact formula.
