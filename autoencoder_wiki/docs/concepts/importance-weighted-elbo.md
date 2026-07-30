---
title: Importance-weighted ELBO (IWAE bound)
type: concept
status: done
date: 2026-07-30
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/autoencoder
  - method/vae
distilled_from:
  - "[[2016-burda-importance-weighted-autoencoders]]"
  - "[[2013-kingma-vae]]"
---

# Importance-weighted ELBO (IWAE bound)

The **importance-weighted ELBO** \(\mathcal{L}_k\) lower-bounds \(\log p(x)\) by the log of the average of \(k\) importance weights \(w_i=p(x,h_i)/q(h_i|x)\) with \(h_i\sim q(h|x)\). For \(k=1\) it is the ordinary VAE ELBO; larger \(k\) yields a monotonically tighter bound and softens the pressure that every recognition sample must explain the observation.

## Why it matters / where it shows up

This is the canonical fix for “the VAE bound is too strict”: multi-sample IW training lets the recognition net put only part of its mass on good explanations, which in practice activates more latent dimensions and improves held-out likelihood without changing the encoder/decoder architecture. Many later VAE likelihood estimators and tight-bound trainers cite this construction.

## Details

- **Bound:** \(\log p(x)\ge\mathcal{L}_{k+1}\ge\mathcal{L}_k\), with \(\mathcal{L}_k\to\log p(x)\) as \(k\to\infty\) when weights are bounded.
- **Gradient:** reparameterize \(k\) samples; weight each \(\nabla\log w_i\) by the normalized importance weight \(\tilde{w}_i\).
- **Cost:** naive training scales forward/backward work with \(k\); a single weighted backward sample reduces compute at higher gradient variance.
- **Not the same as multi-sample VAE:** estimating \(\nabla\mathcal{L}_1\) with \(k>1\) Monte Carlo samples barely helps; optimizing \(\mathcal{L}_k\) itself is what tightens the bound.

## Related

- introduces [[2016-burda-importance-weighted-autoencoders]] — canonical IWAE paper (ICLR 2016)
- extends [[2013-kingma-vae]] — recovers the standard ELBO at \(k=1\); multi-sample IW is the generalization
- applies [[passive-latent-dimensions]] — tighter IW training reactivates dimensions the VAE bound had collapsed
- contrasts [[vae-elbo-scrna-count-models]] — same ELBO family, different tightness; scRNA models still choose the count likelihood separately
