# Chapter 3: Image Restoration

## Degradation Model

Image degradation can be modeled as:

$$g(x,y) = h(x,y) * f(x,y) + \eta(x,y)$$

In the frequency domain:

$$G(u,v) = H(u,v) \cdot F(u,v) + N(u,v)$$

Where:
- $f(x,y)$ = original undegraded image
- $h(x,y)$ = degradation function (PSF — Point Spread Function)
- $\eta(x,y)$ = additive noise
- $g(x,y)$ = observed degraded image

```
Original f(x,y) ──→ [Degradation h] ──→ (+) ──→ Degraded g(x,y)
                                          ↑
                                     Noise η(x,y)
```

**Goal of restoration:** Estimate $\hat{f}(x,y)$ given $g(x,y)$ and knowledge (or estimates) of $h$ and $\eta$.

---

## Noise Models

| Noise Type | PDF | Characteristics | Sources |
|---|---|---|---|
| **Gaussian** | $p(z) = \frac{1}{\sigma\sqrt{2\pi}}e^{-(z-\mu)^2/2\sigma^2}$ | Bell curve; most common model | Electronic circuits, sensors |
| **Rayleigh** | $p(z) = \frac{2}{b}(z-a)e^{-(z-a)^2/b}$ for $z \geq a$ | Skewed right | Range imaging |
| **Erlang (Gamma)** | $p(z) = \frac{a^bz^{b-1}}{(b-1)!}e^{-az}$ | Skewed right, parameterized | Laser imaging |
| **Exponential** | $p(z) = ae^{-az}$ for $z \geq 0$ | Special case of Erlang (b=1) | — |
| **Uniform** | $p(z) = \frac{1}{b-a}$ for $a \leq z \leq b$ | Flat distribution | Quantization noise |
| **Salt-and-pepper** (Impulse) | $p(z) = P_s$ at max, $P_p$ at min | Random black and white pixels | Bit errors, faulty pixels |

### Visual Noise Appearance

```
Gaussian:            Salt-and-Pepper:       Periodic:
┌─────────────┐     ┌─────────────┐        ┌─────────────┐
│ ░▒░░▒░░▒░░▒ │     │ ██ ░    ██  │        │ ═══   ═══   │
│ ▒░░░▒░▒░░▒░ │     │    ██ ░ ░   │        │    ═══   ═══│
│ ░▒░▒░░░▒░░░ │     │ ░ ░   ██ ██ │        │ ═══   ═══   │
│ ░░▒░░▒░▒░▒░ │     │ ██ ░ ░    ░ │        │    ═══   ═══│
└─────────────┘     └─────────────┘        └─────────────┘
 (random grain)      (random B&W dots)      (regular pattern)
```

---

## Spatial Domain Filters for Restoration

### Mean Filters

| Filter | Formula | Effect |
|---|---|---|
| **Arithmetic mean** | $\hat{f}(x,y) = \frac{1}{mn}\sum_{(s,t) \in S_{xy}} g(s,t)$ | Smooths Gaussian noise; blurs |
| **Geometric mean** | $\hat{f}(x,y) = \left[\prod_{(s,t)} g(s,t)\right]^{1/mn}$ | Better at preserving detail than arithmetic |
| **Harmonic mean** | $\hat{f}(x,y) = \frac{mn}{\sum_{(s,t)} 1/g(s,t)}$ | Good for salt noise; fails for pepper |
| **Contra-harmonic mean** | $\hat{f}(x,y) = \frac{\sum g(s,t)^{Q+1}}{\sum g(s,t)^Q}$ | Q > 0: eliminates pepper; Q < 0: eliminates salt |

### Order-Statistics Filters

| Filter | Description | Best For |
|---|---|---|
| **Median** | Middle value of sorted neighborhood | Salt-and-pepper noise |
| **Max** | Maximum value in neighborhood | Pepper noise (dark spots) |
| **Min** | Minimum value in neighborhood | Salt noise (bright spots) |
| **Midpoint** | $\frac{\max + \min}{2}$ | Gaussian and uniform noise |
| **Alpha-trimmed mean** | Trim $d$ highest and $d$ lowest, average rest | Combined Gaussian + salt-and-pepper |

