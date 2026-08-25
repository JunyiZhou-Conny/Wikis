---
title: Probabilistic PCA (isotropic-noise factor analysis)
type: concept
status: done
date: 2026-08-25
tags:
  - concept
  - domain/ml
  - topic/dimensionality-reduction
  - topic/vae
distilled_from:
  - "[[1999-tipping-probabilistic-pca]]"
  - "[[2013-kingma-vae]]"
---

# Probabilistic PCA (isotropic-noise factor analysis)

**PPCA** is the statement that ordinary PCA is not just a projection: it is
**maximum-likelihood estimation** in the linear-Gaussian model
\(t = Wx + \mu + \varepsilon\) with isotropic noise \(\varepsilon\sim\mathcal{N}(0,\sigma^2 I)\).
The VAE is the same generative story with a nonlinear decoder and an approximate posterior.

## Why it matters / where it shows up

This is the hinge between the wiki's **PCA / linear-autoencoder** thread and the **VAE** thread.
Once PCA is a density, you get a likelihood, an EM algorithm, missing-data handling, mixtures,
and a principled noise variance (the average discarded eigenvalue). The Kingma–Welling VAE
keeps that latent-variable skeleton and drops conjugacy.

## Details

- **Model:** \(x\sim\mathcal{N}(0,I)\), \(t\mid x\sim\mathcal{N}(Wx+\mu,\sigma^2 I)\), so
  \(t\sim\mathcal{N}(\mu,\,WW^\top+\sigma^2 I)\). Factor analysis uses a *diagonal* noise
  covariance instead and does **not** recover principal axes
  ([[1999-tipping-probabilistic-pca]]).
- **MLE = principal subspace:** \(W_\mathrm{ML}=U_q(\Lambda_q-\sigma^2 I)^{1/2}R\);
  \(\sigma^2_\mathrm{ML}\) averages the discarded eigenvalues. \(R\) is an arbitrary rotation —
  the same “subspace, not axes” caveat as an unregularized linear autoencoder
  ([[linear-autoencoder-pca-equivalence]]).
- **Posterior mean ≠ PCA scores when \(\sigma^2>0\):** the latent mean shrinks toward the
  origin; \(\sigma^2\to 0\) recovers orthogonal PCA but makes the density singular.
- **VAE as nonlinear PPCA:** replace \(Wx+\mu\) with a neural decoder \(p_\theta(x\mid z)\)
  and the exact \(x\mid t\) posterior with an amortized encoder \(q_\phi(z\mid x)\); the ELBO
  is what you maximize when the marginal is no longer Gaussian ([[2013-kingma-vae]]).

## Related

- introduces [[1999-tipping-probabilistic-pca]] — the closed-form MLE, EM algorithm, and
  isotropic-vs-diagonal split from factor analysis
- background-for [[2013-kingma-vae]] — the VAE keeps the latent-variable generative model and
  replaces exact inference with the reparameterized ELBO
- contrasts [[2020-bao-regularized-lae-pca]] — reconstruction LAE vs likelihood PPCA for the
  same PC subspace
- background-for [[linear-autoencoder-pca-equivalence]] — generative counterpart of the
  LAE↔PCA subspace theorem
- background-for [[choosing-latent-dimension]] — \(q\) and \(\sigma^2_\mathrm{ML}\) as a
  model-based latent-size rule
