---
title: "Diffusion Transformers with Representation Autoencoders"
type: source
status: done
date: 2026-08-26
source_kind: paper
tier: A
venue: "ICLR"
year: 2026
authors: ["Zheng", "Ma", "Tong", "Xie"]
approx_citations: 80
doi: "10.48550/arXiv.2510.11690"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - topic/vae
  - topic/dimensionality-reduction
  - method/autoencoder
---

# Diffusion Transformers with Representation Autoencoders

Zheng, Ma, Tong & Xie (NYU), *ICLR* 2026 (arXiv:2510.11690). Replaces the SD-VAE latent of
Diffusion Transformers with a **Representation Autoencoder (RAE)** — a *frozen* pretrained
vision encoder (DINOv2 / SigLIP2 / MAE) plus a trained ViT decoder — and shows high-dimensional
semantic tokens are both reconstructable and diffusible once DiT width, noise schedule, and
decoder robustness are matched to token dimension.

## Summary

Latent DiTs still encode pixels with the 2022 SD-VAE: a heavy convolutional bottleneck, ~4
channels at `f=8`, trained only to reconstruct. The paper argues that design is the leftover
bottleneck — outdated backbone, low-capacity codes, weak semantics — while DINO / SigLIP / MAE
already give structured visual tokens. Two folk assumptions block using those encoders as the
DiT latent: (i) semantic encoders cannot reconstruct pixels, and (ii) diffusion fails in
high-dimensional token spaces. RAE tests both. A frozen encoder plus a ViT decoder trained with
L1 + LPIPS + GAN beats SD-VAE reconstruction (rFID) and inherits the encoder's linear-probe
accuracy (~84% vs ~8%). Standard DiT then fails on those tokens until three fixes: **width ≥
token dim** (Theorem 1: Gaussian noise fills the ambient space), a **dimension-dependent
schedule shift**, and **noise-augmented decoder** training so the decoder sees a continuous
latent. A shallow-wide DDT head (`DiT^DH`) scales width without quadratic backbone cost.
ImageNet: unguided gFID **1.51** at 256, **1.13** with AutoGuidance at 256 and 512.

Citation indexes still lag (OpenAlex 0 on the arXiv DOI). Estimate ~80 from ICLR 2026 uptake
plus the official repo `bytetriper/RAE` (~2000 GitHub stars, ~90 forks) and follow-ups such as
Scale-RAE.

## Key claims / results

- **Frozen semantic encoders reconstruct.** Table 1: MAE-B rFID **0.16**, DINOv2-B **0.49**,
  SigLIP2-B **0.53** vs SD-VAE **0.62** on ImageNet-val. ViT-B decoder already beats SD-VAE at
  ~14× fewer decoder GFLOPs; ViT-XL is ~⅓ the cost. Encoder size (DINOv2-S/B/L) barely moves
  rFID. Linear probe: DINOv2-B **84.5%** vs SD-VAE **8.0%**.
- **Off-the-shelf DiT does not work.** Table 2: DiT-S gFID 215.76 on RAE vs 51.74 on SD-VAE;
  DiT-XL 23.08 vs 7.13. Single-image overfitting (Fig. 3, Table 3) succeeds only when hidden
  width `d` ≥ token dim `n` (e.g. 768 for DINOv2-B). Extra depth at `d < n` does not help.
- **Theorem 1.** For flow-matching velocity `v = ε − x` with `xt = (1−t)x + tε`, a DiT whose
  width is `d < n` cannot represent the unique minimizer; the loss is bounded below by the tail
  eigenvalues of `Cov(ε − x)`. Noise turns a low-ID manifold into a full-rank support.
- **Schedule shift and noisy decoding.** Dimension-dependent shift (Esser-style, base `n=4096`,
  `m` = tokens × channels) cuts DiT-XL gFID 23.08 → **4.81**. Training the decoder on
  `z + n`, `n ~ N(0, σ²I)` with stochastic `σ`, then gives 4.81 → **4.28** gFID (rFID 0.49 →
  0.57). Combined recipe: 4.28 at 80 epochs, 2.39 at 720 — ~47× faster than SiT-XL and ~16×
  than REPA-XL to matched FID (Fig. 4).
