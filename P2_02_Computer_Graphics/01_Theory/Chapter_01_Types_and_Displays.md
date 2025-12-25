# Chapter 01: Types and Displays

## Objectives
- Distinguish vector (random scan) and raster graphics.
- Explain display devices and refresh mechanisms.
- Compute frame buffer size from resolution and color depth.
- Describe the role of the video controller and scan conversion.

## Theory

### Types of Computer Graphics
- Raster graphics: Image stored as a grid of pixels (frame buffer). Strengths: realism, photographs; Weakness: scaling leads to aliasing.
- Vector/Random-scan graphics: Draws primitives (lines/curves) directly via deflection instructions; crisp lines, resolution-independent, suited for CAD.
- Interactive vs Non-interactive: Real-time manipulation vs static rendering.

### Display Technologies
- CRT: Electron beam scans phosphor-coated screen; includes horizontal and vertical retrace; persistence and refresh required.
- LCD/LED/OLED: Matrix of pixels with active backlight (LCD) or emissive diodes (LED/OLED); refresh rate (Hz) affects motion smoothness.
- DLP/Projectors: Micro-mirror array modulates light.

### Random Scan (Vector Display)
- Beam is directed along specified line segments; produces sharp lines; limited fill; suited for wireframes.
- Requires display list of primitives; refresh cycles redraw all primitives to avoid flicker.

### Raster Scan
- Beam scans pixel rows left-to-right, top-to-bottom; image formed from frame buffer contents.
- Key parameters: resolution (e.g., 1920×1080), color depth (bits per pixel, e.g., 24 bpp for True Color), refresh rate (60–240 Hz).

### Frame Buffer
- Stores pixel intensities/colors; size = width × height × bpp.
- Example: 1024×768 at 24 bpp → 1024×768×24 ≈ 18,874,368 bits ≈ 2.25 MB.
- Double buffering uses two buffers (front/back) to eliminate tearing.

### Video Controller (Display Adapter)
- Reads frame buffer, generates timing signals (HSYNC/VSYNC), and drives the display.
- May include hardware acceleration (GPU), DAC (for analog), and scan-out engine.

### Scan Conversion Overview
- Converts vector primitives (lines, polygons, curves) to raster pixels.
- Challenges: Aliasing (staircase edges). Solutions: Anti-aliasing (supersampling, multisampling, filtering).

### Color Models (Brief)
- RGB: Additive; device-dependent; common for displays.
- CMY/CMYK: Subtractive; printing.
- HSV/HSL: Perceptual models for UI tools.

### Graphics Pipeline (High-level)
Application → Geometry (transformations, clipping) → Rasterization → Fragment operations (shading, blending) → Frame buffer → Display.

## Key Terms
- Raster, Vector, Refresh rate, Frame buffer, Double buffering, Aliasing, Anti-aliasing, HSYNC/VSYNC, Color depth.

## Quick Revision
- Raster = pixels; Vector = primitives.
- Frame buffer size ∝ resolution × bpp.
- Double buffering prevents tearing.
- Higher refresh → smoother motion.

## Exam Tips
- Always state assumptions (resolution, bpp) before memory calculations.
- Contrast raster vs vector with 2–3 crisp points.
- Mention aliasing and anti-aliasing in scan conversion answers.

## Practice Questions
1. Compare raster and random scan displays with two applications each.
2. Calculate frame buffer size for 1280×1024 at 32 bpp. Extend to double buffering.
3. Explain tearing and how double buffering mitigates it.
4. Describe the role of a video controller in a raster system.
5. Outline the graphics pipeline stages with a neat sketch.