### Adaptive Filters

#### Adaptive Local Noise Reduction

Adjusts filtering based on local statistics:

$$\hat{f}(x,y) = g(x,y) - \frac{\sigma_\eta^2}{\sigma_L^2}[g(x,y) - m_L]$$

Where $\sigma_\eta^2$ = noise variance, $\sigma_L^2$ = local variance, $m_L$ = local mean.

- If $\sigma_L^2 \gg \sigma_\eta^2$: edge region → minimal filtering (preserve detail)
- If $\sigma_L^2 \approx \sigma_\eta^2$: flat region → maximum filtering (smooth noise)

#### Adaptive Median Filter

Increases window size until median is not an extreme value, preventing impulse noise from being the output.

```
Algorithm:
1. Start with window size S_min (e.g., 3×3)
2. Compute z_min, z_med, z_max in window
3. If z_min < z_med < z_max:
     If z_min < z_xy < z_max: output z_xy
     Else: output z_med
4. Else: increase window size
5. If window > S_max: output z_med
```

---

## Frequency Domain Restoration

### Band-Reject Filters

Remove frequency components in a band (useful for periodic noise):

**Ideal Band-Reject:** $H(u,v) = 0$ for $D_0 - W/2 \leq D \leq D_0 + W/2$; 1 otherwise.

**Butterworth Band-Reject:**
$$H(u,v) = \frac{1}{1 + \left[\frac{D \cdot W}{D^2 - D_0^2}\right]^{2n}}$$

### Band-Pass Filters

$$H_{BP}(u,v) = 1 - H_{BR}(u,v)$$

Passes only the frequency band — useful for isolating periodic noise for analysis.

### Notch Filters

Reject frequencies at specific points (not entire bands). Each notch must appear in conjugate pairs due to DFT symmetry.

**Notch Reject:**
$$H(u,v) = \prod_{k=1}^{Q} \frac{1}{1 + [D_{0k}/D_k(u,v)]^{2n}} \cdot \frac{1}{1 + [D_{0k}/D_{-k}(u,v)]^{2n}}$$

**Optimum Notch Filter:** Extract noise pattern using band-pass, then subtract weighted noise from degraded image.

---

## Inverse Filtering

Simplest frequency domain restoration:

$$\hat{F}(u,v) = \frac{G(u,v)}{H(u,v)} = F(u,v) + \frac{N(u,v)}{H(u,v)}$$

**Problem:** Where $H(u,v) \approx 0$, the noise term $N/H$ is amplified enormously.

**Practical fix:** Limit restoration to frequencies where $|H|$ is above a threshold (radially limited inverse filter).

---

## Wiener Filtering (Minimum Mean Square Error)

Balances deconvolution with noise suppression:

$$\hat{F}(u,v) = \left[\frac{H^*(u,v)}{|H(u,v)|^2 + S_\eta(u,v)/S_f(u,v)}\right] G(u,v)$$

Where:
- $H^*$ = complex conjugate of $H$
- $S_\eta$ = power spectrum of noise
- $S_f$ = power spectrum of undegraded image

**Simplified (constant K):**
$$\hat{F}(u,v) = \frac{H^*(u,v)}{|H(u,v)|^2 + K} G(u,v)$$

| SNR | Effect |
|---|---|
| High SNR (K small) | Approaches inverse filter — more sharpening |
| Low SNR (K large) | More smoothing — suppresses noise |
| K = 0 | Pure inverse filter |

### Comparison of Restoration Methods

| Method | Requires | Handles Noise | Quality |
|---|---|---|---|
| Inverse filter | $H(u,v)$ | Poorly — amplifies noise | Poor if noisy |
| Wiener filter | $H$, noise/signal power spectra | Well — balances restoration and noise | Good — optimal in MSE sense |
| Constrained LS | $H$, noise variance and mean | Well | Good |
| Spatial filters | Nothing (non-parametric) | Well for specific noise types | Moderate |
