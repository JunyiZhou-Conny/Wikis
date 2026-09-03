---
title: "Latent Denoising Makes Good Tokenizers"
type: source
status: done
date: 2026-09-03
source_kind: paper
tier: A
venue: "ICLR"
year: 2026
authors: ["Yang", "Li", "Fan", "Tian", "Wang"]
approx_citations: 15
doi: "10.48550/arXiv.2507.15856"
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

# Latent Denoising Makes Good Tokenizers (l-DeTok)

Yang, Li, Fan, Tian & Wang (USC / MIT CSAIL / Google DeepMind / OpenAI advisory),
*ICLR* 2026 Poster (arXiv:2507.15856, OpenReview `1jBsi98fVe`). Trains a visual tokenizer as a
**latent denoising autoencoder** — reconstruct clean pixels from encoder codes that were
deliberately corrupted by interpolative Gaussian noise and/or random masking — so the latent
aligns with the denoising objective shared by diffusion and autoregressive generators.

## Summary

Standard image tokenizers (SD-VAE, MAR-VAE, …) are VAEs trained for pixel reconstruction plus a
tiny KL. The authors argue that *what* makes a tokenizer good for generation is not
reconstruction fidelity but whether its codes stay reconstructable after the same kinds of
corruption downstream models undo: Gaussian noise (diffusion / flow matching) and masking
(autoregressive / masked generators). **l-DeTok** therefore injects those corruptions *inside*
tokenizer training. The encoder is a ViT; at train time its latents are mixed toward
`γ · N(0,I)` with a random interpolation weight `τ ~ U(0,1)`, and a random fraction of patches
may be dropped. The decoder reconstructs the original image. At inference both noises are off.

The same tokenizer — no architecture change on the generator — lifts six models (DiT, SiT,
LightningDiT, MAR, RandomAR, RasterAR). Without semantics distillation from DINOv2/CLIP, MAR-B
FID falls from 2.31 to **1.55** (matching original MAR-H) and MAR-L from 1.78 to **1.35** on
ImageNet-256 with CFG. Semantics-distilled tokenizers (VA-VAE, MAETok) help non-AR models but
transfer poorly to AR; l-DeTok is the first of the compared tokenizers that is strong on
*both*. OpenAlex reports 0 on the arXiv DOI; Connected Papers lists ~15 cites and the official
repo `Jiawei-Yang/DeTok` has ~200 GitHub stars.

## Key claims / results

- **Interpolative noise beats additive.** `x' = (1−τ)x + τ ε(γ)` actually overwrites the code
  at high `τ`; additive `x + τ ε` leaves a shortcut. Fig. 2a: interpolative wins for both MAR
  and SiT. Generation improves as `γ` rises, peaking near **`γ = 3.0`**. All `τ` schedules
  beat `τ = 0`; a logit-normal biased toward high noise (`μ = 0.8`) is slightly best
  (Table 1: MAR-B 2.58 / SiT-B 5.44 vs baseline 3.31 / 6.97).
- **Heavy random masking is an optional second deconstruction.** Ratios 70–90% help; randomized
  `m = max(0, U(−0.1, M))` beats a constant ratio (Fig. 3). Joint noise (`γ=3.0`, `M=0.7`) is
  essential for MAR and mostly redundant for SiT once latent noising is on (Table 5 / Fig. 4).
- **Gains scale with generator size.** Table 2 (100 epochs, CFG): SiT-B/L/XL 7.08→5.13,
  4.66→3.49, 4.47→3.14; MAR-B/L 3.65→2.43, 2.44→2.08.
- **Universal across six generators (Table 3, best CFG).** vs MAR-VAE: MAR 3.71→**2.43**,
  RandomAR 11.78→**5.22**, RasterAR 7.99→**4.46**, SiT 6.26→5.13, DiT 8.20→6.58,
  LightningDiT 3.98→3.63. VA-VAE / MAETok win some non-AR FIDs but collapse on AR
  (VA-VAE MAR **16.66**). Adding a REPA-style DINOv2 distillation head to l-DeTok then *wins
  non-AR* (LightningDiT **2.18**) while AR stays far ahead of those distilled baselines.
- **System-level ImageNet-256 (Table 4, 800 epochs).** MAR-B + l-DeTok†: CFG FID **1.55** /
  IS 291.0 (was 2.31); MAR-L + l-DeTok†: **1.35** / 304.1 (was 1.78). `†` = extra 100-epoch
  decoder fine-tune on *clean* latents. ImageNet-512: MAR-L fine-tune FID **1.61** / IS 315.7
  (Table 5).
