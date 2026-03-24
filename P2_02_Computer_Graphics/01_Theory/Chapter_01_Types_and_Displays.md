# Chapter 01: Types of Computer Graphics and Display Systems

## 1. Introduction to Computer Graphics

Computer graphics deals with the generation, manipulation, and display of images using computers. It bridges the gap between raw data and human visual perception, making complex information intuitive.

---

## 2. Types of Computer Graphics

### 2.1 Raster Graphics

Images are represented as a **rectangular grid of pixels** (picture elements), each storing color/intensity values in a **frame buffer**.

```
Pixel Grid (8×6 raster image, zoomed):
┌───┬───┬───┬───┬───┬───┬───┬───┐
│   │   │ ▓ │ ▓ │ ▓ │   │   │   │  Row 0
├───┼───┼───┼───┼───┼───┼───┼───┤
│   │ ▓ │   │   │   │ ▓ │   │   │  Row 1
├───┼───┼───┼───┼───┼───┼───┼───┤
│   │ ▓ │   │   │   │ ▓ │   │   │  Row 2
├───┼───┼───┼───┼───┼───┼───┼───┤
│   │ ▓ │ ▓ │ ▓ │ ▓ │ ▓ │   │   │  Row 3
├───┼───┼───┼───┼───┼───┼───┼───┤
│   │ ▓ │   │   │   │ ▓ │   │   │  Row 4
├───┼───┼───┼───┼───┼───┼───┼───┤
│   │ ▓ │   │   │   │ ▓ │   │   │  Row 5
└───┴───┴───┴───┴───┴───┴───┴───┘
(Letter "A" rendered as pixels)
```

**Characteristics:**
- Resolution-dependent: scaling causes **aliasing** (jagged edges)
- Ideal for photographs, complex scenes, photorealism
- Memory = Width × Height × Bits per pixel

### 2.2 Vector (Random-Scan) Graphics

Images are represented as **mathematical descriptions** of geometric primitives (lines, curves, polygons).

```
Vector Representation:
  Line(P1, P2)          Not stored pixel-by-pixel
  Circle(center, r)  →  but as mathematical objects
  Polygon(P1,P2,P3)     that can scale infinitely
```

**Characteristics:**
- Resolution-independent: scales without quality loss
- Sharp edges at any zoom level
- Ideal for CAD, technical drawing, fonts (TrueType/OpenType)
- Not suited for photographic images

### 2.3 Comparison Table

| Feature | Raster Graphics | Vector Graphics |
|:--------|:---------------|:---------------|
| **Storage** | Pixel grid (bitmap) | Mathematical equations |
| **Scaling** | Loses quality (aliasing) | Lossless at any scale |
| **File size** | Proportional to resolution | Proportional to complexity |
| **Editing** | Pixel-level | Object-level |
| **Realism** | Excellent (photographs) | Limited (geometric shapes) |
| **Speed** | Fast display (direct scan) | Requires rendering computation |
| **Formats** | BMP, PNG, JPEG, TIFF | SVG, EPS, PDF, AI |
| **Use cases** | Photos, games, video | CAD, logos, fonts, diagrams |

### 2.4 Interactive vs Non-Interactive Graphics

| Type | Description | Examples |
|:-----|:-----------|:---------|
| **Interactive** | User manipulates scene in real-time | Games, CAD, VR |
| **Non-Interactive** | Pre-rendered, no user control | Movies, print graphics |

---

## 3. Display Technologies

### 3.1 Cathode Ray Tube (CRT)

The foundational display technology. An **electron gun** fires a beam at a **phosphor-coated screen**, causing it to glow.

```
CRT Architecture:
  ┌─────────────────────────────────────────┐
  │ Electron  Focusing  Deflection   Screen │
  │   Gun     System     System     (Phosphor)│
  │   ●────→  [|||]  →  ╱ ╲  →    ░░░░░░░  │
  │                      ╲ ╱       ░░░░░░░  │
  │                    (H & V)     ░░░░░░░  │
  └─────────────────────────────────────────┘
```

**Key Parameters:**
- **Persistence:** Time phosphor continues to glow after beam moves away
- **Refresh rate:** Number of times screen is redrawn per second (typically 60-85 Hz)
- **Resolution:** Number of distinct points displayed (e.g., 1280×1024)

### 3.2 Modern Display Technologies

| Technology | Mechanism | Advantages | Disadvantages |
|:-----------|:----------|:-----------|:-------------|
| **LCD** | Liquid crystals modulate backlight | Thin, low power | Limited viewing angle, backlight bleed |
| **LED** | LED backlit LCD | Brighter, better contrast | Cost, local dimming needed |
| **OLED** | Organic LEDs emit light directly | Perfect blacks, fast response | Burn-in, cost |
| **AMOLED** | Active-matrix OLED | Thin, flexible, vivid | Lifespan concerns |
| **DLP** | Micro-mirror array reflects light | Projectors, cinema | Rainbow effect |
| **E-Paper** | Electrophoretic particles | Ultra-low power, daylight readable | Slow refresh, monochrome |

---

## 4. Random Scan vs Raster Scan Displays

### 4.1 Random Scan (Vector) Display

The electron beam is directed only to the parts of the screen where an image is drawn. It draws primitives from a **display list** (display file).

```
Display List:              Screen Result:
  MOVE_TO(10, 20)            ╱╲
  LINE_TO(50, 80)           ╱  ╲
  LINE_TO(90, 20)          ╱    ╲
  LINE_TO(10, 20)         ╱──────╲
                          (Triangle)
```

### 4.2 Raster Scan Display

The beam scans the **entire screen** systematically — left to right, top to bottom — reading pixel values from the frame buffer.

