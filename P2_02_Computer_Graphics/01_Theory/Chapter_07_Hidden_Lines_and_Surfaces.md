# Chapter 07: Hidden Lines and Surfaces

## Objectives
- Remove hidden lines/surfaces to produce correct visible renderings.
- Apply back-face culling, Z-buffering, painter’s algorithm, and BSP trees.
- Understand precision issues and algorithmic trade-offs.

## Theory

### Back-Face Culling
- For closed convex polygonal objects, faces with normals pointing away from the viewer are culled.
- Test: If n · v > 0 (view vector), face is back-facing; in screen space, use signed area/orientation for triangles.

### Z-Buffer (Depth Buffer)
- Maintain a depth value per pixel; initialize to far depth; for each fragment, compare and update if nearer.
- Pros: Simple, works with arbitrary geometry; Cons: Precision artifacts (z-fighting), memory cost.
- Remedies: Use non-linear depth via perspective; increase precision; polygon offset for coplanar surfaces.

### Painter’s Algorithm
- Sort polygons by depth and draw far to near.
- Issues: Cyclic overlap and intersecting polygons; requires splitting or advanced handling.

### BSP Trees (Binary Space Partitioning)
- Recursively partition space using polygon planes; enables back-to-front traversal for visibility.
- Useful for scenes with static geometry; supports efficient visibility ordering.

### Scanline Hidden Surface Removal
- Process one scanline at a time; maintain active edge table; compute visible spans considering depth.
- Efficient for polygonal scenes; can be combined with Z-buffer.

### Occlusion Culling (Overview)
- Hierarchical Z, occluder selection; skip rendering objects fully hidden behind others before rasterization.

### Hidden Line Removal
- For wireframes, perform edge-visibility tests against surfaces; use depth comparisons and face orientation.

## Key Terms
- Culling, Z-fighting, Depth buffer, BSP, Painter’s, Scanline, Occlusion.

## Quick Revision
- Z-buffer: per-pixel nearest depth wins.
- Painter’s: depth sort; beware cyclic overlaps.
- BSP: partition space → ordered traversal.

## Exam Tips
- Draw a small triangle set and demonstrate z-buffer updates.
- Show why painter’s fails for intersecting polygons and how BSP helps.

## Practice Questions
1. Implement back-face culling test for triangles and justify the rule.
2. Explain z-fighting and list three mitigation techniques.
3. Compare painter’s algorithm vs BSP trees for a static scene.
