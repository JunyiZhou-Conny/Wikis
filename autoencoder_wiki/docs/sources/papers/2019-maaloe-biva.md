---
title: "BIVA: A Very Deep Hierarchy of Latent Variables for Generative Modeling"
type: source
status: done
date: 2026-08-29
source_kind: paper
tier: A
venue: "NeurIPS"
year: 2019
authors: ["Maaløe", "Fraccaro", "Liévin", "Winther"]
approx_citations: 210
doi: "10.48550/arXiv.1902.02102"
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

# BIVA: A Very Deep Hierarchy of Latent Variables for Generative Modeling

Maaløe, Fraccaro, Liévin & Winther, *NeurIPS* 2019 (arXiv 1902.02102; NeurIPS 32:6548-6558).
The **canonical skip-connected bidirectional VAE**: a 15-layer stochastic stack that first
puts a non-autoregressive VAE on even footing with Glow / Flow++ on CIFAR-10.

Citation indexes split. OpenAlex ~82 on the NeurIPS/DTU record / ~71 on the arXiv DOI;
EmergentMind / Semantic Scholar ~209. Use ~210.

## Summary

By 2019 the VAE had a reputation problem. PixelCNN and Glow beat it on likelihood, and
everyone blamed the pixel-space reconstruction. This paper blames the *graph* instead.
A deep hierarchy keeps collapsing its upper latents, so the model never actually uses
the extra stochastic capacity. BIVA (Bidirectional-Inference VAE) fixes that with two
changes on top of the Ladder VAE. First, a **deterministic top-down path** skip-connects
every latent to all the ones above it. Second, each layer is split into a **bottom-up
(BU)** and a **top-down (TD)** unit, and the BU path is *stochastic*, so the top posterior
has covariance without adding extra auxiliary variables. The resulting L=15 model (29
stochastic variables) matches Flow++ at 3.08 bits/dim on CIFAR-10 with no PixelCNN decoder,
and the upper latents stay alive.

## Key claims / results

- **Skip connections keep the stack alive.** Figure 2: a 15-layer LVAE uses only its
  lowest 7 variables (KL to prior goes to 0 above that). The same architecture with
  skip connections (LVAE+) activates every layer. BIVA keeps all 29 variables active.
- **The extra BU path is not just extra depth.** Table 1, CIFAR-10, 1-sample ELBO:
  LVAE L=15 is 3.60 bits/dim (72M params); LVAE+ L=15 is 3.41 (73M); LVAE+ L=29 is
  3.45 (120M, *worse*); BIVA L=15 is **3.12** (103M). Doubling LVAE+ depth does not
  buy what the bidirectional posterior buys.
- **Non-autoregressive SOTA on CIFAR-10.** Table 4: BIVA L=15, 1000-sample IWAE
  **3.08 bits/dim**, tied with Flow++ and ahead of Glow (3.35) and DiscreteVAE++
  (3.38). Trails PixelCNN++ (2.92). ImageNet 32 is 3.96 (Table 13), between Glow
  (4.09) and Flow++ (3.86). CelebA 64 L=20 is 2.48 bits/dim; samples from the
  N(0,I) prior are sharp (Figure 3).
- **Static MNIST SOTA among non-autoregressive models.** Table 2, finetuned,
  1000 IW samples: **78.59 nats**. Beats Discrete VAE (81.01) and the 1-sample
  PixelRNN / VLAE numbers they quote. Dynamic MNIST 78.41, OMNIGLOT 91.34
  (Tables 10-11).
- **Semi-supervised MNIST with 100 labels.** Table 3: 0.83% ± 0.02 error, in the
  same band as SSLGAN (0.80%) and TripleGAN (0.91%). They bolt on the M2-style
  categorical y from Kingma et al. 2014.
- **Anomaly detection via a weaker bound.** Nalisnick et al. showed that the
  usual ELBO prefers SVHN when the model was trained on CIFAR-10. BIVA does
  that too at k=0 (Table 5: CIFAR 3.12 vs SVHN 2.28 bits/dim). The alternative
  bound L_{>k} (eq. 2) samples the *lower* latents from the prior and only
  encodes the top L-k. At k=13 the order flips: CIFAR 79.36 vs SVHN 121.04.
  FashionMNIST vs MNIST already works at k=0.

## Methodology

- **Generative graph.** At layers 1..L-1, z_i = (z^BU_i, z^TD_i). A deterministic
  top-down path d_{L-1}..d_1 summarizes z_{>i}. Conditionals are diagonal Gaussians.
  The likelihood p(x|z) sees z_1 and, through d, everything above. BU and TD units
  at the same level share the deterministic parameters going down (Figure 1a,
  Appendix B).
- **Bidirectional q.** Sequential: first the stochastic BU path
  q(z^BU_i | x, z^BU_<i), then the TD path that *reuses the generative
  parameters* q(z^TD_i | x, z^BU_<i, z_{>i}). Only z^BU_1 has a marginally
  factorized posterior. The top z_L inherits covariance by integrating out
  the stochastic BU variables (section 3.2).
- **Training.** Same ELBO as a VAE. Free bits λ=2 to survive the first epochs;
  binary-image runs then finetune at λ=0. Adamax. 1 and 1000 IW samples at
  eval. Natural-image decoder is the PixelCNN++ discretized logistic mixture.
  CIFAR L=15: 96-channel ResNet blocks, 38..10 latent feature maps, dropout 0.2
  on the encoder. CelebA L=20, 64 then 128 channels.
- **L_{>k} for OOD.** Encode only z_{>k}; draw z_{≤k} from the conditional
  prior. Weaker than the ELBO, but it forces the score to use the high-level
  codes instead of local pixel statistics.

## Related

- extends [[2013-kingma-vae]] — same reparameterized ELBO; replaces one Gaussian
  latent with a skip-connected L-layer hierarchy and a stochastic BU path
- extends [[2016-sonderby-ladder-vae]] — keeps Ladder's top-down q that shares
  generative parameters; adds skip connections and a *stochastic* bottom-up
  path (grey until that PR merges)
- extends [[2014-kingma-semi-supervised-dgm]] — M2-style categorical y plus a
  classifier on the BU features; 0.83% error at 100 MNIST labels (grey until
  that PR merges)
- benchmarks [[2016-burda-importance-weighted-autoencoders]] — reports L_1 and
  L_1e3 (K=1000) for every likelihood table (grey until that PR merges)
- introduces [[bidirectional-skip-inference]] — split each layer into BU/TD,
  skip-connect the generative path, make the bottom-up path stochastic
- applies [[passive-latent-dimensions]] — Figure 2 is the collapse diagnostic;
  skip connections stop whole *layers* from dying, which is the LVAE failure
  mode this paper is written against
- applies [[hierarchical-vae-architecture]] — same multi-scale stochastic
  stack NVAE later rebuilds with residual cells (grey until that PR merges)
- applies [[ladder-vae-top-down-inference]] — TD path still shares θ with the
  generative model (grey until that PR merges)
- contrasts [[vae-elbo-scrna-count-models]] — same hierarchical ELBO; decoder
  here is Bernoulli / discretized Logistics, not a count noise model
- contrasts [[choosing-latent-dimension]] — *over*-provisions (29 variables
  at L=15) and relies on skip connections to keep them active, rather than
  sweeping a small bottleneck
- contrasts [[2006-hinton-deep-autoencoder]] — stochastic hierarchy vs a
  single deterministic compressive code
- contrasts [[2023-bricken-towards-monosemanticity]] — end-to-end generative
  stack vs a post-hoc L1 dictionary on frozen activations
- [[Sources MOC]]
- [[Autoencoder MOC]]
