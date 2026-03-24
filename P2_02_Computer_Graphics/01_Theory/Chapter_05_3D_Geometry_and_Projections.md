# Chapter 05: 3D Geometry, Representation, and Projections

## 1. Introduction

Three-dimensional graphics extends 2D concepts to represent objects with depth. This chapter covers 3D geometric primitives, representation schemes, the 3D viewing pipeline, and projection types.

---

## 2. 3D Geometric Primitives

| Primitive | Description | Use |
|:----------|:-----------|:----|
| **Point** | Position (x, y, z) | Vertices, markers |
| **Line Segment** | Connects two 3D points | Wireframes, edges |
| **Triangle** | Three vertices forming a planar face | Most common rendering primitive |
| **Polygon** | N vertices forming a planar face | Modeling faces |
| **Polyhedron** | Collection of polygons forming a closed 3D shape | Solid objects |
| **Parametric Curve** | P(t) for t ∈ [0,1] | Smooth curves in 3D |
| **Parametric Surface** | S(u,v) for u,v ∈ [0,1] | Curved surfaces |

---

## 3. 3D Object Representation

### 3.1 Wireframe Representation

Stores only **vertices and edges** — no surface information.

```
Wireframe Cube:
      E────────F
     ╱│       ╱│
    ╱ │      ╱ │
   H────────G  │
   │  A─────│──B
   │ ╱      │ ╱
   │╱       │╱
   D────────C
```

| Advantage | Disadvantage |
|:----------|:------------|
| Simple storage | No surface/volume information |
| Fast rendering | Ambiguous (Necker cube illusion) |
| Easy editing | Cannot perform hidden surface removal |

### 3.2 Surface Representation (Boundary Representation / B-Rep)

Stores **vertices, edges, and faces** — the complete boundary description.

```
Cube B-Rep:
  Vertices: 8 points
  Edges: 12 line segments
  Faces: 6 quadrilaterals (or 12 triangles)
  
  Euler's Formula: V - E + F = 2
  For cube: 8 - 12 + 6 = 2 ✓
```

**Polygon Meshes:** Approximate curved surfaces using collections of polygons (triangles are preferred for rendering).

| Mesh Type | Description |
|:----------|:-----------|
| Triangle mesh | Universally supported by GPUs |
| Quad mesh | Used in subdivision surfaces |
| Triangle strip | Shares edges — compact representation |
| Triangle fan | Shares one vertex — good for cones/circles |

### 3.3 Solid Modeling

#### Constructive Solid Geometry (CSG)

Builds complex objects by combining simple primitives using **Boolean operations**.

```
CSG Example:
  Cube ∪ Sphere = Rounded cube (union)
  Cube ∩ Sphere = Lens shape (intersection)
  Cube − Sphere = Cube with spherical hole (difference)

       ┌──┐    ╭──╮         ┌──╮
       │  │  ∪ │  │    =    │  │   (Union)
       └──┘    ╰──╯         └──╯

       ┌──┐    ╭──╮         ╭─╮
       │  │  ∩ │  │    =    │ │    (Intersection)
       └──┘    ╰──╯         ╰─╯

       ┌──┐    ╭──╮         ┌─╮
       │  │  − │  │    =    │  ╯   (Difference)
       └──┘    ╰──╯         └──┘
```

CSG stores objects as a **binary tree** of operations — useful for CAD.

### 3.4 Representation Comparison

| Feature | Wireframe | B-Rep | CSG |
|:--------|:---------:|:-----:|:---:|
| Surface info | ✗ | ✓ | ✓ |
| Volume info | ✗ | ✗ | ✓ |
| Rendering speed | Fast | Moderate | Slow (needs conversion) |
| Editing flexibility | Limited | Good | Excellent |
| Storage | Minimal | Moderate | Compact |
| Hidden surface removal | ✗ | ✓ | ✓ |
| Boolean operations | ✗ | Complex | Native |

---

## 4. 3D Viewing Pipeline

The process of converting 3D world objects to a 2D image on screen:

```
Model          World          Camera/Eye       Clip           NDC            Screen
Space   ───→  Space   ───→   Space     ───→   Space  ───→   Space  ───→    Space
      Model        View           Projection       Perspective     Viewport
      Transform    Transform      Transform        Divide          Mapping
```

### 4.1 View Transform (Camera Setup)

Defined by:
- **Eye/Camera position** (eye point)
- **Look-at point** (center of interest)
- **Up vector** (defines camera orientation)

