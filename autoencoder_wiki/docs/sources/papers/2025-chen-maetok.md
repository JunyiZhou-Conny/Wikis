---
title: "Masked Autoencoders Are Effective Tokenizers for Diffusion Models (MAETok)"
type: source
status: done
date: 2026-09-05
source_kind: paper
tier: A
venue: "ICML"
year: 2025
authors: ["Chen", "Han", "Chen", "Li", "Wang", "Wang", "Wang", "Liu", "Zou", "Raj"]
approx_citations: 50
doi: "10.48550/arXiv.2502.03444"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - topic/dimensionality-reduction
  - method/autoencoder
---

# Masked Autoencoders Are Effective Tokenizers for Diffusion Models (MAETok)

Chen, Han, Chen, Li, Wang, Wang, Wang, Liu, Zou & Raj (CMU / HKU / AMD / Peking / William & Mary),
*ICML* 2025 Spotlight (PMLR 267:8145–8171, arXiv:2502.03444, OpenReview `dzwUOiBlQW`). A **plain
autoencoder** (no KL) trained with MAE-style mask modeling and auxiliary semantic decoders, used
as a 128-token 1D image tokenizer for latent diffusion.

## Summary

Latent diffusion needs a tokenizer, but the paper asks what makes the *latent* easy for a
denoiser to learn. Fitting GMMs to AE, VAE, and representation-aligned VAE (VA-VAE) codes, they
find that **fewer mixture modes** and more linearly separable features track lower diffusion
loss and better gFID. Informal theory (Thm. 2.1 / App. A): DDPM sample complexity to hit a
target KL scales as \(\mathcal{O}(K^4)\) in the number of GMM modes.

**MAETok** therefore trains a *plain* 1D AE — ViT encoder/decoder, \(L=128\) learnable latent
tokens, no variational term — with 40–60% patch masking at the encoder. The main pixel decoder
reconstructs the image; three shallow auxiliary decoders predict HOG, DINOv2-L, and SigLIP-L
features of the *masked* tokens only. High mask ratios hurt immediate rFID; freezing the encoder
and fine-tuning just the pixel decoder recovers reconstruction without undoing the latent.

OpenAlex reports 0 on the arXiv DOI (undercount). The official repo
`Hhhhhhao/continuous_tokenizer` has ~324 GitHub stars; later tokenizers (l-DeTok, UniTok,
Open-Sora 2.0) cite it. Use ~50 as a working estimate.

## Key claims / results

- **Variational form is not necessary.** Table 1a (SiT-L, 400K, no CFG): a plain AE has rFID
  0.67 / gFID **24.47**; the same AE + mask modeling is 0.85 / **5.78**; decoder fine-tune
  recovers rFID **0.48** at gFID **5.69**. Adding mask modeling to a VAE only moves 22.17 →
  18.17 — the KL “hinders latent space learning.”
- **Semantic targets beat pixels.** Table 1b (combined vs single): pixel-only gFID 17.18, HOG
  13.54, CLIP 11.31, DINO **6.24**, HOG+DINO+CLIP **5.78**. A 3-block auxiliary decoder is the
  sweet spot (Table 1d: linear 6.98, 3 blocks 5.78, 12 blocks 8.80).
- **Mask ratio is a reconstruction–generation trade-off.** Table 1c (HOG, no FT): 0–60% gFID
  24.15; default **40–60%** is 17.18 at worse rFID. Default training uses that range.
- **128 tokens, ImageNet-256 (Table 2).** MAETok + SiT-XL (675M): rFID **0.48**, w/o CFG gFID
  **2.31** / IS 216.5 (beats REPA’s 5.90), w/ CFG **1.67** / 311.2. LightningDiT: w/o CFG 2.21 /
  208.3, w/ CFG 1.73 / 308.4.
- **ImageNet-512 (Table 3).** Same 128 tokens. SiT-XL w/ CFG **1.69** / 304.2 (beats 2B USiT’s
  1.72); LightningDiT 1.72 / 307.3; USiT-2B on MAETok **1.65** / 312.5. Abstract headline:
  1.69 gFID with **76×** faster training and **31×** inference throughput vs 1024-token SiT-XL
  (373.3 → 48.5 Gflops; 0.1 → 3.12 img/s on one A100).
