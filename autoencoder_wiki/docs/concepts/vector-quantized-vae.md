---
title: Vector-quantized VAE (discrete codebook latents)
type: concept
status: done
date: 2026-07-26
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/autoencoder
  - method/vq-vae
distilled_from:
  - "[[2017-oord-vq-vae]]"
  - "[[2013-kingma-vae]]"
---

# Vector-quantized VAE (discrete codebook latents)

A **VQ-VAE** is a generative autoencoder whose latent is a **nearest-neighbour index into a learned embedding table** (vector quantisation), trained with straight-through gradients plus a commitment/dictionary loss, rather than a continuous variational posterior with a reparameterized KL.

## Why it matters / where it shows up

This is the main classic fork off [[2013-kingma-vae]] for **discrete** representation learning: codes are symbolic and compressible, pair naturally with autoregressive priors (PixelCNN/WaveNet), and resist the collapse that continuous latents show under powerful decoders. Downstream lines (VQ-VAE-2, VQGAN, discrete diffusion tokenizers) build on this bottleneck.

## Details

- **Forward:** encoder \(z_e(x)\) → \(\arg\min\) over codebook \(e_k\) → decoder sees \(z_q=e_k\).
- **Backward:** copy \(\nabla_{z_q}\) onto \(z_e\) (straight-through); update \(e\) with \(\|z_e-e\|^2\); pull \(z_e\) toward \(e\) with commitment weight \(\beta\).
- **ELBO view:** deterministic categorical posterior + uniform prior ⇒ KL \(=\log K\) (constant), so training focuses on reconstruction + VQ terms.
- **Generation:** train the AE first; then fit \(p(z)\) on discrete codes and ancestral-sample through the frozen decoder.

## Related

- introduces [[2017-oord-vq-vae]] — canonical NeurIPS 2017 VQ-VAE paper (DeepMind)
- contrasts [[2013-kingma-vae]] — continuous amortized Gaussian posterior + ELBO KL vs hard codebook + constant KL
- contrasts [[passive-latent-dimensions]] — VQ’s hard path is a structural answer to decoder-ignored latents
- contrasts [[sparse-autoencoder-dictionary-learning]] — hard 1-of-K codebook vs L1-sparse overcomplete dictionary
- extends [[2006-hinton-deep-autoencoder]] — reconstructive AE with a discrete rather than continuous bottleneck