These define a new coordinate system (u, v, n) at the camera position:
- **n** = normalized(eye − lookat) — view direction (into screen)
- **u** = normalized(up × n) — right direction
- **v** = n × u — camera's up direction

### 4.2 Projection Transform

Maps 3D camera-space coordinates to 2D (with depth preserved for hidden surface removal).

---

## 5. Projection Types

### 5.1 Parallel (Orthographic) Projection

Projects points along **parallel lines** (no perspective foreshortening).

```
Orthographic Projection:
  Object:        Projected:
   ╱──╲            │──│
  ╱    ╲           │  │
 │      │    →     │  │
 │      │          │  │
  ╲    ╱           │  │
   ╲──╱            │──│
(Depth is ignored — parallel lines stay parallel)
```

$$x_p = x, \quad y_p = y \quad \text{(simply drop z)}$$

| Property | Value |
|:---------|:------|
| Parallel lines | Preserved |
| Distances | Preserved (on projection plane) |
| Foreshortening | None |
| Use | Engineering drawings, CAD, architectural plans |

### 5.2 Oblique Parallel Projection

Projection direction is **not perpendicular** to the projection plane.

| Type | Angle (α) | Foreshortening factor | Properties |
|:-----|:---------|:--------------------:|:-----------|
| **Cavalier** | 45° | 1 (full length) | Depth lines full size — looks distorted |
| **Cabinet** | 63.4° | 0.5 (half length) | More realistic depth appearance |

```
Cavalier:              Cabinet:
  ╱───────┐             ╱────┐
 ╱       ╱│            ╱    ╱│
╱───────╱ │           ╱────╱ │
│       │ ╱           │    │╱
│       │╱            │    │
└───────┘             └────┘
(full depth)         (half depth)
```

### 5.3 Perspective Projection

Projects points along lines that **converge to a center of projection (COP)** — the viewpoint. Objects farther away appear smaller.

**Simple perspective (COP at origin, projection plane at z = d):**

$$x_p = x \cdot \frac{d}{z}, \quad y_p = y \cdot \frac{d}{z}$$

```
Perspective Projection (one-point):
        ╱──────────╲
       ╱            ╲
      ╱   Vanishing  ╲
     ╱    Point ●     ╲
    ╱─────┬─────┬──────╲
          │     │
          │     │
  (Parallel lines converge to vanishing point)
```

### 5.4 Vanishing Points

| Type | Condition | Vanishing Points | Use |
|:-----|:---------|:----------------:|:----|
| **1-point** | One axis recedes | 1 | Corridors, roads |
| **2-point** | Two axes recede | 2 | Buildings (corner view) |
| **3-point** | All axes recede | 3 | Skyscraper looking up/down |

### 5.5 Projection Comparison

| Feature | Orthographic | Oblique | Perspective |
|:--------|:----------:|:-------:|:-----------:|
| Parallel lines preserved | ✓ | ✓ | ✗ (converge) |
| Depth perception | None | Some | Strong |
| Foreshortening | None | Partial | Full |
| Measurements accurate | ✓ | Partial | ✗ |
| Realism | Low | Moderate | High |
| Computation | Simple | Moderate | Complex |

---

## 6. View Volumes and Clipping in 3D

### 6.1 Parallel Projection View Volume

A **rectangular parallelepiped** (box):
```
  ┌──────────────────┐
  │    ┌────────┐    │
  │    │  near  │    │  → clip objects outside this box
  │    │  plane │    │
  │    └────────┘    │
  │      far plane   │
  └──────────────────┘
```

### 6.2 Perspective Projection View Volume (Frustum)

A **truncated pyramid** between near and far planes:
```
  Eye ╲                ╱
       ╲    Near      ╱
        ╲ ┌──────┐  ╱
         ╲│      │╱
          └──────┘
           ╲    ╱
            ╲  ╱    Far
         ┌──────────┐
         │          │
         └──────────┘
```

After the projection transformation, this frustum maps to a **canonical cube** (NDC: [-1,1]³), enabling efficient clipping using standard 2D algorithms extended to 3D.

---

## 7. Depth (Z-Buffer) Considerations

The projection transformation preserves **relative depth** (z-values) for hidden surface removal. However, perspective projection maps z **non-linearly**:

| Near plane distance | Far plane distance | Precision |
|:-------------------|:------------------|:----------|
| Close to 0 | Very far | Poor (z-fighting) |
| Moderate | Reasonable far | Good |

**Best practice:** Keep the near plane as far as possible and far plane as close as possible to maximize depth buffer precision.
