---
title: "Deep Compression Autoencoder for Efficient High-Resolution Diffusion Models"
type: source
status: done
date: 2026-08-22
source_kind: paper
tier: A
venue: "ICLR"
year: 2025
authors: ["Chen", "Cai", "Chen", "Xie", "Yang", "Tang", "Li", "Lu", "Han"]
approx_citations: 215
doi: "10.48550/arXiv.2410.10733"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - topic/dimensionality-reduction
  - method/autoencoder
---

# Deep Compression Autoencoder for Efficient High-Resolution Diffusion Models

Chen, Cai, Chen, Xie, Yang, Tang, Li, Lu & Han (MIT / Tsinghua / NVIDIA), *ICLR* 2025
(arXiv:2410.10733). Pushes the **spatial compression ratio** of image autoencoders from the
usual f8 latent-diffusion default to **f32–f128** via residual space-to-channel shortcuts and
a three-phase high-resolution training recipe.

## Summary

Latent diffusion models (Rombach et al. 2022) hide pixel-space cost behind a pretrained
autoencoder. The community standard is an **f8** AE (H×W → H/8 × W/8); further token reduction
is then done on the diffusion side (patch size p). High-f autoencoders (f64, f128) would move
that compression into the AE, but SD-VAE-style stacks collapse: ImageNet-256 rFID jumps from
0.90 at f8 to 28.3 at f64. DC-AE treats that gap as an **optimization + resolution-transfer**
problem, not a capacity problem — extra downsample stages with the same total latent size still
lose to a plain space-to-channel reshape. Residual Autoencoding adds non-parametric
space-to-channel (encoder) / channel-to-space (decoder) shortcuts so the learned blocks only
fit residuals; Decoupled High-Resolution Adaptation then adapts the latent at high res without
an unstable full-model GAN. The resulting **deterministic** AEs (they drop the variational
posterior; it did not help) keep reconstruction usable at f64/f128 and speed DiT/UViT training
and inference by nearly 20× at matched or better FID.

## Key claims / results

- **High-f failure is optimization, not capacity.** Stacking SD-VAE stages and matching total
  latent size (raise C as spatial size falls) still cannot match f8 rFID — the added stages
  underperform a parameter-free space-to-channel map.
- **Residual Autoencoding closes the low-res gap.** Non-parametric shortcuts on downsample /
  upsample / mid blocks let modules learn residuals on space-to-channel features; ImageNet-256
  high-f rFID recovers.
- **High-f AEs pay a resolution generalization penalty.** An f64 model trained at 256² sees
  rFID 0.50 → 7.40 when tested at 1024²; f8 *improves* (0.51 → 0.19). Full high-res + GAN
  training is expensive and unstable.
- **Decoupled High-Resolution Adaptation** (phase 1 low-res full train → phase 2 high-res
  middle-layer latent adapt → phase 3 low-res decoder-head GAN refine) removes the penalty
  (memory 154 GB → 68 GB vs full 1024² training) without changing the latent in the GAN phase.
- **Reconstruction at f64/f128 becomes usable.** ImageNet-512 f64c128: SD-VAE rFID 16.84 vs
  DC-AE 0.22; f128c512: 100.74 vs 0.23. Similar gaps on FFHQ 1024² and MapillaryVistas 2048².
- **Shift compression into the AE, not the DiT patch embed.** At matched token count, UViT-S
  FID (w/ CFG) falls from 95.93 (SD-VAE-f8 p=8) → 35.96 (DC-AE-f64 p=1). UViT-H + DC-AE-f64
  is 17.9× train / 19.1× infer throughput vs SD-VAE-f8p2 on H100, FID 3.55 → 3.01.
- **f64 needs a larger denoiser** (more latent channels); UViT-S prefers f8, UViT-2B prefers
  f64. USiT-2B + DC-AE-f32 reaches ImageNet-512 FID 1.72 (w/ CFG).

## Methodology

- **Architecture:** SD-VAE-like encoder/decoder with EfficientViT blocks; **not** a VAE — they
  use a plain reconstructive AE after finding the KL term unhelpful. Spatial ratios f32 / f64 /
  f128 with latent channels raised so total latent volume stays comparable (e.g. f64c128,
  f128c512).
- **Residual shortcuts:** downsample: space-to-channel then channel-average to match 2C;
  upsample: channel-to-space then channel-duplicate. Mid-stage follows the same residual
  principle.
- **Training data:** ImageNet + SAM + MapillaryVistas + FFHQ for AEs (ImageNet-only for the
  ImageNet generation suite). Phase-3 GAN tunes only decoder heads on low-res images.
- **Downstream:** frozen AE + DiT / UViT / USiT (UViT + SiT sampler), patch size 1. Profiled
  on H100 (PyTorch train, TensorRT infer) vs SD-VAE-f8, Flux-VAE, SD3-VAE, Asymmetric VAE.

## Related

- extends [[2006-hinton-deep-autoencoder]] — same reconstructive bottleneck, now a *spatial*
  grid (H/f × W/f × C) sized for latent diffusion rather than a vector code for PCA-style DR
- contrasts [[2013-kingma-vae]] — they drop the variational posterior; the useful bottleneck
  is the spatial downsample ratio, not KL-to-prior
- contrasts [[2023-bricken-towards-monosemanticity]] — overcomplete sparse dictionary vs
  *deeper* spatial compression for generative efficiency
- extends [[2017-oord-vq-vae]] — same “AE as spatial tokenizer for a generative model” role,
  continuous residual latents instead of a discrete codebook (grey until that PR merges)
- introduces [[spatial-compression-autoencoder]] — f as a first-class AE design knob, with
  residual space-to-channel shortcuts and resolution-transfer training
- applies [[choosing-latent-dimension]] — holds total latent volume fixed while trading spatial
  size against channel count (f↑, C↑)
- [[Sources MOC]]
- [[Autoencoder MOC]]
