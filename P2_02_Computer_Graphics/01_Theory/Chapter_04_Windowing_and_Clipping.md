# Chapter 04: Windowing and Clipping

## Objectives
- Map window (world coordinates) to viewport (screen coordinates).
- Apply line and polygon clipping algorithms efficiently.

## Theory

### Window–Viewport Mapping
- Window: Region in world coordinates; Viewport: Region on display in device coordinates.
- Normalize to NDC (0..1) then map to viewport; maintain aspect ratio to avoid distortion.
- Mapping formula (2D):
	- x' = x_vmin + (x − x_wmin) × (x_vmax − x_vmin)/(x_wmax − x_wmin)
	- y' = y_vmin + (y − y_wmin) × (y_vmax − y_vmin)/(y_wmax − y_wmin)

### Line Clipping
- Cohen–Sutherland: Region codes (0000..1111), trivial accept/reject, iterative clipping.
- Liang–Barsky: Parametric form; efficient using inequalities; fewer computations.
- Nicholl–Lee–Nicholl: Special cases optimized for performance.

### Polygon Clipping
- Sutherland–Hodgman: Clips polygon against each boundary (left, right, bottom, top) in sequence.
- Weiler–Atherton: Handles concave polygons and holes; constructs output via entry/exit points.

### 3D Clipping (Brief)
- Clip against view volume; use homogeneous coordinates; perform perspective divide afterward.

## Key Terms
- Window, Viewport, NDC, Aspect ratio, Region code, Trivial accept/reject.

## Quick Revision
- Cohen–Sutherland: easy, uses region codes.
- Liang–Barsky: parametric, more efficient.
- Sutherland–Hodgman: good for convex polygons.

## Exam Tips
- Draw region code diagram for Cohen–Sutherland.
- Show one numeric example for Liang–Barsky.

## Practice Questions
1. Perform Cohen–Sutherland clipping on a line segment crossing two borders.
2. Derive Liang–Barsky inequalities for a rectangular window.
3. Clip a concave polygon using Sutherland–Hodgman and show intermediate results.
