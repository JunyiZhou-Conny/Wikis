---
title: Masked autoregressive flow (MAF)
type: concept
status: done
date: 2026-09-06
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/normalizing-flow
distilled_from:
  - "[[2017-papamakarios-maf]]"
  - "[[2013-kingma-vae]]"
  - "[[2006-hinton-deep-autoencoder]]"
---

# Masked autoregressive flow (MAF)

A **normalizing flow** built by stacking Gaussian autoregressive autoencoders (typically MADE
layers): each layer is an invertible affine map \(x_i = u_i\exp\alpha_i+\mu_i\) whose
\((\mu_i,\alpha_i)\) depend only on earlier *data* coordinates, so \(\log p(\mathbf{x})\) is one
masked forward pass and sampling is sequential in \(D\).

## Why it matters / where it shows up

Unmasked autoencoders ([[2006-hinton-deep-autoencoder]]) reconstruct but do not define a
normalized density. VAEs ([[2013-kingma-vae]]) keep a generative model by optimizing an
**ELBO**. MAF is the third option for *exact* \(p(\mathbf{x})\): treat a Gaussian MADE as a
flow, then stack several of them (reversing coordinate order each layer) so unimodal
conditionals compose into a flexible joint. That is the density-estimation dual of inverse
autoregressive flow — same conditioner, opposite sequential bottleneck — and the reason later
likelihood-free / sequential-Monte-Carlo work can drop in a general-purpose neural density.

## Details

- **One layer is already a flow.** Inverse \(u_i=(x_i-\mu_i)e^{-\alpha_i}\); triangular Jacobian
  with \(\log|\det J^{-1}|=-\sum_i\alpha_i\). Masking (Germain degrees) evaluates all
  \((\mu,\alpha)\) at once.
- **Stacking models the noise.** Layer \(k+1\) density-estimates the \(\mathbf{u}\) of layer
  \(k\); the base is usually \(\mathcal{N}(0,I)\), or a MADE mixture of Gaussians (MAF MoG).
- **Dual of IAF.** Tie \((\mu,\alpha)\) to \(\mathbf{x}_{<i}\) → fast external likelihood, slow
  sampling (MAF). Tie them to \(\mathbf{u}_{<i}\) → fast sampling, slow external likelihood
  (IAF). MLE on MAF is variational training of that implicit IAF.
- **Real NVP is the block-sparse special case** (copy \(d\) coordinates; affine-transform the
  rest as a function of those \(d\) only).

## Related

- introduces [[2017-papamakarios-maf]] — derivation, MAF/IAF/Real-NVP relationships, UCI +
  BSDS300 + MNIST/CIFAR-10 densities
- extends [[2006-hinton-deep-autoencoder]] — feed-forward AE graph reused as a masked flow
  layer rather than a compressive bottleneck
- contrasts [[2013-kingma-vae]] — exact change-of-variables NLL vs amortized ELBO
- extends [[2015-germain-made]] — MADE is the per-layer conditioner (grey until that
  daily-paper lands)
- contrasts [[2016-kingma-iaf]] — inverse computational trade-off, same MADE block (grey until
  that daily-paper lands)
- contrasts [[vae-elbo-scrna-count-models]] — exact density vs reconstruction + KL
