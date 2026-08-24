---
title: "EQ-VAE: Equivariance Regularized Latent Space for Improved Generative Image Modeling"
type: source
status: done
date: 2026-08-24
source_kind: paper
tier: A
venue: "ICML"
year: 2025
authors: ["Kouzelis", "Kakogeorgiou", "Gidaris", "Komodakis"]
approx_citations: 40
doi: "10.48550/arXiv.2502.09509"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - topic/vae
  - topic/dimensionality-reduction
  - method/autoencoder
  - method/vae
---

# EQ-VAE: Equivariance Regularized Latent Space for Improved Generative Image Modeling

Kouzelis, Kakogeorgiou, Gidaris & Komodakis (Archimedes / NTUA / valeo.ai / University of Crete),
*ICML* 2025 (PMLR 267:31648–31666; arXiv:2502.09509). Fine-tunes existing image autoencoders
so their **spatial latents are equivariant** to scale and rotation — a few-epoch objective
change, not a new architecture — and shows that the smoother latent is much easier for DiT /
SiT / REPA / MaskGIT to learn.

## Summary

Latent generative models hide pixels behind a pretrained autoencoder (SD-VAE, SDXL-VAE, SD3-VAE,
VQ-GAN). Stronger KL / codebook regularization makes that latent easier to generate from, but
hurts reconstruction; the paper asks whether you can make the latent *easier to model* without
paying that capacity tax. The diagnosis: current AEs reconstruct well when you transform the
*image* (`D(E(τ∘x))`) but collapse when you apply the same transform in *latent* space
(`D(τ∘E(x))`) — so `E(τ∘x) ≠ τ∘E(x)`. Semantically nearby images (a crop, a 90° rotate) land
on unrelated codes and the second-stage model has to learn those nonlinearities. **EQ-VAE**
closes the gap by an *implicit* equivariance loss: with probability `1−p_α` decode a
scale/rotate of `E(x)` and match it to the transformed image (reconstruction + GAN + the
original KL/VQ term). Explicit `‖τ∘E(x) − E(τ∘x)‖²` collapses the code to a constant.
Five OpenImages epochs on a frozen recipe is enough; no architecture change. Downstream
DiT-XL/2 hits the 7M-step SD-VAE FID in ~1.5M steps (about ×7); REPA/SiT-XL is about ×4.

## Key claims / results

- **SD-VAE latents are not scale/rotation equivariant.** Decoding `τ∘E(x)` gives large rFID vs
  `τ∘x`; EQ-VAE cuts that gap (Fig. 2–3) and the normalized equivariance error
  `Δ_eq` (Appendix C) on ImageNet-val.
- **Implicit, not explicit.** Adding `‖τ∘E(x) − E(τ∘x)‖²` (even with stop-grad) drives rFID
  to ~110 and GFID to ~140 (Table 7). Matching `D(τ∘E(x))` to `τ∘x` with the usual rec+GAN
  losses avoids the collapse.
- **Reconstruction holds or slightly improves.** SD-VAE rFID 0.90 → 0.82, PSNR 25.82 → 25.95,
  LPIPS 0.146 → 0.141 (Tables 1, 12). Same pattern on SDXL-VAE, SD3-VAE, SD-VAE-16, VQ-GAN.
- **Generative FID drops at matched compute.** DiT-B/2 400K: GFID 43.5 → 34.1. DiT-XL/2 400K:
  19.5 → 14.5; at 1.5M the EQ-VAE run is 8.8 vs 9.6 for the 7M-step SD-VAE-FT-EMA baseline
  (Table 2). With CFG, DiT-XL/2 + EQ-VAE reaches 2.37 GFID in 300 epochs vs 2.47 at 1400
  without (Table 4).
- **Works on flow, representation-aligned, and discrete tokenizers.** SiT-XL/2 400K: 17.2 →
  16.1. REPA (SiT-XL/2) hits 5.9 GFID in 1M instead of 4M. MaskGIT on EQ-tuned VQ-GAN: 6.80
  GFID at 130 epochs (baseline 300) and 5.91 / IS 228.8 at 300 (Tables 2–3).
