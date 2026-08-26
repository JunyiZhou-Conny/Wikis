---
title: Representation autoencoder (frozen encoder + trained decoder)
type: concept
status: done
date: 2026-08-26
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/autoencoder
distilled_from:
  - "[[2026-zheng-representation-autoencoders]]"
  - "[[2006-hinton-deep-autoencoder]]"
  - "[[2013-kingma-vae]]"
---

# Representation autoencoder (frozen encoder + trained decoder)

A **representation autoencoder (RAE)** is an image AE whose *encoder is a frozen pretrained
representation model* (DINO, SigLIP, MAE, …) and whose *decoder is trained* to invert those
tokens. The latent is the encoder's native token grid — high channel dim, no extra spatial
compression — not a KL- or VQ-shrunk code.

## Why it matters / where it shows up

Classic deep AEs train encoder and decoder jointly to compress ([[2006-hinton-deep-autoencoder]]);
VAEs add a low-dim probabilistic bottleneck ([[2013-kingma-vae]]). Latent diffusion inherited
that second design (SD-VAE, `f=8`, `C≈4`). RAEs cut the VAE out: reuse a semantic encoder that
already exists, train only a ViT decoder, and diffuse in the encoder's own space. That is the
move in [[2026-zheng-representation-autoencoders]], and it is the opposite of raising spatial
`f` ([[2025-chen-dc-ae]]) or equivariance-tuning a VAE you already have ([[2025-kouzelis-eq-vae]]).

## Details

- **What is frozen:** `E` (ViT). Token count is `HW / pe²` (256 tokens at 256² for the usual
  `pe ∈ {14,16}`), matching SD-VAE DiT length; capacity sits in channel dim (`d ~ 384–1024`).
- **What is trained:** `D`, typically L1 + LPIPS + adversarial. Optional Gaussian smoothing of
  `z` so the decoder survives imperfect diffusion samples. No KL, no codebook, no REPA loss.
- **Why DiT width must grow:** noise in flow matching / DDPM spreads mass off the data
  manifold; a backbone narrower than `d` cannot fit even one token (Theorem 1 in the RAE
  paper). A shallow-wide diffusion head is one way to buy that width without widening every
  layer.
- **Not an SAE:** overcomplete in *channels of a spatial grid* for generation, not an L1
  dictionary over LM activations ([[sparse-autoencoder-dictionary-learning]]).

## Related

- introduces [[2026-zheng-representation-autoencoders]] — DINOv2/SigLIP/MAE + ViT decoder as
  the DiT latent; ImageNet gFID 1.51 / 1.13
- extends [[2006-hinton-deep-autoencoder]] — reconstructive AE without a jointly trained
  compressive code
- contrasts [[2013-kingma-vae]] — no ELBO / `N(μ,σ²)` bottleneck; decoder inverts frozen
  tokens
- contrasts [[choosing-latent-dimension]] — refuses the “pick a small `C`” recipe used by
  SD-VAE-style latents
- contrasts [[sparse-autoencoder-dictionary-learning]] — semantic frozen encoder vs
  overcomplete sparse dictionary
- contrasts [[2025-chen-dc-ae]] — no extra spatial compression (grey until that PR merges)
- contrasts [[2025-kouzelis-eq-vae]] — replace the VAE rather than regularize it (grey until
  that PR merges)