```
Raster Scanning Pattern:
  ──────────────→  (Scan line 1)
  ←─ ─ ─ ─ ─ ─ ─  (Horizontal retrace)
  ──────────────→  (Scan line 2)
  ←─ ─ ─ ─ ─ ─ ─  (Horizontal retrace)
  ──────────────→  (Scan line 3)
       ...
  ↑                (Vertical retrace back to top)
```

### 4.3 Comparison

| Feature | Random Scan | Raster Scan |
|:--------|:-----------|:-----------|
| **Drawing** | Only visible primitives | Entire screen scanned |
| **Line quality** | Smooth, sharp | Staircase effect (aliasing) |
| **Fill/color** | Difficult, limited | Full color, shading, textures |
| **Refresh** | Proportional to primitives count | Fixed (independent of scene) |
| **Cost** | Expensive | Inexpensive (modern standard) |
| **Flicker** | If too many primitives | If refresh rate too low |
| **Use** | Oscilloscopes, old CAD | All modern monitors |

---

## 5. Frame Buffer and Video Controller

### 5.1 Frame Buffer

A region of memory that stores the **color value of every pixel** on screen.

**Frame Buffer Size Calculation:**

$$\text{Buffer Size (bits)} = \text{Width} \times \text{Height} \times \text{Bits per Pixel (bpp)}$$

| Resolution | Color Depth | Calculation | Buffer Size |
|:-----------|:-----------|:------------|:------------|
| 640 × 480 | 8 bpp (256 colors) | 640 × 480 × 8 | 2.34 MB |
| 1024 × 768 | 24 bpp (True Color) | 1024 × 768 × 24 | 2.25 MB |
| 1920 × 1080 | 32 bpp (RGBA) | 1920 × 1080 × 32 | 7.91 MB |
| 3840 × 2160 (4K) | 32 bpp | 3840 × 2160 × 32 | 31.64 MB |

### 5.2 Double Buffering

```
Without Double Buffering:        With Double Buffering:
┌─────────┐                     ┌─────────┐  ┌─────────┐
│ Frame   │──→ Display          │ Front   │──→ Display
│ Buffer  │←── Draw (tearing!)  │ Buffer  │
└─────────┘                     └─────────┘
                                ┌─────────┐
                                │ Back    │←── Draw (hidden)
                                │ Buffer  │
                                └─────────┘
                                    SWAP when ready
```

- **Single buffer:** Drawing and display share the same buffer → **tearing artifacts**
- **Double buffer:** Draw to back buffer → swap to front when frame is complete → smooth display

### 5.3 Video Controller Architecture

```
┌──────────┐    ┌───────────┐    ┌──────────┐    ┌─────────┐
│  CPU/GPU │───→│ Frame     │───→│ Video    │───→│ Display │
│  writes  │    │ Buffer    │    │ Controller│    │ Monitor │
│  pixels  │    │ (VRAM)    │    │ (DAC/TMDS)│   │         │
└──────────┘    └───────────┘    └──────────┘    └─────────┘
```

The video controller reads the frame buffer at the refresh rate and generates timing signals (HSYNC, VSYNC) to synchronize with the display.

---

## 6. Color Models

| Model | Type | Components | Use |
|:------|:-----|:-----------|:----|
| **RGB** | Additive | Red, Green, Blue [0-255] | Displays, screens |
| **CMY/CMYK** | Subtractive | Cyan, Magenta, Yellow, Key(Black) | Printing |
| **HSV/HSB** | Perceptual | Hue, Saturation, Value | Color pickers, UI |
| **HSL** | Perceptual | Hue, Saturation, Lightness | Web (CSS) |
| **YCbCr** | Luma-Chroma | Y (luma), Cb, Cr (chroma) | Video compression |

**RGB Color Cube:**
```
        White (1,1,1)
         /|
        / |
  Blue /  | Yellow
 (0,0,1)  |  (1,1,0)
   |  /   | /
   | / Cyan|/ 
   |/  (0,1,1)
  Magenta     Green (0,1,0)
 (1,0,1) \  /
          \/
         Red (1,0,0)
   Black (0,0,0)
```

---

## 7. Scan Conversion

The process of converting geometric primitives (lines, circles, polygons defined mathematically) into their **pixel representations** on a raster display.

**Challenges:**
- **Aliasing:** Staircase/jagged edges due to discrete pixel grid
- **Accuracy:** Approximating continuous shapes with finite pixels
- **Speed:** Must process millions of pixels per frame

**Anti-aliasing Techniques:**

| Technique | Method | Quality | Cost |
|:----------|:-------|:--------|:-----|
| **Supersampling** | Render at higher resolution, downsample | High | Very high |
| **Multisampling (MSAA)** | Multiple samples per pixel for edges only | Good | Moderate |
| **Post-process (FXAA)** | Apply filter to final image | Acceptable | Low |
| **Temporal AA** | Blend across multiple frames | Excellent | Moderate |

---

## 8. Graphics Pipeline Overview

The rendering pipeline transforms 3D scene data into a 2D image on screen.

```
┌─────────────┐   ┌──────────────┐   ┌────────────┐   ┌──────────────┐
│ Application │──→│  Geometry    │──→│Rasterization│──→│  Fragment    │
│ (scene data)│   │ Processing   │   │ (scan conv) │   │ Operations   │
└─────────────┘   └──────────────┘   └────────────┘   └──────────────┘
                   • Model transform    • Pixel gen     • Shading
                   • View transform     • Interpolation • Texturing
                   • Projection         • Z values      • Blending
                   • Clipping                           • Depth test
                                                        ↓
                                               ┌──────────────┐
                                               │ Frame Buffer │
                                               │   → Display  │
                                               └──────────────┘
```

