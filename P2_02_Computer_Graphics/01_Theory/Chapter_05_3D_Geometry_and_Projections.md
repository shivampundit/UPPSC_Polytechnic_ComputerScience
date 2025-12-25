# Chapter 05: 3D Geometry and Projections

## Objectives
- Describe 3D primitives and representation schemes (wireframe, surface, solid).
- Apply 3D transformations and viewing pipeline.
- Differentiate parallel vs perspective projections and perform basic projection math.

## Theory

### 3D Primitives & Representations
- Primitives: points, lines, polygons, meshes, parametric surfaces.
- Representations:
	- Wireframe: edges only; fast, lacks realism.
	- Surface models: polygonal meshes, NURBS surfaces.
	- Solid models: B-rep (boundary representation) and CSG (constructive solid geometry).

### 3D Transformations & Viewing
- Model transform: Object → world.
- View transform: World → camera (view) coordinates.
- Projection transform: Camera → clip space; perspective divide → NDC; viewport map → screen.

### Projections
- Parallel (Orthographic): Preserves parallel lines; no foreshortening.
- Oblique: Cavalier (full length along receding axis), Cabinet (half length).
- Perspective: Converging lines to vanishing points; depth-dependent foreshortening.
	- Simple perspective: x' = x·d/z, y' = y·d/z (assuming camera at origin and view plane at z = d).
	- One-, two-, three-point perspective depending on axes orientation.

### Clipping Volumes
- Clip against canonical view volume (cube in NDC: −1..1); then perform viewport mapping.

## Key Terms
- Wireframe, B-rep, CSG, View transform, NDC, Perspective divide, Foreshortening, Vanishing point.

## Quick Revision
- Pipeline: Model → View → Projection → NDC → Viewport.
- Orthographic vs perspective: parallel preservation vs foreshortening.

## Exam Tips
- Provide a small numeric perspective projection example.
- Sketch one- vs two-point perspective differences.

## Practice Questions
1. Compare B-rep and CSG with examples.
2. Compute perspective projection for point (2, 1, 5) with d = 2.
3. Explain the role of perspective divide and NDC.
