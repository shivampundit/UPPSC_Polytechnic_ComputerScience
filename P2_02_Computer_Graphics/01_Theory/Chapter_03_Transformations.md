# Chapter 03: Basic and Composite Transformations

## 1. Introduction

Geometric transformations modify the position, size, orientation, or shape of objects. In computer graphics, transformations are represented as **matrices** operating on coordinate vectors, making them efficient to compose and apply.

---

## 2. Homogeneous Coordinates

Standard 2D transformations (rotation, scaling) are multiplicative, but **translation** is additive. Homogeneous coordinates unify all transformations as matrix multiplications.

**Mapping:**
- 2D point (x, y) → homogeneous (x, y, 1) using 3×3 matrices
- 3D point (x, y, z) → homogeneous (x, y, z, 1) using 4×4 matrices

This enables **composition** of any sequence of transformations via a single matrix multiplication.

---

## 3. 2D Transformations

### 3.1 Translation

Moves a point by offsets (tx, ty).

$$\begin{bmatrix} x' \\ y' \\ 1 \end{bmatrix} = \begin{bmatrix} 1 & 0 & t_x \\ 0 & 1 & t_y \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} x \\ y \\ 1 \end{bmatrix}$$

```
Before:         After T(3, 2):
  ┌─┐              ┌─┐
  │ │    ──→       │ │  (shifted right 3, up 2)
  └─┘              └─┘
(1,1)           (4,3)
```

### 3.2 Scaling

Scales relative to the origin by factors (sx, sy).

$$S(s_x, s_y) = \begin{bmatrix} s_x & 0 & 0 \\ 0 & s_y & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

| Scaling Type | Condition | Effect |
|:------------|:---------|:-------|
| Uniform | sx = sy | Preserves shape (proportional) |
| Non-uniform | sx ≠ sy | Stretches/compresses |
| sx or sy < 0 | Negative | Also reflects |
| sx = sy = 1 | Identity | No change |

### 3.3 Rotation

Rotates by angle θ about the origin (counterclockwise positive).

$$R(\theta) = \begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

```
Rotation by 90°:
  y                    y
  ↑  B(0,1)           ↑
  │  │                 │  A'(-1,0)──B'(0,0)
  │  │                 │
  │  A(0,0)──C(1,0)   │              C'(0,1)
  └───────→ x          └───────→ x
```

### 3.4 Reflection

| Reflection | Matrix | Effect |
|:-----------|:-------|:-------|
| About x-axis | diag(1, −1, 1) | y → −y |
| About y-axis | diag(−1, 1, 1) | x → −x |
| About origin | diag(−1, −1, 1) | (x,y) → (−x,−y) |
| About y = x | [[0,1,0],[1,0,0],[0,0,1]] | Swap x and y |
| About y = −x | [[0,−1,0],[−1,0,0],[0,0,1]] | Swap and negate |

```
Reflection about x-axis:        Reflection about y = x:
  y                               y
  ↑  △ (original)                 ↑      ◇ (reflected)
  │                               │    ╱
  ──────→ x                       │  ╱  y = x
  │                               │╱
  ↓  ▽ (reflected)                ◇───────→ x
                                 (original)
```

### 3.5 Shearing

Deforms shape by shifting coordinates proportionally.

| Shear | Matrix | Effect |
|:------|:-------|:-------|
| X-shear by a | [[1,a,0],[0,1,0],[0,0,1]] | x' = x + ay |
| Y-shear by b | [[1,0,0],[b,1,0],[0,0,1]] | y' = y + bx |

```
Original:        X-shear (a=1):
  ┌──┐           ╱──╱
  │  │          ╱  ╱
  │  │         ╱  ╱
  └──┘        ╱──╱
```

---

## 4. Composite Transformations

Transformations are combined by **multiplying their matrices**. Order matters — matrix multiplication is **not commutative**.

**Key principle:** Transformations are applied right to left: M = M₃ · M₂ · M₁ means M₁ is applied first.

### 4.1 Rotation About an Arbitrary Point (xr, yr)

To rotate about a point other than the origin:
1. **Translate** (xr, yr) to origin: T(−xr, −yr)
2. **Rotate** by θ: R(θ)
3. **Translate** back: T(xr, yr)

**Composite:** M = T(xr, yr) · R(θ) · T(−xr, −yr)

