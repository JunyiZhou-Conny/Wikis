---
title: Ladder VAE top-down inference
type: concept
status: done
date: 2026-08-07
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/autoencoder
  - method/hierarchical-vae
distilled_from:
  - "[[2016-sonderby-ladder-vae]]"
  - "[[2013-kingma-vae]]"
---

# Ladder VAE top-down inference

A hierarchical VAE recognition pattern that **shares the generative model’s top-down dependency graph**: each layer’s approximate posterior is a precision-weighted combination of a bottom-up approximate Gaussian likelihood and the current generative prior \(p(z_i|z_{i+1})\).

## Why it matters / where it shows up

Standard VAEs compute \(q(z|x)\) purely bottom-up, so the encoder must chase a moving generative prior and deep stochastic stacks often leave upper layers inactive. Ladder-style inference gives every layer an explicit merge of data evidence and top-down context — the key idea that lets deep hierarchical VAEs actually use multiple stochastic layers. It is the classical reference point for later hierarchical / bidirectional VAEs (and for warm-up schedules that keep units alive early).

## Details

- **Upward pass:** deterministic MLPs produce \((\hat\mu_{q,i},\hat\sigma^2_{q,i})\) from \(x\).
- **Downward pass:** sample / parameterize from the top; at each layer combine likelihood precision \(\hat\sigma^{-2}_{q,i}\) with prior precision \(\sigma^{-2}_{p,i}\) (Gaussian–Gaussian update).
- **Same generative model as a layered VAE** — only \(q\) changes; parameter count stays comparable.
- **Training companions:** batch norm + KL warm-up (\(\beta:0\to 1\)) so units do not collapse before they represent anything — see [[passive-latent-dimensions]].

## Related

- introduces [[2016-sonderby-ladder-vae]] — canonical LVAE derivation, MNIST/OMNIGLOT/NORB hierarchy study
- extends [[2013-kingma-vae]] — amortized ELBO VAE with hierarchical latents and bidirectional recognition
- applies [[passive-latent-dimensions]] — warm-up and per-unit KL maps as anti-collapse tools for deep stochastic stacks
- contrasts [[vae-elbo-scrna-count-models]] — same ELBO core; LVAE’s contribution is hierarchical inference structure, not count likelihoods
