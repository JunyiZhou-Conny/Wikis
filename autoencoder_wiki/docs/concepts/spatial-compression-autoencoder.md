---
title: Spatial compression ratio as the image-autoencoder bottleneck
type: concept
status: done
date: 2026-08-22
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - topic/dimensionality-reduction
  - method/autoencoder
distilled_from:
  - "[[2025-chen-dc-ae]]"
  - "[[2006-hinton-deep-autoencoder]]"
---

# Spatial compression ratio as the image-autoencoder bottleneck

An image autoencoder can compress **spatially** — map H×W pixels to an (H/f)×(W/f)×C latent
grid — rather than (only) to a short vector. The integer **f** (f8, f64, …) is then a
first-class bottleneck knob: it sets how many tokens a downstream generative model must
process.

## Why it matters / where it shows up

Classic deep AEs squeeze through a small *vector* code ([[2006-hinton-deep-autoencoder]]).
Latent diffusion and VQ tokenizers instead keep a **spatial** code so a denoiser or prior can
still see layout. Raising f is the cheapest way to cut DiT/UViT compute (quadratic in tokens),
but naive extra downsample stages fail even at matched total latent size —
[[2025-chen-dc-ae]]'s diagnosis and the reason Residual Autoencoding exists.

## Details

- **f vs C:** you can hold H W C / f² roughly fixed by raising channels as f grows. That does
  *not* make high-f training as easy as f8 — space-to-channel is a better inductive bias than
  learned strided convs stacked on top of an f8 net.
- **Where the compression lives:** f8 AE + large DiT patch size p is *not* the same as an f8p
  AE with p=1. DC-AE finds the latter better at matched token count.
- **Resolution transfer:** high-f AEs trained at 256² generalize poorly to 1024²+; low-f AEs
  often improve. High-res adaptation of the latent (not a full GAN retrain) is part of making
  f64/f128 usable.
- **Not the SAE story:** spatial compression *shrinks* the map; dictionary-learning SAEs
  *expand* a vector of activations ([[sparse-autoencoder-dictionary-learning]]).

## Related

- introduces [[2025-chen-dc-ae]] — Residual Autoencoding + decoupled HR adaptation make f32–f128 reconstructive AEs viable for latent diffusion
- extends [[2006-hinton-deep-autoencoder]] — same reconstructive bottleneck idea, instantiated as a spatial grid rather than a short code vector
- applies [[choosing-latent-dimension]] — the design choice is the (f, C) factorization of a roughly fixed latent volume, not a single integer width
- contrasts [[sparse-autoencoder-dictionary-learning]] — compressive spatial bottleneck vs overcomplete sparse dictionary
- extends [[2017-oord-vq-vae]] — VQ-VAE is the discrete-spatial-tokenizer ancestor of this role (grey until that PR merges)
