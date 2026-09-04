---
title: "MADE: Masked Autoencoder for Distribution Estimation"
type: source
status: done
date: 2026-09-04
source_kind: paper
tier: A
venue: "ICML 2015"
year: 2015
authors: ["Germain", "Gregor", "Murray", "Larochelle"]
approx_citations: 1700
doi: "10.48550/arXiv.1502.03509"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/autoencoder
---

# MADE: Masked Autoencoder for Distribution Estimation

Germain, Gregor, Murray & Larochelle, *ICML 2015* (PMLR 37:881–889; arXiv 1502.03509). The
**canonical masked autoencoder** — a single feed-forward pass that is also a properly normalized
autoregressive density.

## Summary

A vanilla autoencoder's reconstruction loss is not a log-likelihood: if the hidden layer can copy
the input, the implied \(q(\mathbf{x})=\prod_d \hat{x}_d^{x_d}(1-\hat{x}_d)^{1-x_d}\) can be 1 for
every \(\mathbf{x}\) and is therefore unnormalized. MADE elementwise-masks the encoder/decoder
weights so each output \(\hat{x}_d\) is a function of \(\mathbf{x}_{<d}\) only. The product rule
then makes the usual binary cross-entropy a valid \(-\log p(\mathbf{x})\), while evaluation stays
one autoencoder forward pass (plus cheap mask multiplies) instead of the \(D\) sequential passes
required by NADE. Deep stacks, order-agnostic training, and connectivity-agnostic mask resampling
are all obtained by assigning each hidden unit an integer \(m^l(k)\) (maximum number of inputs it
may depend on) and building the masks from those integers.

## Key claims / results

- **Autoregressive masks turn an AE into a density.** With \(p(x_d=1\mid\mathbf{x}_{<d})=\hat{x}_d\),
  the binary cross-entropy equals \(-\log p(\mathbf{x})\). The product of the input and output
  masks is strictly lower-triangular, so no path reaches output \(d\) from input \(\ge d\).
- **One pass, not \(D\).** Exact test NLL is \(O(DK+D^2)\) (one hidden layer) or
  \(O(DK+K^2+D^2)\) (two); NADE / EoNADE still pay a factor of \(D\) (or \(RD\)) sequential
  passes. On a K20, an 8000-unit MADE epoch is faster than a 500-unit NADE epoch.
- **Shallow MADE recovers Bengio & Bengio (2000); depth and randomization are the new knobs.**
  Sampling a finite list of input orderings and hidden connectivities (or sampling them
  unbounded) yields an ensemble at test time; too many masks over-regularize (MNIST 1-layer dip
  near 8 masks; 2-layer still improving at 32–64).
- **UCI binary suite (Table 4):** MADE is best or tied on Adult (13.12), Connect4 (11.90),
  Mushrooms (9.68); mask sampling drops DNA from 83.63 to **79.66**, beating EoNADE 16-order
  (82.31) and DARN (81.04). Conditioning-on-mask weights (\(U^l\)) barely matter except on
  NIPS-0-12.
- **Binarized MNIST (Table 6):** 2-layer MADE / 32 masks reaches **86.64 nats**, better than
  1-layer NADE (88.33) and 1-layer EoNADE-128 (87.71), still short of 2-layer EoNADE-128 (85.10)
  and the intractable DARN / DBN numbers (~84). Samples are not nearest-neighbour copies of the
  training set.

## Methodology

- **Architecture.** Binary observations; hidden \(\mathbf{h}=g(\mathbf{b}+(\mathbf{W}\odot\mathbf{M}^W)\mathbf{x})\),
  reconstruction \(\hat{\mathbf{x}}=\mathrm{sigm}(\mathbf{c}+(\mathbf{V}\odot\mathbf{M}^V)\mathbf{h})\).
  Optional strictly lower-triangular input–output skip \(\mathbf{A}\odot\mathbf{M}^A\). Deep MADE
  samples \(m^l(k)\) uniformly from \(\{\min_{k'}m^{l-1}(k'),\dots,D-1\}\) and sets
  \(M^{W^l}_{k',k}=\mathbf{1}_{m^l(k')\ge m^{l-1}(k)}\), \(M^V_{d,k}=\mathbf{1}_{d>m^L(k)}\).
- **Training.** SGD, batch 100, early-stop lookahead 30. UCI: 500 units/layer, Adadelta,
  ReLU/Softplus, 1–2 layers, 1–32 or unbounded masks. MNIST: Adagrad, ReLU, **8000** units,
  1–2 layers, 1–64 masks; no conditioning weights.
- **Order-agnostic use.** A random permutation of \(\mathbf{m}^0=[1,\dots,D]\) is an input
  ordering; observed-before-missing orderings make imputation one forward pass. Test ensembles
  average \(p(\mathbf{x})\) over the trained mask list (or 1000 freshly sampled masks).

## Related

- extends [[2006-hinton-deep-autoencoder]] — same encoder/decoder reconstruction skeleton; masks
  the weights so the loss is a normalized joint rather than an unconstrained reconstruction
- contrasts [[2013-kingma-vae]] — exact one-pass \(-\log p(\mathbf{x})\) vs an ELBO around an
  intractable marginal with a diagonal-Gaussian prior
- contrasts [[2023-bricken-towards-monosemanticity]] — structured *zero* weights for
  autoregression vs overcomplete L1 sparsity for feature isolation
- introduces [[masked-autoregressive-density-estimation]] — binary masks from per-unit
  connectivity integers as the mechanism that makes an AE a density
- contrasts [[sparse-autoencoder-dictionary-learning]] — two different AE constraints (mask vs
  L1 / overcomplete dictionary), aimed at likelihood vs interpretability
- background-for [[2016-kingma-iaf]] — IAF's conditioner is a MADE (grey until that daily-paper
  lands)
- [[Sources MOC]]
- [[Autoencoder MOC]]
