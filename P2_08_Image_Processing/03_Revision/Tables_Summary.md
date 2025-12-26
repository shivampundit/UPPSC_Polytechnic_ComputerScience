# Tables Summary

## Filters: Spatial vs Frequency vs Nonlinear
| Category | Examples | Strengths | Weaknesses | Typical Use |
|---|---|---|---|---|
| Spatial linear | Mean/Box, Gaussian, Laplacian, LoG | Simple, fast (separable) | Blur edges (low-pass), ringing (high-pass) | Denoising, edge detection |
| Nonlinear | Median, Bilateral | Preserve edges (median for impulses) | Slower, parameters sensitive | Salt-pepper removal, edge-preserving smooth |
| Frequency | Ideal/BW/Gaussian LPF/HPF | Global control, precise frequency shaping | Ringing (ideal/BW), design choices | Restoration, illumination separation |

## Frequency Filters
| Filter | Transfer H(u,v) | Notes |
|---|---|---|
| Ideal LPF | 1 if D≤D0 else 0 | Sharp cutoff → ringing |
| Butterworth LPF | 1/(1+(D/D0)^(2n)) | n controls slope |
| Gaussian LPF | exp(−D^2/2σ^2) | No ringing, smooth |
| Ideal HPF | 0 if D≤D0 else 1 | Amplifies noise |
| Butterworth HPF | 1 − LPF | Tunable transition |
| Gaussian HPF | 1 − LPF | Mild ringing |

## Restoration Filters
| Method | Formula (frequency domain) | Pros | Cons |
|---|---|---|---|
| Inverse | F̂ = G/H | Simple | Noise blow-up near H≈0 |
| Wiener | F̂ = (|H|^2/(|H|^2+S_n/S_f))·G/H | Noise-aware | Needs SNR estimate |
| Constrained LS | F̂ = (H*G)/( |H|^2 + γ|P|^2 ) | Stabilized inverse | Choose γ, P |

## Thresholding and Edge Detection
| Method | Idea | Parameters | Pros | Cons |
|---|---|---|---|---|
| Otsu | Max inter-class variance | None | Fast, global | Fails on non-bimodal |
| Adaptive | Local thresholds | Window size | Handles lighting changes | Sensitive to noise |
| Canny | Smooth→grad→NMS→double T→hysteresis | σ, T_low, T_high | Good localization, low false | Param tuning |

## Segmentation Approaches
| Method | Data Model | Output | When to Use |
|---|---|---|---|
| k-means | Hard clusters | Centroids + labels | Simple, fast |
| GMM/EM | Mixture of Gaussians | Means, covariances | Soft clusters, flexible |
| Watershed (markers) | Gradient basins | Regions | Touching-object separation |
| Region Growing | Similarity from seeds | Regions | Homogeneous regions |

## Compression Standards
| Standard | Type | Transform | Entropy | Notes |
|---|---|---|---|---|
| PNG | Lossless | Predict + filters | DEFLATE | Text/graphics, transparency |
| JPEG (Baseline) | Lossy | 8×8 DCT | Huffman/Arithmetic | Blocking artifacts at low bitrates |
| JPEG2000 | Lossless/Lossy | DWT (5/3, 9/7) | Bitplane (EBCOT) | Scalability, fewer blocking |
| WebP | Lossy/Lossless | Intra prediction + transform | Context-adaptive | Modern web images |
| AVIF | Lossy/Lossless | AV1 intra | Context-adaptive | Very efficient, HDR support |

## Features and Classifiers
| Feature | Captures | Invariance | Typical Classifier |
|---|---|---|---|
| Chain code | Boundary steps | Rotation/scale via normalization | k-NN |
| Fourier descriptors | Shape frequency | Scale/rotation via normalization | SVM |
| Hu moments | Region invariants | T, R, S | SVM/Tree |
| GLCM | Texture co-occurrence | Limited | SVM/Tree |
| LBP | Local binary patterns | Rotation-invariant variants | SVM/k-NN |
| Gabor | Oriented textures | Scale/orientation sets | SVM |
| HOG | Gradient structure | Illumination robustness | SVM |

## Quality Metrics
| Metric | Formula | Range | Notes |
|---|---|---|---|
| MSE | (1/N) Σ (x−x̂)^2 | ≥0 | Lower is better |
| PSNR | 10 log10(MAX^2/MSE) | 0–∞ dB | Higher is better |
| SSIM | [(2μ_xμ_y+C1)(2σ_xy+C2)]/[(μ_x^2+μ_y^2+C1)(σ_x^2+σ_y^2+C2)] | −1..1 | Structural similarity |

## HE vs CLAHE
| Aspect | HE | CLAHE |
|---|---|---|
| Domain | Global | Local tiles |
| Contrast | Strong, may overdo | Controlled via clip limit |
| Noise | Can amplify | Reduced amplification |
| Use-cases | Uniform lighting | Non-uniform illumination |