- **MS-COCO T2I (Table 6).** T2I-MAR-B FID 12.49→**4.97**, CLIP 22.07→**24.82**; T2I-SiT-B
  5.74→**4.31**. Spot artifacts seen with MAR-VAE / SD-VAE / VA-VAE are absent.
- **Architecture-agnostic.** CNN tokenizers (50 epochs): MAR-B 3.32→2.82, SiT-B 7.11→5.62.
  1D continuous tokenizers gain most at 128 tokens (MAR-B CFG 3.92→3.14). VQ tokenizers use
  *masking only*: RandomAR 8.48→7.03, RasterAR 5.29→4.91 (Table 8).
- **Decoder robustness is not the mechanism.** Fine-tuning only a frozen-encoder MAR-VAE
  decoder on the denoising task *worsens* FID by ~0.1–0.3. Encoder-side codes drive the gains
  (Sec. A.3). Reconstruction *does* degrade with stronger noise (rFID 0.68 vs MAR-VAE 0.53)
  — generation and reconstruction trade off.

## Methodology

- **Tokenizer:** ViT encoder/decoder with LLaMA-style RoPE + learned PE, RMSNorm, SwiGLU.
  Patch size 16 → 256 tokens at 256²; latent dim 16; no `[CLS]`. Final model is ViT-B/B
  (171.7M), 200 epochs, batch 1024, AdamW. Loss
  `L = L_MSE + 10^{-6} L_KL + L_percep + 0.1 L_GAN` (GAN on from epoch 100). Ablations use
  ViT-S encoder / ViT-B decoder, 50 epochs, no GAN.
- **Latent noise (train only):** sample `z ~ q(z|x)`, then
  `z' = (1−τ)z + τ · γε`, `ε ~ N(0,I)`, `τ ~ U(0,1)`, default `γ = 3.0`.
- **Masking (train only, optional):** encoder sees only visible patches; decoder gets shared
  `[MASK]` tokens. Default max ratio `M = 0.7`.
- **Generators:** official DiT / SiT / LightningDiT / MAR reimplemented in one codebase;
  RandomAR / RasterAR = RAR + MAR diffloss MLP. Standardized recipe from Yao & Wang 2025
  (batch 1024, AdamW `2e-4`). FID@50k, CFG swept on FID@10k.
- **Code:** `https://github.com/Jiawei-Yang/DeTok`.

## Related

- extends [[2006-hinton-deep-autoencoder]] — same reconstructive encoder/decoder, but the
  bottleneck is trained as a *denoising* code (interpolative latent noise + masking) rather
  than a clean compressive reconstruction
- extends [[2013-kingma-vae]] — keeps a diagonal-Gaussian posterior and a tiny KL
  (`λ_KL = 10^{-6}`), then corrupts the *sampled* code before decoding
- introduces [[latent-denoising-tokenizer]] — train the image AE so codes remain
  reconstructable under the same noise/masking the downstream generator undoes
- contrasts [[2023-bricken-towards-monosemanticity]] — tokenizer-time denoising for
  *generation* vs post-hoc L1-sparse AE on frozen LM activations for *interpretability*
- contrasts [[sparse-autoencoder-dictionary-learning]] — dense, lightly KL-regularized
  spatial tokens vs an overcomplete sparse dictionary
- contrasts [[2025-yu-repa]] — REPA leaves the tokenizer alone and aligns *DiT hidden
  states* to DINOv2; l-DeTok changes the tokenizer and does not need a teacher (grey
  until that PR merges)
- contrasts [[2026-zheng-representation-autoencoders]] — RAE *replaces* the VAE with frozen
  DINO tokens; l-DeTok *keeps* a jointly trained VAE and denoises its code (grey until
  that PR merges)
- contrasts [[2025-chen-dc-ae]] — DC-AE raises spatial `f`; l-DeTok keeps `f=16` / 256
  tokens and changes the training objective (grey until that PR merges)
- contrasts [[2025-kouzelis-eq-vae]] — EQ-VAE regularizes equivariance of an existing
  VAE grid; l-DeTok regularizes reconstructability under latent corruption (grey until
  that PR merges)
- [[Sources MOC]]
- [[Autoencoder MOC]]
