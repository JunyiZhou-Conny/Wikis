---
title: "Disentangling by Factorising (FactorVAE)"
type: source
status: done
date: 2026-08-01
source_kind: paper
tier: A
venue: "ICML 2018"
year: 2018
authors: ["Kim", "Mnih"]
approx_citations: 2100
doi: "10.48550/arXiv.1802.05983"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/vae
  - topic/autoencoder
  - method/vae
---

# Disentangling by Factorising (FactorVAE)

Kim & Mnih, *ICML 2018* (arXiv Feb 2018). The **canonical FactorVAE** paper — augments the VAE ELBO with a total-correlation (TC) penalty on the aggregate posterior so latents factorize across dimensions, improving the disentanglement–reconstruction trade-off over β-VAE.

## Summary

Unsupervised disentanglement seeks codes where each latent axis tracks one independent factor of variation. β-VAE achieves this by up-weighting the per-example KL, but that also shrinks mutual information \(I(x;z)\) and hurts reconstruction. FactorVAE keeps the standard VAE ELBO and adds an explicit penalty \(\gamma\,\mathrm{KL}(q(z)\|\bar{q}(z))\) — total correlation of the *aggregate* code distribution \(q(z)\) vs the product of its marginals — estimated with a latent-space discriminator via the density-ratio trick and a batch permutation that samples \(\bar{q}(z)\). On controlled 2D/3D shapes (and qualitative chairs/faces/CelebA), this yields higher disentanglement at matched reconstruction error than β-VAE, plus a new majority-vote metric that fixes a failure mode of Higgins et al.’s classifier score.

## Key claims / results

- **β-VAE’s trade-off is structural:** the KL decomposes as \(I(x;z)+\mathrm{KL}(q(z)\|p(z))\); raising β penalizes both, so independence pressure comes with information loss and blurrier reconstructions.
- **FactorVAE targets TC directly:** objective = VAE ELBO − \(\gamma\,\mathrm{TC}(z)\), still a lower bound on marginal likelihood; low TC is necessary but not sufficient (collapse to the prior also gives TC = 0).
- **Better Pareto front vs β-VAE:** on 2D Shapes, best mean FactorVAE disentanglement ≈ 0.82 at reconstruction ≈ 45 vs β-VAE ≈ 0.73 at the same error; 3D Shapes shows similar or better disentanglement at lower reconstruction error.
- **New supervised metric:** variance-based majority vote after per-dim std normalization; removes Higgins-metric hyperparameters and the “\(K-1\) factors suffice for 100%” failure mode.
- **InfoWGAN-GP comparison:** a stabilized InfoGAN variant scores poorly on 2D Shapes under matched evaluation, reinforcing VAE-family robustness for this protocol.

## Methodology

- **Model:** convolutional encoder/decoder VAE with diagonal-Gaussian \(q(z|x)\) and \(p(z)=\mathcal{N}(0,I)\); MLP discriminator \(D(z)\) estimates \(\mathrm{TC}(z)\approx\mathbb{E}_{q(z)}[\log D(z)/(1-D(z))]\).
- **Sampling \(\bar{q}(z)\):** permute each latent dimension independently across a minibatch (Alg. 1), then train \(D\) to tell joint codes from permuted ones (Alg. 2).
- **Hyperparameter:** \(\gamma\) trades TC pressure vs reconstruction (analogous to β, but without extra \(I(x;z)\) penalty).
- **Eval:** 2D Shapes / 3D Shapes with ground-truth factors; Higgins metric + new metric; latent traversals on 3D Chairs, 3D Faces, CelebA; log-likelihood / samples in appendix.

## Related

- extends [[2013-kingma-vae]] — same ELBO / reparameterized VAE, plus a TC penalty on the aggregate posterior for factorized codes
- contrasts [[2019-rolinek-vae-pca-directions]] — FactorVAE pushes axis-aligned independent factors via TC; Rolinek et al. explain when ordinary VAE latents align with PCA directions instead
- introduces [[factor-vae-total-correlation]] — discriminator-estimated total correlation as the disentanglement regularizer
- applies [[passive-latent-dimensions]] — notes TC = 0 under full collapse, so independence pressure must be paired with preserved reconstruction / active axes
- contrasts [[monosemantic-features-vs-polysemantic-neurons]] — generative-factor independence inside an end-to-end VAE vs post-hoc sparse features for LM superposition
- [[Sources MOC]]
- [[Autoencoder MOC]]