- **Scale helps more than rotation; ID tracks GFID.** TwoNN intrinsic dimension of the latent
  falls 62.2 → 39.4 under rotation+isotropic scale (Table 5). Anisotropic scale is slightly
  better for GFID but hurts rFID, so the default is `R(θ)·S(s,s)` with `p_α = 0.5`.
- **Not just extra training.** Five more epochs of the *original* VAE loss leave GFID at 43.5
  (Table 6); one EQ-VAE epoch already drops DiT-B GFID 43.5 → 36.7 (Fig. 5).

## Methodology

- **Base AEs:** SD-VAE / SD-VAE-FT-EMA (`c=4`, `f=8`, KL), SD-VAE-16 (`c=16`, `f=16`),
  SDXL-VAE, SD3-VAE, VQ-GAN (`c=256`, `f=16`). Fine-tune 5 epochs, batch 10, on OpenImages
  (LDM recipe). For VQ-GAN, apply `τ` to the *pre-quant* encoder features.
- **Transforms:** `τ = S(s_x,s_y)·R(θ)` with `0.25 < s < 1` (default isotropic) and
  `θ ∈ {π/2, π, 3π/2}` (90° steps to avoid corner artifacts); bicubic downsample. Identity
  with probability `p_α` (default 0.5) so the original rec+GAN+KL/VQ objective is still seen.
- **Downstream:** DiT / SiT / REPA on ImageNet-256, batch 256, B/2 and XL/2 (patch 2; B/1 on
  SD-VAE-16). MaskGIT 300 epochs on VQ tokens. Metrics follow ADM (50k samples): GFID / sFID /
  IS / Precision / Recall; reconstruction on ImageNet-val (rFID, PSNR, SSIM, LPIPS).
- **ID:** TwoNN estimator (Facco et al. 2017) via DADApy on the latent codes — used as a
  *relative complexity* probe, not a bottleneck-width recipe.

Citation indexes still lag (OpenAlex/S2 0 on the arXiv record); Scholar profile snapshots
read ~5. ~40 is a conservative uptake estimate from citing 2025–26 follow-ups plus the
public `zelaki/eqvae` checkpoint (~180 GitHub stars).

## Related

- extends [[2006-hinton-deep-autoencoder]] — same reconstructive bottleneck, now a *spatial*
  grid whose geometry (scale/rotation equivariance) is regularized for a second-stage generator
- extends [[2013-kingma-vae]] — keeps SD-VAE's KL-to-Gaussian term and adds an equivariance
  objective on top; they argue this eases the usual KL-vs-reconstruction trade-off
- extends [[2025-chen-dc-ae]] — complementary image-AE thread: DC-AE raises the spatial ratio
  `f`; EQ-VAE regularizes existing f8/f16 latents in a few fine-tune epochs (grey until that
  PR merges)
- extends [[2017-oord-vq-vae]] — same “AE as tokenizer for a generative model” role; they
  apply the loss to VQ-GAN *before* quantization (grey until that PR merges)
- contrasts [[2023-bricken-towards-monosemanticity]] — compressive, spatially equivariant
  latent vs overcomplete sparse dictionary on frozen activations
- introduces [[equivariant-latent-regularization]] — implicit `D(τ∘E(x)) ≈ τ∘x` as a
  drop-in AE objective, vs explicit encoder matching that collapses
- applies [[spatial-compression-autoencoder]] — operates on `(H/f)×(W/f)×C` latents; does
  not change `f` (grey concept from the DC-AE ingest)
- applies [[intrinsic-dimension-latent-sizing]] — TwoNN ID of the *latent manifold* falls
  with stronger equivariance and tracks GFID, a complexity probe rather than a width rule
- [[Sources MOC]]
- [[Autoencoder MOC]]
