---
title: InfoVAE objective (MI + aggregate prior matching)
type: concept
status: done
date: 2026-08-03
tags:
  - concept
  - domain/ml
  - topic/vae
  - method/mmd
  - method/infovae
distilled_from:
  - "[[2019-zhao-infovae]]"
  - "[[2013-kingma-vae]]"
---

# InfoVAE objective (MI + aggregate prior matching)

A VAE training family that **explicitly weights** (i) how hard to match the *aggregated* encoded distribution \(q_\phi(z)\) to the prior and (ii) how much mutual information \(I(x;z)\) to keep — instead of leaving both choices implicit in the ELBO.

## Why it matters / where it shows up

Plain ELBO can look good while amortized \(q(z|x)\) is wrong, or while a flexible decoder ignores \(z\) entirely ([[passive-latent-dimensions]]). InfoVAE (esp. **MMD-VAE**) is the standard reference when people replace per-example KL with aggregate MMD/adversarial matching *and* argue for an information term. It sits next to WAE/AAE on the aggregate-matching fork off Kingma & Welling.

## Details

- **Knobs:** \(\lambda\) scales \(D(q_\phi(z)\|p(z))\); \(\alpha\) scales \(I_q(x;z)\). Tractable rewrite mixes reconstruction, weighted per-example KL, and an aggregate divergence (MMD / Stein / adversarial).
- **Special cases:** ELBO (\(\alpha=0,\lambda=1\)); \(\beta\)-VAE when \(\alpha+\lambda-1=0\); AAE when \(\alpha=\lambda=1\) with JS.
- **Practical default from the paper:** \(\lambda\) large enough to balance \(\mathcal{X}\) vs \(\mathcal{Z}\) losses; \(\alpha=0\) for simple decoders, \(\alpha=1\) when information preference is a risk; prefer MMD for stability.

## Related

- introduces [[2019-zhao-infovae]] — canonical InfoVAE / MMD-VAE derivation and experiments
- extends [[2013-kingma-vae]] — same amortized VAE skeleton; objective generalized beyond ELBO
- applies [[passive-latent-dimensions]] — targets the “decoder ignores \(z\)” / unused-code failure
- contrasts [[vae-elbo-scrna-count-models]] — count-model ELBO path vs InfoVAE’s MI + aggregate-\(D\) path