```
Step 1: Translate     Step 2: Rotate     Step 3: Translate back
  P → origin          Rotate at origin    Move back to (xr,yr)
  ●──→ ●              ● ──→ ●            ● ──→ ●
 (xr,yr) (0,0)       (0,0)  (0,0)       (0,0) (xr,yr)
```

### 4.2 Scaling About a Fixed Point (xf, yf)

1. Translate (xf, yf) to origin
2. Scale by (sx, sy)
3. Translate back

**Composite:** M = T(xf, yf) · S(sx, sy) · T(−xf, −yf)

### 4.3 Reflection About an Arbitrary Line y = mx + c

1. Translate line to pass through origin: T(0, −c)
2. Rotate line to align with x-axis: R(−θ) where θ = arctan(m)
3. Reflect about x-axis
4. Rotate back: R(θ)
5. Translate back: T(0, c)

### Transformation Order Summary

| Operation | Composite Matrix |
|:---------|:----------------|
| Rotate about (xr, yr) | T(xr,yr) · R(θ) · T(−xr,−yr) |
| Scale about (xf, yf) | T(xf,yf) · S(sx,sy) · T(−xf,−yf) |
| Reflect about y = mx + c | T(0,c) · R(θ) · Ref_x · R(−θ) · T(0,−c) |

---

## 5. 3D Transformations

All 3D transformations use **4×4 homogeneous matrices** operating on (x, y, z, 1) vectors.

### 5.1 3D Translation

$$T(t_x, t_y, t_z) = \begin{bmatrix} 1 & 0 & 0 & t_x \\ 0 & 1 & 0 & t_y \\ 0 & 0 & 1 & t_z \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

### 5.2 3D Scaling

$$S(s_x, s_y, s_z) = \begin{bmatrix} s_x & 0 & 0 & 0 \\ 0 & s_y & 0 & 0 \\ 0 & 0 & s_z & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

### 5.3 3D Rotation

Rotation about each principal axis:

| Axis | Rotation Matrix | Fixed Coordinates |
|:-----|:---------------|:-----------------|
| **X-axis** | Rotate in YZ plane | x unchanged |
| **Y-axis** | Rotate in XZ plane | y unchanged |
| **Z-axis** | Rotate in XY plane | z unchanged |

**Rotation about X-axis by θ:**
$$R_x(\theta) = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & \cos\theta & -\sin\theta & 0 \\ 0 & \sin\theta & \cos\theta & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

**Rotation about arbitrary axis:** Use **Rodrigues' rotation formula** — translate axis to pass through origin, align with a coordinate axis, rotate, then reverse.

### 5.4 3D Reflections

| Reflection Plane | Effect |
|:----------------|:-------|
| xy-plane | z → −z |
| xz-plane | y → −y |
| yz-plane | x → −x |
| Origin | (x,y,z) → (−x,−y,−z) |

### 5.5 3D Shearing

```
      ┌──┐          ╱──┐
      │  │   →     ╱  │    (x-shear along z)
      │  │        ╱  │
      └──┘       └──┘
```

Shearing in 3D adds proportional displacement along one axis based on another axis coordinate.

---

## 6. Coordinate Systems in Graphics

```
Object Space ──→ World Space ──→ Camera/Eye Space ──→ Clip Space ──→ Screen Space
  (Model          (World          (View              (Projection     (Viewport
   Transform)      coordinates)    Transform)          Transform)      Mapping)
```

| Coordinate System | Description |
|:-----------------|:-----------|
| **Object/Model Space** | Local coordinates of each object |
| **World Space** | Common scene coordinate system |
| **Camera/Eye Space** | Origin at camera, looking along −z |
| **Clip Space** | After projection; ready for clipping |
| **NDC (Normalized Device)** | [−1,1]³ or [0,1]³ after perspective divide |
| **Screen/Window Space** | Final pixel coordinates |

---

## 7. Properties of Transformations

| Property | Translation | Rotation | Scaling | Shear |
|:---------|:----------:|:--------:|:-------:|:-----:|
| Preserves distances | ✓ | ✓ | ✗ | ✗ |
| Preserves angles | ✓ | ✓ | Only if uniform | ✗ |
| Preserves parallel lines | ✓ | ✓ | ✓ | ✓ |
| Preserves area | ✓ | ✓ | ✗ | ✓ (if det=1) |
| Is affine | ✓ | ✓ | ✓ | ✓ |
| Matrix determinant | 1 | 1 | sx·sy | 1 |
| Inverse exists | ✓ (−tx,−ty) | ✓ (−θ) | ✓ (1/sx, 1/sy) | ✓ |
