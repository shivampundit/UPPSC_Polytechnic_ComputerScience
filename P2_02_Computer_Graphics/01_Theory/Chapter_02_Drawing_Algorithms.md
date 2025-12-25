# Chapter 02: Drawing Algorithms

## Objectives
- Implement DDA and Bresenham line drawing algorithms.
- Derive midpoint algorithms for circles and ellipses.
- Understand scan-line polygon fill and basic parallelization ideas.

## Theory

### Line Drawing
- DDA (Digital Differential Analyzer): Incremental floating-point updates.
	- For steep/low slopes, choose driving axis and increment x or y accordingly.
	- Pros: Simple; Cons: Floating-point, rounding errors.
- Bresenham’s Line Algorithm: Integer decision parameter avoids floating-point.
	- Initialize error term; step along dominant axis; update decision to choose next pixel.
	- Pros: Fast, integer operations; symmetric handling for all octants via transformation.

Comparison: Bresenham is generally preferred on raster hardware; DDA is conceptually simpler.

### Circle/Ellipse Drawing
- Midpoint Circle: Uses symmetry (8-way) and integer decision parameter.
	- Start at (0, r); iterate x until x ≥ y; update decision based on midpoint.
- Bresenham Circle: Similar integer approach; choose between E/SE pixels.
- Midpoint Ellipse: Two regions with different decision rules; uses 4-way symmetry.

### Anti-aliased Lines (Overview)
- Wu’s algorithm: Intensity-weighted pixels to smooth edges; uses fractional coverage.

### Polygon Scan Conversion & Filling
- Edge Table (ET) + Active Edge Table (AET): For each scan line, compute intersections; fill spans.
- Seed Fill: Boundary-fill (4/8-connected) and flood-fill; stack/queue-based.
- Handling Concave polygons: Split or use robust rules; avoid parity errors.

### Parallelization Ideas (Conceptual)
- Partition image into tiles; run algorithms per tile.
- Use prefix sums for scan-line fill across rows.

## Key Terms
- DDA, Bresenham, Midpoint, Decision parameter, Octants, ET/AET, Flood-fill, Anti-aliasing.

## Quick Revision
- Bresenham: integer, fast; DDA: floating-point.
- Circles use symmetry to reduce computation.
- ET/AET drive scan-line polygon filling.

## Exam Tips
- Show first 4–5 iterations of Bresenham for a small line.
- Use symmetry to compute just one octant of a circle.
- Mention ET/AET for polygon fill with a small sketch.

## Practice Questions
1. Derive Bresenham’s decision parameter update for slope 0 < m < 1.
2. Implement midpoint circle algorithm and list the pixel coordinates for r = 5.
3. Explain ET/AET with an example concave polygon.
4. Contrast DDA vs Bresenham in terms of performance and accuracy.
