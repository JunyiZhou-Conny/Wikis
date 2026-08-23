---
title: Conditional VAE (observation-modulated prior)
type: concept
status: done
date: 2026-08-23
tags:
  - concept
  - domain/ml
  - topic/vae
  - method/vae
distilled_from:
  - "[[2015-sohn-cvae]]"
  - "[[2013-kingma-vae]]"
  - "[[2021-xu-scanvi]]"
---

# Conditional VAE (observation-modulated prior)

A **variational autoencoder** whose prior and decoder are functions of an extra observation \(x\): \(z\sim p_\theta(z|x)\), \(y\sim p_\theta(y|x,z)\). Training maximizes a variational bound on the *conditional* likelihood \(\log p(y|x)\), so one input can map to many structured outputs.

## Why it matters / where it shows up

Unconditional VAEs ([[2013-kingma-vae]]) model \(p(x)\). Many tasks in this wiki are actually **conditional**: generate a segmentation given an image, a class-conditional sample, or a transcriptome given batch / partial labels (scANVI). Without a stochastic \(z\) the model collapses to a single blurry mean; the CVAE keeps the modes. The train-time recognition net \(q(z|x,y)\) vs test-time prior \(p(z|x)\) gap is the recurring design tension (GSNN / hybrid objectives, later \(\beta\)-style KL weights).

## Details

- **Generative story:** \(x\) modulates \(p(z|x)\); decoder sees both \(x\) and \(z\). Setting \(p(z|x)=p(z)\) recovers the Kingma et al. 2014 class-conditional special case.
- **Bound:** \(-\mathrm{KL}(q(z|x,y)\,\|\,p(z|x)) + \mathbb{E}_q[\log p(y|x,z)]\), reparameterized SGVB.
- **Inference:** at test time sample (or take the mean of) \(p(z|x)\); with partial \(y\), iterate \(y_u \sim p(y_u|x,z)\) and \(z \sim q(z|x,y_o,y_u)\).
- **Not the same as a conditional *likelihood* bolted on a deterministic AE** — there is still a variational posterior and a KL to a (now input-dependent) prior.

## Related

- introduces [[2015-sohn-cvae]] — canonical CVAE / GSNN / hybrid derivation and CUB/LFW/MNIST results
- extends [[2013-kingma-vae]] — same ELBO + reparameterization; the likelihood being bounded is \(\log p(y|x)\)
- background-for [[2021-xu-scanvi]] — scANVI applies label-conditioned variational generation on the scVI backbone
- applies [[probabilistic-vae-vs-count-autoencoder]] — still the variational / recognition-model side of that split
- applies [[vae-elbo-scrna-count-models]] — conditional ELBO is the same skeleton later specialized to count decoders
