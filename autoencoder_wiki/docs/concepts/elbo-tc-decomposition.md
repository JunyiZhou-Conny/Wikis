---
title: ELBO total-correlation decomposition
type: concept
status: done
date: 2026-08-20
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/autoencoder
distilled_from:
  - "[[2018-chen-beta-tcvae]]"
  - "[[2013-kingma-vae]]"
---

# ELBO total-correlation decomposition

With a **factorized prior**, the VAE’s average encoder KL is not one knob. It splits into
**(i) index-code mutual information** \(I_q(z;n)\) between latents and the data index,
**(ii) total correlation** of the aggregate posterior \(q(z)\), and **(iii) dimension-wise KL**
of each marginal to the prior. β-weighting the whole KL therefore mixes information,
independence, and capacity.

## Why it matters / where it shows up

This is the analysis that turns “raise β” into a *targeted* regularizer. β-VAE
([[2017-higgins-beta-vae]]) inflates all three terms and often blurs reconstructions by
squeezing \(I(z;x)\). β-TCVAE ([[2018-chen-beta-tcvae]]) and FactorVAE
([[2018-kim-factor-vae]]) keep (i) and (iii) at weight 1 and raise only TC, so independence
pressure need not discard latent information. The same split also explains
[[passive-latent-dimensions]]: term (iii) is the per-axis complexity penalty; TC → 0 under
full collapse, so independence without reconstruction is vacuous.

## Details

- **Split (Chen et al., Eq. 2):**
  \(\mathbb{E}_n[\mathrm{KL}(q(z|n)\|p(z))] = I_q(z;n) + \mathrm{KL}(q(z)\|\prod_j q(z_j)) + \sum_j \mathrm{KL}(q(z_j)\|p(z_j))\).
- **Estimators differ:** β-TCVAE uses minibatch-weighted sampling of \(\log q(z)\) (biased,
  no extra network). FactorVAE estimates the same TC with a latent discriminator
  (density-ratio trick).
- **Eval companion:** the **mutual information gap (MIG)** scores axis-aligned compactness —
  for each known factor, the normalized MI gap between the top two latent dimensions.
- **Not identifiability:** a low-TC aggregate posterior is a *statistical* independence
  property, not a proof that the axes match “true” factors
  ([[unsupervised-disentanglement-impossibility]]; open PR, grey until merged).

## Related

- introduces [[2018-chen-beta-tcvae]] — writes the three-way split and trains β-TCVAE / MIG from it
- extends [[2013-kingma-vae]] — the unmodified ELBO already contains these three KL pieces
- extends [[2017-higgins-beta-vae]] — reinterprets β > 1 as an implicit TC (plus MI and dim-KL) penalty; open PR, grey until merged
- benchmarks [[2018-kim-factor-vae]] — same TC target, discriminator estimator; open PR, grey until merged
- applies [[passive-latent-dimensions]] — dim-wise KL / collapse as the unused-axis side of the same split
- contrasts [[monosemantic-features-vs-polysemantic-neurons]] — factorial generative codes vs post-hoc SAE features
