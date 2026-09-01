---
title: "Representation Alignment for Generation: Training Diffusion Transformers Is Easier Than You Think"
type: source
status: done
date: 2026-09-01
source_kind: paper
tier: A
venue: "ICLR"
year: 2025
authors: ["Yu", "Kwak", "Jang", "Jeong", "Huang", "Shin", "Xie"]
approx_citations: 300
doi: "10.48550/arXiv.2410.06940"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - topic/dimensionality-reduction
  - method/autoencoder
---

# Representation Alignment for Generation (REPA)

Yu, Kwak, Jang, Jeong, Huang, Shin & Xie (KAIST / Korea University / Scaled Foundations / NYU),
*ICLR* 2025 Oral (arXiv:2410.06940). Adds a cheap **REPresentation Alignment (REPA)** loss that
distills a *clean* pretrained visual encoder (DINOv2, MAE, CLIP, …) into the *noisy* hidden
states of a latent DiT / SiT — without changing the SD-VAE tokenizer.

## Summary

Latent diffusion transformers (DiT, SiT) already sit on a frozen VAE encoder
(`z = E(x) ∈ ℝ^{32×32×4}` from SD-VAE). Their hidden states pick up *some* discriminative
structure, but linear probes and CKNNA (Huh et al. 2024) show a large gap versus modern
self-supervised encoders, and that gap closes only slowly with scale and 7M-step training. The
authors treat that gap as the training bottleneck: reconstruction/velocity prediction is a poor
representation-learning objective (it cannot drop high-frequency detail). REPA is a
patch-wise distillation regularizer — an MLP projects early DiT/SiT tokens onto the target
encoder's patch dim and maximizes cosine similarity (or NT-Xent) with `f(x_clean)`. Aligning
only the first ~8 blocks is enough; later layers are left free for high-frequency detail.
On ImageNet-256, SiT-XL/2 + REPA matches a 7M-step vanilla SiT-XL in **400K** steps
(>17.5×) and reaches **FID 1.42** with CFG + guidance interval.

OpenAlex undercounts the arXiv DOI (~4). Estimate ~300 from ICLR 2025 Oral uptake, the
official repo `sihyun-yu/REPA` (~1700 GitHub stars, ~100 forks), and a dense follow-up line
(REPA-E, iREPA, VideoREPA, RAE).

## Key claims / results

- **Vanilla DiT/SiT representations lag SSL.** SiT-XL trained 7M steps still linear-probes far
  below DINOv2; CKNNA vs DINOv2-g is weaker than MoCov3↔DINOv2 even though it beats MAE
  (Fig. 2). Alignment grows with width and steps, but stays low.
- **REPA closes the gap in early layers.** Linear probes and CKNNA jump after a few blocks
  (Fig. 3); later layers can then specialize in high-frequency reconstruction.
- **Target encoder quality tracks generation.** Table 2 (SiT-L/2, 400K, no CFG): vanilla FID
  **18.8**; MAE-L 12.5; DINO-B 11.9; CLIP-L 11.0; SigLIP-L 10.2; DINOv2-B **9.7**. Stronger
  linear-probe encoders generally yield lower FID (Fig. 5a). DINOv2-B/L/g are close (all
  distilled from DINOv2-g).
- **Align only the first ~8 layers.** Depth 8 is best for FID; attaching REPA at 14–16 helps
  linear-probe accuracy but *hurts* FID (12.1 at depth 16) — extra alignment crowds out
  high-frequency capacity.
- **Speed-up without CFG (Table 3).** SiT-XL/2 + REPA: FID **7.9** at 400K vs vanilla **8.3**
  at 7M (>17.5×). Continues to 6.4 at 1M and 5.9 at 4M. DiT-XL/2 + REPA hits the vanilla 7M
  FID 9.6 at 850K.
- **SOTA with CFG (Table 4).** SiT-XL/2 + REPA: FID **1.96** at 200 epochs (7× fewer than
  vanilla SiT-XL's 2.06 at 1400 epochs); **1.80** at 800 epochs (`w=1.35`); **1.42** at 800
  epochs with guidance interval (Kynkäänniemi et al. 2024). IS 305.7, recall 0.65.
- **λ is robust.** SiT-XL/2 400K: λ ∈ {0.25, 0.5, 0.75, 1.0} → FID 8.6 / 7.9 / 7.8 / 7.8
  (Table 5). Default λ = 0.5, cosine similarity at convergence (NT-Xent only helps early).
- **Not encoder-specific.** REPA also lifts CKNNA when the target is MAE-L or MoCov3-L
  (Fig. 8). Appendix J/K report gains at ImageNet-512 and a text-to-image setup.

## Methodology

- **Tokenizer (unchanged):** SD-VAE, `z ∈ ℝ^{32×32×4}`, patch size 2 → same DiT/SiT-B/L/XL
  configs as Peebles & Xie / Ma et al. Batch 256, ImageNet 256², ADM preprocessing.
- **Target:** frozen SSL encoder `f` on the *clean pixel image*; output `y_* ∈ ℝ^{N×D}`
  (patch tokens). Default DINOv2-B, depth 8.
- **Projection:** MLP `h_φ` maps DiT hidden tokens `h_t = f_θ(z_t)` to `D`. Loss
  `L_REPA = −(1/N) Σ_n sim(y_*^{[n]}, h_φ(h_t^{[n]}))`, added as
  `L = L_velocity + λ L_REPA` (or Improved-DDPM for DiT).
- **Sampler for FID:** SDE Euler–Maruyama, NFE=250, 50k samples; CFG + optional guidance
  interval for the system-level table.

## Related

- extends [[2006-hinton-deep-autoencoder]] — same reconstructive/denoising-AE idea that a
  hidden state of a denoiser *is* a representation, but here that state is *distilled from*
  an external SSL encoder instead of being learned from reconstruction alone
- contrasts [[2013-kingma-vae]] — leaves the pretrained VAE bottleneck (`N(μ,σ²)` SD-VAE
  latent) untouched; alignment happens in DiT hidden space, not in the AE code
- introduces [[representation-alignment-regularization]] — patch-wise SSL distillation into
  early diffusion-transformer blocks as a drop-in training regularizer
- contrasts [[sparse-autoencoder-dictionary-learning]] — dense patch-token matching to a
  frozen vision encoder vs an overcomplete L1 dictionary on frozen *LM* activations
- contrasts [[2023-bricken-towards-monosemanticity]] — generative training-time alignment vs
  post-hoc SAE dictionary learning
- contrasts [[2026-zheng-representation-autoencoders]] — RAE *replaces* the VAE with frozen
  DINO tokens; REPA *keeps* SD-VAE and aligns the denoiser (grey until that PR merges)
- contrasts [[2025-chen-dc-ae]] — DC-AE changes spatial `f`; REPA does not touch the
  tokenizer (grey until that PR merges)
- contrasts [[2025-kouzelis-eq-vae]] — EQ-VAE regularizes the VAE grid; REPA regularizes
  DiT hidden states (grey until that PR merges)
- [[Sources MOC]]
- [[Autoencoder MOC]]
