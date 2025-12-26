# Flowcharts Summary

## Histogram Equalization (HE)
1) Compute histogram h(r) for grayscale image.
2) Compute normalized histogram p(r) and CDF S(r) = Σ p(r).
3) Map each pixel r → s = round((L−1)·S(r)).
4) Produce equalized image.

## CLAHE
1) Divide image into tiles.
2) For each tile: compute hist; clip at limit; redistribute excess.
3) Compute tile CDF maps; apply to tile.
4) Bilinear interpolate across tiles to avoid seams.

## Homomorphic Filtering
1) y = ln(f+ε).
2) Transform to frequency; apply HPF to attenuate low-freq illumination.
3) Inverse transform to spatial; z = exp(y_filt).
4) Normalize/clip output.

## Wiener Restoration
1) Estimate PSF h and SNR (S_n/S_f).
2) Compute H(u,v); form Wiener filter W = H*/(|H|^2 + S_n/S_f).
3) F̂ = W·G; inverse transform; take real part.
4) Tune SNR for best balance.

## Otsu Thresholding
1) Compute histogram and probabilities p(i).
2) For t=0..L−1: compute ω0, ω1, μ0, μ1; σ_b^2 = ω0ω1(μ0−μ1)^2.
3) Choose t maximizing σ_b^2.
4) Threshold image to binary.

## Canny Edge Detection
1) Gaussian smoothing (σ).
2) Gradient (Gx,Gy) → magnitude and direction.
3) Non-maximum suppression.
4) Double thresholds (T_low, T_high).
5) Hysteresis tracking; output thin edges.

## Watershed with Markers
1) Compute gradient magnitude.
2) Define markers (FG/BG) via seeds or morphology.
3) Apply watershed constrained by markers.
4) Post-process with opening/closing to refine borders.

## JPEG Compression Pipeline
1) RGB→YCbCr; optional chroma subsampling.
2) Partition into 8×8 blocks.
3) 2D-DCT per block.
4) Quantize using Q-matrix (quality factor).
5) Zig-zag scan; run-length encode zeros.
6) Entropy coding (Huffman/Arithmetic).
7) Package into bitstream.
