---
title: "Probabilistic Principal Component Analysis"
type: source
status: done
date: 2026-08-25
source_kind: paper
tier: A
venue: "JRSS Series B"
year: 1999
authors: ["Tipping", "Bishop"]
approx_citations: 4100
doi: "10.1111/1467-9868.00196"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/dimensionality-reduction
  - topic/vae
---

# Probabilistic Principal Component Analysis

Tipping & Bishop, *JRSS Series B* 1999. The **canonical PPCA paper** — shows that ordinary PCA is
maximum-likelihood estimation in a linear-Gaussian latent variable model with isotropic noise.
This is the linear density-estimation ancestor every VAE in this wiki generalizes.

## Summary

Standard PCA is usually derived as a variance-maximizing projection (Hotelling) or a minimum
squared-reconstruction projection (Pearson), with **no probability model** for the observations.
The paper puts PCA inside a **factor-analysis** latent variable model \(t = Wx + \mu + \varepsilon\)
with \(x \sim \mathcal{N}(0,I)\) and isotropic noise \(\varepsilon \sim \mathcal{N}(0,\sigma^2 I)\).
The induced observation model is \(t \sim \mathcal{N}(\mu,\,WW^\top + \sigma^2 I)\). Maximizing
that Gaussian likelihood recovers the **principal subspace**: the MLE \(W_\mathrm{ML}\) is the
leading eigenvectors of the sample covariance, scaled by \(\sqrt{\lambda_j - \sigma^2}\) and
defined only up to an orthogonal rotation \(R\); \(\sigma^2_\mathrm{ML}\) is the **average
discarded eigenvalue**. Non-principal eigenvector solutions are saddles, not local maxima. The
same likelihood also yields an EM algorithm, a missing-data treatment, and mixtures of local
PPCA models.

## Key claims / results

- **PCA is MLE of isotropic-noise factor analysis.** Stationary points of the likelihood have
  \(W = U_q(\Lambda_q - \sigma^2 I)^{1/2}R\); only the *principal* eigenvectors are the global
  maximum (Appendix A). This closes a gap left by Lawley (1953) / Anderson & Rubin (1956), who
  had the stationary-point form but not the global-max argument.
- **Lost-variance noise.** \(\sigma^2_\mathrm{ML} = \frac{1}{d-q}\sum_{j=q+1}^{d}\lambda_j\) — a
  model-based reading of the discarded spectrum, not a free hyperparameter.
- **Latent projection is not the usual PCA scores when \(\sigma^2>0\).** The posterior mean
  \(x\mid t = M^{-1}W_\mathrm{ML}^\top(t-\mu)\) shrinks toward the origin; \(\sigma^2\to 0\)
  recovers orthogonal PCA, but the density then becomes singular. Optimal reconstruction from
  that posterior mean is still available via a corrected decoder map.
- **Isotropic vs diagonal noise is the PCA / factor-analysis split.** Factor analysis (diagonal
  \(\Psi\)) is covariant under per-coordinate rescaling and does *not* recover principal axes;
  PPCA (isotropic \(\sigma^2 I\)) is covariant under rotation of the data axes, as PCA is, and
  the axes can be found incrementally.
- **Practical payoffs of the density.** EM handles missing-at-random coordinates; a mixture of
  PPCA components does simultaneous clustering + local visualization; \(q\) is a complexity
  knob for a Gaussian covariance (\(dq + 1 - q(q-1)/2\) free parameters). On Ripley's
  18-d / 38-example Tobamovirus data, \(q=2\) has the lowest bootstrap prediction error among
  isotropic / diagonal / PPCA / full-covariance Gaussians.

## Methodology

- Observation model \(t\mid x \sim \mathcal{N}(Wx+\mu,\,\sigma^2 I)\), latent prior
  \(x\sim\mathcal{N}(0,I)\), marginal \(t\sim\mathcal{N}(\mu,\,C)\) with \(C=WW^\top+\sigma^2 I\).
- Closed-form MLEs via the eigen-decomposition of the sample covariance \(S\); alternatively
  EM on the complete-data likelihood (latent \(x_n\) as missing), \(O(Ndq)\) per iteration if
  \(S\) is never formed explicitly.
- Posterior \(x\mid t \sim \mathcal{N}(M^{-1}W^\top(t-\mu),\,\sigma^2 M^{-1})\) with
  \(M=W^\top W+\sigma^2 I\).
- Demonstrations: Tobamovirus visualization with 20% values dropped at random; a
  three-component PPCA mixture; a parameter-count vs predictive-error table for covariance
  models.

## Related

- background-for [[2013-kingma-vae]] — the VAE is this linear-Gaussian latent model with a
  nonlinear decoder and amortized variational inference instead of exact \(x\mid t\)
- contrasts [[2020-bao-regularized-lae-pca]] — Bao recovers the *same* PC subspace from a
  reconstruction LAE; this paper recovers it as MLE of a density (and names the leftover
  rotation \(R\))
- background-for [[2019-rolinek-vae-pca-directions]] — the linear-VAE collapse onto PCA
  directions is this model; Rolínek explains why a *nonlinear* VAE still leans that way
- contrasts [[2006-hinton-deep-autoencoder]] — deep nonlinear reconstruction AE vs linear
  probabilistic PCA
- background-for [[1989-baldi-lae-pca]] — Baldi & Hornik's LAE landscape is the
  reconstruction-loss sibling of this likelihood (grey until that PR merges)
- introduces [[probabilistic-pca]] — PCA as MLE of isotropic-noise factor analysis
- background-for [[linear-autoencoder-pca-equivalence]] — the generative/likelihood side of
  the AE↔PCA subspace theorem, including the \(R\)-ambiguity
- background-for [[choosing-latent-dimension]] — \(\sigma^2_\mathrm{ML}\) and \(q\) as a
  likelihood-based latent-size knob
- [[Sources MOC]]
- [[Autoencoder MOC]]
