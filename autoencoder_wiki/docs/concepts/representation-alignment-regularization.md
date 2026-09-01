---
title: Representation alignment as a diffusion-training regularizer
type: concept
status: done
date: 2026-09-01
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/autoencoder
distilled_from:
  - "[[2025-yu-repa]]"
  - "[[2006-hinton-deep-autoencoder]]"
  - "[[2013-kingma-vae]]"
---

# Representation alignment as a diffusion-training regularizer

**REPA-style representation alignment** distills a *clean* pretrained visual encoder's patch
tokens into the *noisy* hidden states of a denoising network (typically a latent DiT / SiT),
via a cheap projection head and a cosine / NT-Xent loss. The autoencoder / VAE tokenizer is
left unchanged; only the generative transformer's early blocks are pulled toward SSL features.

## Why it matters / where it shows up

A denoiser's hidden state is already a representation — that is the denoising-autoencoder
lineage ([[2006-hinton-deep-autoencoder]], Vincent 2011). Latent diffusion just puts a VAE in
front ([[2013-kingma-vae]] → SD-VAE) and trains the denoiser with velocity / noise prediction,
which is a weak SSL objective: it cannot drop high-frequency detail. REPA ([[2025-yu-repa]])
short-circuits that by copying a stronger external encoder (DINOv2, MAE, CLIP, …) into the
first few blocks, so later layers can specialize in reconstruction. It is the opposite of
*replacing* the VAE with those encoder tokens ([[2026-zheng-representation-autoencoders]]) or
of learning an overcomplete sparse dictionary on frozen activations
([[sparse-autoencoder-dictionary-learning]]).

## Details

- **What is aligned:** patch tokens `h_t` of the denoiser at a chosen depth (≈8 of 28 on
  SiT-XL), after an MLP projection, with `f(x_clean)`. Not the VAE latent `z = E(x)`.
- **What stays frozen:** the SSL encoder *and* the image AE. Default tokenizer remains
  SD-VAE `32×32×4`.
- **Depth knob:** too deep (aligning 14–16 blocks) raises linear-probe accuracy but *worsens*
  FID — later layers need freedom for high-frequency detail.
- **Encoder knob:** generation FID tracks the target encoder's semantic quality (DINOv2 >
  CLIP > MAE in the REPA table), with little extra gain from DINOv2-B vs -g.

## Related

- introduces [[2025-yu-repa]] — REPA: `L_velocity + λ L_REPA` on DiT/SiT; ImageNet-256 FID
  7.9 at 400K (no CFG) and 1.42 with CFG + guidance interval
- extends [[2006-hinton-deep-autoencoder]] — hidden state of a denoiser as a representation,
  now supervised by an external encoder instead of reconstruction alone
- applies [[2013-kingma-vae]] — still uses a VAE latent as the diffusion input; alignment is
  *on top of* that bottleneck, not a replacement for it
- contrasts [[sparse-autoencoder-dictionary-learning]] — dense SSL patch matching vs
  overcomplete sparse dictionary atoms
- contrasts [[2026-zheng-representation-autoencoders]] — keep-the-VAE + align-the-denoiser vs
  replace-the-VAE (grey until that PR merges)
