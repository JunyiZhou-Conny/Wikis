---
title: Hierarchical VAE architecture (multi-scale residual groups)
type: concept
status: done
date: 2026-08-27
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/autoencoder
  - method/hierarchical-vae
distilled_from:
  - "[[2020-vahdat-nvae]]"
  - "[[2013-kingma-vae]]"
---

# Hierarchical VAE architecture (multi-scale residual groups)

A **hierarchical VAE** partitions \(z\) into many stochastic groups at several spatial scales
and implements the prior / posterior conditionals with residual cells designed for generation
(depthwise-separable decoder, residual-Normal \(q\), Lipschitz / spectral regularization) —
so the usual single-level ELBO still trains when \(L\) is tens of groups and images are large.

## Why it matters / where it shows up

The original VAE is one Gaussian code plus an MLP decoder ([[2013-kingma-vae]]). Stacking
more stochastic layers without changing the nets typically kills the upper groups
([[passive-latent-dimensions]]). NVAE's claim is that this is mostly an *architecture*
problem: long-range correlations need a large receptive field in an *unconditional* decoder,
and an unbounded KL needs \(q\) tied to \(p\) plus smoothness, not a new bound. That is the
move that first made a likelihood VAE look competitive with flows on CIFAR-10 and work at
256×256 ([[2020-vahdat-nvae]]). Ladder-style top-down inference ([[ladder-vae-top-down-inference]])
is the recognition-graph ancestor; NVAE keeps that graph and rebuilds the cells.

## Details

- **Multi-scale groups:** sample \(z_1\) on a small grid (e.g. \(8\times 8\)), then double
  spatial size group-by-group up to nearly image resolution. Global structure lives at the
  top; local variation at the bottom (NVAE Fig. 12).
- **Asymmetric cells:** expensive depthwise-separable residuals in the *generative* top-down
  path; cheaper regular residuals in the encoder bottom-up path. Bidirectional inference
  reuses the generative features for \(q\).
- **Residual Normal \(q\):** encoder predicts \((\Delta\mu,\Delta\sigma)\) relative to the
  current prior so a moving \(p\) does not immediately blow the KL.
- **Stability kit:** spectral regularization of conv singular values; BN+Swish (not WN+ELU);
  KL warm-up with per-group \(\gamma_l\) only in the first training third, then vanilla ELBO.
- **Not a tighter bound:** optional encoder IAF is cheap and small; the headline numbers are
  from the architecture + residual \(q\). Evaluation still uses an IWAE estimate.

## Related

- introduces [[2020-vahdat-nvae]] — NVAE: depthwise decoder cells, residual Normals, SR;
  CIFAR-10 2.91 bpd and first 256×256 likelihood VAE
- extends [[2013-kingma-vae]] — same SGVB / reparameterized ELBO, many groups instead of one
- extends [[2016-sonderby-ladder-vae]] — Ladder's top-down \(q\) at image scale (grey until
  that PR merges)
- applies [[ladder-vae-top-down-inference]] — bidirectional reuse of the generative top-down
  net (grey until that PR merges)
- applies [[passive-latent-dimensions]] — balancing + residual \(q\) fight group-level
  collapse; leftover channels still go passive because \(z\) is overcomplete
- contrasts [[choosing-latent-dimension]] — overcomplete spatial latents, not a swept small
  bottleneck
- contrasts [[vae-elbo-scrna-count-models]] — hierarchical image ELBO vs count-likelihood
  scRNA VAEs
