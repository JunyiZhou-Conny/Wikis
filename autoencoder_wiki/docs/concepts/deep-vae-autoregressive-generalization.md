---
title: Deep VAE as autoregressive generalization
type: concept
status: done
date: 2026-08-28
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/autoencoder
  - method/hierarchical-vae
distilled_from:
  - "[[2021-child-vdvae]]"
  - "[[2013-kingma-vae]]"
---

# Deep VAE as autoregressive generalization

A hierarchical VAE with independent \(p(x|z)\) and \(N\) top-down stochastic layers can
implement any \(N\)-step autoregressive model (identity encoder, autoregression in the prior).
If a shorter parallel hierarchy exists, a \(K\)-layer VAE can learn that instead. Stochastic
*depth*, holding parameter count fixed, is then a real axis of ELBO improvement.

## Why it matters / where it shows up

The original VAE is one Gaussian code ([[2013-kingma-vae]]). Image likelihoods stayed with
PixelCNN-style models for years, which looks like an inductive-bias win for observing pixels
left-to-right. Child's claim is weaker and more useful. Those autoregressive models are a
special case of a *deep enough* VAE, so the gap was under-depth (BIVA 15, NVAE 30), not a
proof that latents cannot help. Once \(N\) reaches the 40–80 range, a smaller VAE beats
Gated PixelCNN on CIFAR-10 / ImageNet-32 / ImageNet-64 and samples in one forward pass
([[2021-child-vdvae]]). That is why later hierarchical image VAEs treat stochastic depth as
a first-class knob next to cell design ([[hierarchical-vae-architecture]]).

## Details

- **Worst case, \(N=D\).** Encoder copies each pixel into a latent in some order. Prior
  does the PixelCNN job. ELBO equals the autoregressive log-likelihood (VDVAE Prop. 1).
- **Better case, \(K\ll D\).** If some latents are conditionally independent given coarser
  ones, they can be emitted in parallel inside one layer (Prop. 2 / Fig. 2 right). Images
  are the motivating example. Low-res groups set global structure. High-res groups fill
  texture. FFHQ-256 reconstructions in VDVAE Fig. 4 look like that.
- **Depth \(\neq\) width.** On ImageNet-32, 41M-parameter nets still improve from 3 to 48
  stochastic layers when extra blocks are forced to share an input. More of those layers
  belong at high resolution.
- **Not a new bound.** Training is still the usual hierarchical ELBO. Reported numbers are
  ELBOs. Collapse avoidance is architectural (nearest-neighbor unpool, residual \(1/\sqrt{N}\)
  scaling), not free-bits.

## Related

- introduces [[2021-child-vdvae]] — VDVAE: 45–78 groups, CIFAR-10 2.87 bpd, one-eval sampling
- extends [[2013-kingma-vae]] — same SGVB objective. The single-layer VAE is the \(N=1\)
  end of this construction
- extends [[2020-vahdat-nvae]] — NVAE already pushed groups to ~30 with a heavier cell.
  VDVAE's claim is that going deeper still pays (grey until that PR merges)
- extends [[2016-sonderby-ladder-vae]] — Ladder supplies the shared top-down order this
  argument assumes (grey until that PR merges)
- applies [[hierarchical-vae-architecture]] — the cell / residual-\(q\) kit that makes large
  \(N\) trainable (grey until the NVAE concept lands)
- applies [[passive-latent-dimensions]] — unused coarse groups are a depth-scaling failure
  mode. VDVAE treats that as an upsampler / residual bug
- contrasts [[choosing-latent-dimension]] — the relevant size here is *number of stochastic
  groups*, especially at high res, not a swept bottleneck width
