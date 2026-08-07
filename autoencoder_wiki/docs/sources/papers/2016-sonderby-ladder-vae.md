---
title: "Ladder Variational Autoencoders"
type: source
status: done
date: 2026-08-07
source_kind: paper
tier: A
venue: "NIPS 2016"
year: 2016
authors: ["Sønderby", "Raiko", "Maaløe", "Sønderby", "Winther"]
approx_citations: 1000
doi: "10.48550/arXiv.1602.02282"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/vae
  - topic/autoencoder
  - method/vae
  - method/hierarchical-vae
---

# Ladder Variational Autoencoders

Sønderby, Raiko, Maaløe, Sønderby & Winther, *NIPS 2016* (arXiv 1602.02282). The **canonical Ladder VAE (LVAE)** — keeps a hierarchical generative model but replaces bottom-up recognition with a precision-weighted top-down posterior that merges generative priors with a data-dependent approximate likelihood.

## Summary

Deep VAEs with several layers of dependent stochastic latents are expressive but hard to train: purely bottom-up \(q_\phi(z|x)\) (standard VAE recognition) poorly matches a changing top-down generative prior early in training, and higher layers often collapse. LVAE keeps the same hierarchical generative model \(p_\theta(z_L)\prod_i p_\theta(z_i|z_{i+1})\) and instead builds the approximate posterior with the **same top-down dependency structure**, recursively correcting each layer’s generative Gaussian with a bottom-up approximate likelihood via a **precision-weighted** merge (Ladder-Network style). With batch normalization and deterministic **warm-up** (gradually turning on the KL), LVAE gets stronger MNIST / OMNIGLOT / NORB likelihoods than deep bottom-up VAEs and uses a deeper, more distributed hierarchy of active units.

## Key claims / results

- **Inference, not generation, is the bottleneck:** VAE vs LVAE share the generative model and similar parameter counts; only the recognition graph changes.
- **Precision-weighted Ladder posterior:** upward deterministic pass produces \((\hat\mu_{q,i},\hat\sigma^2_{q,i})\); downward pass sets
  \(\sigma^{-2}_{q,i}=\hat\sigma^{-2}_{q,i}+\sigma^{-2}_{p,i}\) and
  \(\mu_{q,i}=(\hat\mu_{q,i}\hat\sigma^{-2}_{q,i}+\mu_{p,i}\sigma^{-2}_{p,i})/(\hat\sigma^{-2}_{q,i}+\sigma^{-2}_{p,i})\).
- **Deeper hierarchies actually help:** on MNIST, LVAE+BN+WU improves with each added stochastic layer up to five (64-32-16-8-4), reaching \(\mathcal{L}^{\mathrm{test}}_1=-85.23\) vs best VAE \(\approx-87.49\) (3 layers); IW estimate \(\mathcal{L}^{\mathrm{test}}_{5000}=-82.12\) (finetuned \(\approx-81.74\)).
- **Tighter bound + more active units:** LVAE’s one-sample ELBO is much closer to the IW likelihood than bottom-up VAEs; per-unit KL heatmaps show higher layers stay active (vanilla VAE cannot train them).
- **Warm-up + BN are crucial:** train first as a deterministic AE (\(\beta=0\)), linearly raise the KL weight to 1 over \(N_t\) epochs; BN further stabilizes multi-layer stochastic training.
- **Competitive with flexible \(q\) methods:** MNIST test LL in the same ballpark as IWAE / normalizing-flow VAE / VGP-VAE under their reported protocols (not a strict head-to-head).

## Methodology

- **Generative model:** hierarchical diagonal Gaussians \(p(z_i|z_{i+1})\), top prior \(\mathcal{N}(0,I)\); Bernoulli (MNIST/OMNIGLOT) or Gaussian (NORB) observation model.
- **LVAE recognition:** shared top-down structure with generative model; bottom-up MLP “likelihood” parameters merged by precision weighting (Eqs. 17–19).
- **Training:** Adam, minibatch 256, Theano/Lasagne; MNIST 2000 epochs, \(N_t=200\) warm-up; resampled Bernoulli binarization each epoch; optional finetune with annealed LR and more MC/IW samples.
- **Eval:** ELBO \(\mathcal{L}_1\) plus IW log-likelihood with \(K=5000\); layer ablations 1–5; per-unit \(\log\mathrm{KL}(q\|p)\) activity maps.

## Related

- extends [[2013-kingma-vae]] — same ELBO / reparameterized VAE; replaces single-level (or bottom-up hierarchical) recognition with Ladder top-down inference
- benchmarks [[2016-burda-importance-weighted-autoencoders]] — compares MNIST LL against IWAE (and NF / VGP VAEs) under related IW evaluation
- introduces [[ladder-vae-top-down-inference]] — precision-weighted merge of bottom-up likelihood with generative prior at each stochastic layer
- applies [[passive-latent-dimensions]] — warm-up + activity analysis explicitly fight early KL collapse of higher hierarchical units
- applies [[vae-elbo-scrna-count-models]] — same ELBO / IW bound machinery later specialized to count likelihoods in scVI-family models
- [[Sources MOC]]
- [[Autoencoder MOC]]
