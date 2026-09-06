---
title: "Masked Autoregressive Flow for Density Estimation"
type: source
status: done
date: 2026-09-06
source_kind: paper
tier: A
venue: "NIPS 2017"
year: 2017
authors: ["Papamakarios", "Pavlakou", "Murray"]
approx_citations: 1300
doi: "10.48550/arXiv.1705.07057"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/autoencoder
  - method/normalizing-flow
---

# Masked Autoregressive Flow for Density Estimation

Papamakarios, Pavlakou & Murray, *NIPS 2017* (NeurIPS vol. 30:2338–2347; arXiv 1705.07057). The
**canonical MAF** — stack MADE Gaussian layers into a normalizing flow so an autoencoder-style
mask gives exact densities in one forward pass.

## Summary

A Gaussian autoregressive model is already a normalizing flow: sampling is
\(x_i = u_i\exp\alpha_i + \mu_i\) with \(\mu_i,\alpha_i\) functions of \(\mathbf{x}_{<i}\), the
inverse \(u_i=(x_i-\mu_i)\exp(-\alpha_i)\) is cheap, and the Jacobian is triangular
(\(|\det J^{-1}|=\exp(-\sum_i\alpha_i)\)). Stacking several such models — each modelling the
internal random numbers of the next — yields a deeper exact density. Implementing each layer as
a MADE (masked autoencoder) makes \(\mathbf{x}\mapsto\mathbf{u}\) and \(\log p(\mathbf{x})\) a
single parallel pass. The resulting **Masked Autoregressive Flow** is the density-estimation
dual of Inverse Autoregressive Flow and a strict generalization of Real NVP's coupling layer.

## Key claims / results

- **Autoregressive Gaussians are flows; stacking adds flexibility.** A single MADE with
  unimodal conditionals cannot fit \(p(x_1,x_2)=\mathcal{N}(x_2\mid 0,4)\,\mathcal{N}(x_1\mid x_2^2/4,1)\)
  in the \((x_1,x_2)\) order (Fig. 1b). A 5-layer MAF with the *same* order learns the
  multimodal conditionals (Fig. 1c).
- **MAF vs IAF is a computational dual.** MAF evaluates \(p(\mathbf{x})\) of any external
  datapoint in one pass and needs \(D\) sequential passes to sample; IAF samples (and scores
  its own samples) in one pass and needs \(D\) passes to score external \(\mathbf{x}\). Training
  MAF by maximum likelihood equals variationally fitting an implicit IAF to the base density
  (Eq. 9 / App. A).
- **Real NVP is a special case.** A coupling layer copies \(\mathbf{u}_{1:d}\) and
  scale-shifts the rest as a function of those \(d\) coordinates — the MAF (or IAF) recursion
  with \(\mu_i=\alpha_i=0\) for \(i\le d\) and \(\mu_i,\alpha_i=f(\mathbf{x}_{1:d})\) for
  \(i>d\).
- **UCI + BSDS300 (Table 1, test nats).** MAF is best or tied-best on 3/5 datasets: GAS
  **10.08** (MAF 10), MINIBOONE **−11.68 / −11.75** (MAF MoG 5 / MAF 5; pairwise test cannot
  separate those two), BSDS300 **156.36** (MAF MoG 5) — the best *single-model* number they
  report, ahead of Deep RNADE 155.2. MADE MoG wins POWER **0.40** and HEPMASS **−15.15**. MAF
  beats the paper's general-purpose Real NVP on every dataset.
- **Conditional images (Table 2, logit-space nats).** MADE MoG is best on MNIST
  (−1038.5 unconditional / −1030.3 class-conditional). MAF (10) is best on CIFAR-10
  (**3049 / 3058**; 4.31 / 4.30 bits/dim in App. E). MADE / MADE MoG collapse below a Gaussian
  baseline on CIFAR-10.
- **Density ≠ samples.** Generated MNIST/CIFAR images lack PixelCNN / image-specific Real NVP
  fidelity; the architecture is deliberately *general-purpose* (no convolutions or multi-scale
  coupling). Accurate \(p(\mathbf{x})\) is the goal, not photorealism.

## Methodology

- **Layer.** MADE with Gaussian conditionals outputs all \((\mu_i,\alpha_i)\) in one masked
  forward pass (Germain degree masks; every hidden degree present except on CIFAR-10, where
  degrees are sampled). Invert: \(u_i=(x_i-\mu_i)e^{-\alpha_i}\).
- **Stack.** MAF (5) and MAF (10) with standard-Gaussian base; MAF MoG (5) uses a 10-component
  MADE MoG as the base. First layer keeps the dataset order; each later layer **reverses** it.
  Batch-norm (invertible, App. B) sits between layers.
- **Conditional MAF.** Concatenate side-information \(\mathbf{y}\) as an unmasked extra input
  on every MADE; no connections from \(\mathbf{y}\) are dropped.
- **Training.** Adam, batch 100, \(\ell_2=10^{-6}\), early-stop 30 epochs on validation; hidden
  depth/width chosen on val (same grid for MADE, Real NVP, MAF). Code:
  `github.com/gpapamak/maf`.
- **Data.** UCI POWER / GAS / HEPMASS / MINIBOONE (Uria-style de-correlation + dequantization)
  and BSDS300 \(8\times 8\) patches; MNIST and CIFAR-10 in logit space after uniform
  dequantization (CIFAR train set also horizontally flipped).

## Related

- extends [[2006-hinton-deep-autoencoder]] — keeps the feed-forward AE compute graph; MADE
  masks turn it into a flow layer and stacking those layers is the density model
- contrasts [[2013-kingma-vae]] — exact change-of-variables \(\log p(\mathbf{x})\) vs an ELBO
  around an intractable marginal; the paper also notes conditional MAF as a flexible
  amortized inference network
- extends [[2015-germain-made]] — stacks MADE Gaussian layers (and optionally a MADE MoG base)
  so unimodal conditionals compose into a deeper exact density (grey until that daily-paper
  lands)
- contrasts [[2016-kingma-iaf]] — same MADE conditioner; MAF ties \((\mu,\alpha)\) to previous
  *data* (fast \(p(x)\)), IAF ties them to previous *noise* (fast sampling) (grey until that
  daily-paper lands)
- extends [[2015-rezende-normalizing-flows]] — same invertible-map density; replaces
  planar/radial steps with masked autoregressive affine layers aimed at density estimation
  (grey until that daily-paper lands)
- introduces [[masked-autoregressive-flow]] — stacked MADE-Gaussian maps as a
  one-pass-to-evaluate normalizing flow
- contrasts [[vae-elbo-scrna-count-models]] — reports test NLL of an exact density, not a
  reconstruction-plus-KL bound
- contrasts [[sparse-autoencoder-dictionary-learning]] — structured *zero* weights for
  autoregression vs overcomplete L1 sparsity for feature isolation
- contrasts [[2023-bricken-towards-monosemanticity]] — likelihood-trained masked AE stack vs
  post-hoc L1 SAE on frozen activations
- [[Sources MOC]]
- [[Autoencoder MOC]]