- **`DiT^DH` (wide DDT head).** A 2-layer, 2048-d head on a standard DiT. DiT^DH-B beats
  DiT-XL at ~40% training FLOPs; DiT^DH-XL hits **2.16** FID at 80 epochs (Fig. 6, Table 6).
  The head *hurts* on SD-VAE (11.70 vs 7.13) and only partly helps on raw pixels (30.56 vs
  51.09) — high dimension without RAE structure is not enough (Tables 10–11).
- **SOTA ImageNet.** DiT^DH-XL + DINOv2-B, 800 epochs: unguided **1.51** / IS 242.9; with
  AutoGuidance **1.13** at 256. At 512, 400 epochs + guidance: **1.13**, ahead of EDM2's 1.25
  (Tables 7–8). Authors re-ran several VAE-DiT baselines with class-balanced 50-per-class FID
  (~0.1 worse than some published numbers).
- **Decoder-side 2× upsample.** `pd = 2 pe` reuses a 256-token 256-DiT to emit 512 images:
  gFID 1.61 vs 1.13 for a native 1024-token 512 model (Table 9).

## Methodology

- **RAE:** freeze `E` (default DINOv2-B, `pe=14`, `d=768` → 256 tokens at 256²). Train ViT
  decoder `D` (`pd = pe` by default) with `L1 + ω LPIPS + ωG λ GAN`. Optional noise
  augmentation `pn(z)` for generation. No KL, no VQ, no REPA-style alignment loss.
- **Diffusion:** LightningDiT / flow matching, patch size 1 (sequence length 256, same as
  SD-VAE DiT at `f=8`). Width ≥ `d`; schedule shifted by effective dimension
  `tokens × channels`. Class-conditional ImageNet, Euler 50-step gFID on 50k samples.
- **`DiT^DH`:** backbone `M` produces `zt`; shallow-wide head `H` predicts velocity from
  `(xt, zt, t)`. Default head: 2 layers, width 2048.
- **Encoders tried:** DINOv2-S/B/L, SigLIP2-B, MAE-B. DINOv2 wins generation even when MAE
  wins rFID (Appendix G.1).

## Related

- extends [[2006-hinton-deep-autoencoder]] — same reconstructive encoder/decoder skeleton, but
  the encoder is a *frozen* pretrained ViT and the code is overcomplete in channel dim, not a
  small jointly trained bottleneck
- contrasts [[2013-kingma-vae]] — drops the KL-to-prior / `N(μ,σ²)` latent; RAE tokens are
  deterministic encoder outputs (optionally noise-smoothed only at the decoder)
- introduces [[representation-autoencoder]] — frozen semantic encoder + trained decoder as the
  DiT latent, instead of a reconstruction-trained VAE
- contrasts [[choosing-latent-dimension]] — argues *against* the usual compressive `C≈4`
  bottleneck; capacity lives in token dim, not a swept latent width
- contrasts [[intrinsic-dimension-latent-sizing]] — even if the image manifold is low-ID,
  diffusion noise fills `R^n`, so DiT width must track ambient token dim (Theorem 1)
- contrasts [[2023-bricken-towards-monosemanticity]] — frozen semantic tokens for generation vs
  a post-hoc overcomplete sparse dictionary on frozen *LM* activations
- contrasts [[2025-chen-dc-ae]] — DC-AE raises spatial `f` (f64–f128); RAE keeps token count
  fixed and widens channels (grey until that PR merges)
- contrasts [[2025-kouzelis-eq-vae]] — EQ-VAE regularizes an existing VAE grid; RAE *replaces*
  the VAE (grey until that PR merges)
- contrasts [[2017-oord-vq-vae]] — continuous high-dim semantic tokens vs discrete codebook
  (grey until that PR merges)
- [[Sources MOC]]
- [[Autoencoder MOC]]