- **Reconstruction trade-off (Table 4).** 256²: rFID 0.48 / PSNR 23.61 / SSIM 0.763 vs VA-VAE
  0.28 / 26.30 / 0.846 (256 tokens) and DC-AE 0.77 / 23.93 (64 tokens). 512²: rFID 0.62 at 128
  tokens vs SD-VAE 0.19 at 4096 tokens.
- **Unconditional generation tracks discriminativeness (Table 5).** AE 59.02, VAE 58.34,
  MAETok (HOG) 45.31, CLIP 34.73, DINO 20.76, combined **18.31**. The paper hypothesizes this
  is why CFG helps *less* here (Autoguidance / guidance-free training then take CFG gFID 1.67
  → 1.54 / 1.51).
- **All three pieces matter (Table 6).** Mask + learnable tokens + aux decoders: rFID 0.85 /
  gFID 5.78. Drop aux: 1.15 / **17.18**. Drop mask: 0.64 / 8.44. Learnable tokens only: 0.67 /
  24.47.

## Methodology

- **Tokenizer:** 1D continuous AE in the XQ-GAN / SoftVQ-VAE style. ViT-B encoder and pixel
  decoder (176M total), \(L=128\), latent dim \(H=32\). Image patches get 2D RoPE; latent
  tokens get 1D absolute PE. Loss
  \(\mathcal{L}=\mathcal{L}_{\mathrm{recon}}+\lambda_1\mathcal{L}_{\mathrm{percep}}+\lambda_2\mathcal{L}_{\mathrm{adv}}\)
  with \(\lambda_1=1.0\), \(\lambda_2=0.4\). **No KL.**
- **Mask modeling (stage 1):** replace 40–60% of patch tokens with a learned `[MASK]` before
  the encoder; all 128 latent tokens stay. Three 3-layer auxiliary decoders predict HOG,
  DINOv2-L, and SigLIP-L features of *masked* positions only
  (\(\mathcal{L}_{\mathrm{mask}}\)). LAION-COCO variant adds a BPE-caption head. 500K
  iterations on ImageNet-256 / ImageNet-512 / LAION-COCO-512.
- **Decoder fine-tune (stage 2):** freeze encoder, drop aux heads, linearly anneal mask ratio
  60% → 0 over 50K steps, same pixel/perceptual/GAN loss.
- **Generators:** SiT-L (458M) for ablations (400K); SiT-XL (675M, 4M steps) and LightningDiT
  (400K) for system results; patch size 1 + 1D PE. FID@50k, 250 steps, CFG swept.
- **Code:** `https://github.com/Hhhhhhao/continuous_tokenizer`.

## Related

- extends [[2006-hinton-deep-autoencoder]] — same reconstructive encoder/decoder, but the
  bottleneck is 128 *learned 1D tokens* trained with MAE masking rather than a clean
  compressive code
- contrasts [[2013-kingma-vae]] — drops the variational posterior and KL; claims a
  discriminative plain-AE latent is enough for SOTA latent diffusion
- introduces [[discriminative-latent-structure]] — fewer GMM modes / higher linear-probe
  accuracy in the tokenizer latent as the quantity that predicts diffusion loss and gFID
- applies [[choosing-latent-dimension]] — compression is *token count* (128 vs 256/1024
  spatial codes), not VAE-axis count; 128 tokens is the operating point
- contrasts [[2023-bricken-towards-monosemanticity]] — mask-trained *dense* image tokens for
  generation vs post-hoc L1-sparse AE on frozen LM activations for interpretability
- contrasts [[sparse-autoencoder-dictionary-learning]] — overcomplete sparse dictionary vs
  128 dense continuous tokens
- contrasts [[2026-yang-ldetok]] — l-DeTok keeps a tiny-KL VAE and denoises the *code*;
  MAETok drops the KL and mask-models the *encoder* with semantic teachers (grey until that
  PR merges)
- contrasts [[2025-yu-repa]] — REPA leaves SD-VAE alone and aligns DiT hidden states to
  DINOv2; MAETok changes the tokenizer (grey until that PR merges)
- contrasts [[2025-chen-dc-ae]] — DC-AE raises spatial `f` (64–128 tokens via space-to-channel);
  MAETok keeps a 1D 128-token set and changes the training objective (grey until that PR merges)
- [[Sources MOC]]
- [[Autoencoder MOC]]
