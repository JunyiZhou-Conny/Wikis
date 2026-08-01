---
title: FactorVAE total-correlation penalty
type: concept
status: done
date: 2026-08-01
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/autoencoder
distilled_from:
  - "[[2018-kim-factor-vae]]"
  - "[[2013-kingma-vae]]"
---

# FactorVAE total-correlation penalty

A disentanglement regularizer that keeps the standard VAE ELBO and adds
\(\gamma\,\mathrm{KL}(q(z)\|\prod_j q(z_j))\) — **total correlation** of the aggregate
posterior — so latent dimensions become statistically independent without the extra
\(I(x;z)\) squeeze that β-weighting applies.

## Why it matters / where it shows up

β-VAE’s heavier per-example KL improves factor discovery but often blurs reconstructions.
Penalizing TC of \(q(z)\) targets the independence term in the KL decomposition more
directly, giving a better disentanglement–reconstruction trade-off on controlled factor
datasets. It is also a bridge between ELBO VAEs and adversarial aggregate-posterior
matching (AAE / related latent discriminators).

## Details

- **Quantity:** \(\mathrm{TC}(z)=\mathrm{KL}(q(z)\|\bar{q}(z))\) with
  \(\bar{q}(z)=\prod_j q(z_j)\) and \(q(z)=\mathbb{E}_{p_{\mathrm{data}}}[q(z|x)]\).
- **Estimator:** train a latent discriminator on joint codes vs dimension-permuted codes
  (density-ratio trick); stable because the match is in low-dimensional \(z\)-space.
- **Caveat:** TC → 0 also under posterior collapse; reconstruction (active latents) must
  stay informative — see [[passive-latent-dimensions]].
- **Eval companion:** FactorVAE’s majority-vote variance metric is a separate contribution
  used to score the resulting factorizations.

## Related

- introduces [[2018-kim-factor-vae]] — canonical FactorVAE objective + discriminator TC estimator
- extends [[2013-kingma-vae]] — adds aggregate TC on top of the ELBO / reparameterized VAE
- applies [[passive-latent-dimensions]] — independence without information is vacuous; collapse also zeros TC
- contrasts [[monosemantic-features-vs-polysemantic-neurons]] — factor independence of generative codes vs monosemantic SAE features
