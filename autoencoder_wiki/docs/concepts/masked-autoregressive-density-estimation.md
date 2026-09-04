---
title: Masked autoregressive density estimation
type: concept
status: done
date: 2026-09-04
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/autoencoder
distilled_from:
  - "[[2015-germain-made]]"
  - "[[2006-hinton-deep-autoencoder]]"
  - "[[2013-kingma-vae]]"
---

# Masked autoregressive density estimation

Zero selected encoder/decoder weights so each reconstructed coordinate \(\hat{x}_d\) may depend
only on earlier inputs \(\mathbf{x}_{<d}\). The product rule then turns a standard reconstruction
loss into an exact joint \(p(\mathbf{x})=\prod_d p(x_d\mid\mathbf{x}_{<d})\), evaluable in one
forward pass.

## Why it matters / where it shows up

Unmasked autoencoders ([[2006-hinton-deep-autoencoder]]) can copy the input through a wide hidden
layer, so their reconstruction loss is **not** a normalized likelihood. Variational autoencoders
([[2013-kingma-vae]]) keep a proper generative model by optimizing an **ELBO** instead of \(p(x)\).
Masking is the third option: keep the AE compute graph, force it to be autoregressive, and report
exact test NLL. MADE is the canonical construction; later inverse-autoregressive flows reuse the
same masked conditioner so a VAE posterior can be both flexible and cheap to sample.

## Details

- **Masks from integers.** Assign hidden unit \(k\) in layer \(l\) an integer \(m^l(k)\) = max
  number of inputs it may see; set \(M^W_{k,d}=\mathbf{1}_{m(k)\ge d}\) and
  \(M^V_{d,k}=\mathbf{1}_{d>m(k)}\). The composed input→output connectivity is strictly
  lower-triangular.
- **Why the loss becomes a likelihood.** With \(p(x_d=1\mid\mathbf{x}_{<d})=\hat{x}_d\), binary
  cross-entropy equals \(-\log p(\mathbf{x})\). Unmasked, the same formula can assign mass 1 to
  every \(\mathbf{x}\).
- **Cost.** One masked forward pass (\(O(DK+K^2+D^2)\)), not NADE's \(D\) sequential passes.
  Order- and connectivity-agnostic training recycles one weight set across many orderings; too
  many masks over-regularize.
- **Downstream.** The same MADE block is the workhorse conditioner in inverse autoregressive
  flow (IAF) and masked autoregressive flow (MAF).

## Related

- introduces [[2015-germain-made]] — MADE: deep / order-agnostic masked AE, UCI + binarized MNIST
- extends [[2006-hinton-deep-autoencoder]] — reconstructive AE whose unmasked loss is *not* a density
- contrasts [[2013-kingma-vae]] — exact autoregressive NLL vs amortized ELBO
- contrasts [[sparse-autoencoder-dictionary-learning]] — mask-for-likelihood vs L1-for-features
- background-for [[2016-kingma-iaf]] — IAF inverts a MADE-style Gaussian autoregressive model
