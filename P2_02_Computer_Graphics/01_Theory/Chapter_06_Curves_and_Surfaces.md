# Chapter 06: Curves and Surfaces

## Objectives
- Represent curves and surfaces parametrically and understand continuity.
- Construct and analyze Bézier, B‑spline, and NURBS curves/surfaces.
- Use de Casteljau and Cox–de Boor algorithms; reason about control and smoothness.

## Theory

### Parametric Representation
- Curve: P(t) = (x(t), y(t), z(t)), t ∈ [0, 1].
- Surface: S(u, v) = (x(u, v), y(u, v), z(u, v)), u, v ∈ [0, 1].
- Derivatives give tangents and normals; continuity: C0 (position), C1 (tangent), C2 (curvature).

### Bézier Curves
- Defined by control points {P0…Pn} and Bernstein polynomials Bn,k(t).
- Properties: Starts at P0, ends at Pn; tangent at ends aligns with first/last edges; lies in convex hull; global control.
- De Casteljau algorithm: Recursive linear interpolation for robust evaluation and subdivision.
- Joining segments: Ensure C0 by matching endpoints; C1 by aligning tangents; C2 by matching curvature conditions.

### Bézier Surfaces
- Tensor product of Bézier curves: control net {Pij}; S(u, v) = Σi Σj Bm,i(u) Bn,j(v) Pij.
- Normals via partial derivatives ∂S/∂u × ∂S/∂v.

### B‑Spline Curves
- Basis functions defined over a knot vector; degree p; local control.
- Cox–de Boor recursion defines N i,p(t); piecewise polynomials with continuity dependent on knot multiplicities.
- Open uniform knots yield endpoint interpolation-like behavior.
- Advantages: Local edits don’t affect entire curve; smoothness control via degree and knots.

### NURBS (Non-Uniform Rational B‑Splines)
- Rational form adds weights; can exactly represent conics (e.g., circles, ellipses).
- Widely used in CAD/CAM due to flexibility and precision.

### Surfaces
- Parametric surfaces: Bézier, B‑spline, NURBS patches.
- Implicit surfaces: F(x, y, z) = 0 (e.g., spheres); normals from ∇F.
- Subdivision surfaces: Iteratively refine meshes (Catmull–Clark, Loop) to yield smooth limits.

### Interpolation vs Approximation
- Interpolation passes through data points; approximation (fitting) uses control points to shape curve without passing through all samples.

## Key Terms
- Bernstein polynomial, De Casteljau, Knot vector, Cox–de Boor, Continuity (C0/C1/C2), Control net, Subdivision.

## Quick Revision
- Bézier: global control, convex hull; B‑spline: local control via knots.
- NURBS = rational B‑splines (exact conics).
- C1 continuity requires tangent alignment at joins.

## Exam Tips
- Sketch control polygon and show convex hull property.
- State knot multiplicity effects on continuity succinctly.

## Practice Questions
1. Explain de Casteljau algorithm and split a cubic Bézier at t = 0.5.
2. Construct a quadratic B‑spline with a given uniform knot vector and compute N i,p(t).
3. Show how NURBS represent a circle using appropriate weights.
