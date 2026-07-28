---
title: Adversarial autoencoder (aggregated posterior via GAN)
type: concept
status: done
date: 2026-07-28
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/autoencoder
  - method/autoencoder
distilled_from:
  - "[[2016-makhzani-adversarial-autoencoders]]"
  - "[[2013-kingma-vae]]"
---

# Adversarial autoencoder (aggregated posterior via GAN)

An **adversarial autoencoder (AAE)** trains an encoder–decoder with reconstruction loss while a **latent-space GAN** matches the **aggregated** posterior \(q(z)=\mathbb{E}_{p_d(x)}[q(z|x)]\) to a chosen prior \(p(z)\). Sampling from the prior and decoding then defines a generative model. Unlike a VAE, the regularizer acts on the mixture of codes, not on each per-example \(q(z|x)\), and needs only prior *samples*.

## Why it matters / where it shows up

This is the early, canonical fork off [[2013-kingma-vae]]: same AE generative story, different prior-matching geometry. Aggregate matching fills the latent space (fewer “holes”), admits non-analytic priors, and underpins later frameworks that recover AAE as a special case (e.g. WAE-GAN with squared cost). In this wiki it sits between the VAE foundation thread and other generative AE regularizers, and contrasts with post-hoc sparse dictionary AEs used for interpretability.

## Details

- **Two-phase SGD:** reconstruct \(x\); then train a discriminator on \(z\sim p(z)\) vs encoded codes and update the encoder to fool it.
- **Encoder flexibility:** deterministic, Gaussian (reparameterized), or noise-conditioned universal approximator posteriors.
- **Versus VAE ELBO:** drop per-point KL; adversarial cross-entropy encourages covering the whole prior rather than its modes.
- **Extensions:** bind mixture components to labels; dual adversaries for discrete class + continuous style; use for clustering and low-dim visualization.

## Related

- introduces [[2016-makhzani-adversarial-autoencoders]] — canonical AAE paper (ICLR 2016)
- contrasts [[2013-kingma-vae]] — aggregate adversarial matching vs per-example KL in the ELBO
- extends [[2006-hinton-deep-autoencoder]] — reconstructive AE plus latent GAN regularization for generation
- contrasts [[2023-bricken-towards-monosemanticity]] — generative code-matching AE vs overcomplete sparse AE for monosemantic features
- contrasts [[vae-elbo-scrna-count-models]] — count VAEs stay on the ELBO/KL path this concept steps off
- contrasts [[probabilistic-vae-vs-count-autoencoder]] — AAE is neither ELBO-VAE nor deterministic count AE
