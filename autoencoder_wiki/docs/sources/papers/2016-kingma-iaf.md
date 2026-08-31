---
title: "Improved Variational Inference with Inverse Autoregressive Flow"
type: source
status: done
date: 2026-08-31
source_kind: paper
tier: A
venue: "NIPS 2016"
year: 2016
authors: ["Kingma", "Salimans", "Jozefowicz", "Chen", "Sutskever", "Welling"]
approx_citations: 2700
doi: "10.48550/arXiv.1606.04934"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/vae
  - topic/autoencoder
  - method/vae
  - method/normalizing-flow
---

# Improved Variational Inference with Inverse Autoregressive Flow

Kingma, Salimans, Jozefowicz, Chen, Sutskever & Welling, *NIPS 2016* (arXiv 1606.04934; OpenAI). The **canonical IAF-VAE** — a normalizing-flow posterior that inverts an autoregressive Gaussian so sampling and log-density stay cheap in high-dimensional latent space.

## Summary

Diagonal-Gaussian \(q_\phi(z|x)\) is the default amortized posterior in [[2013-kingma-vae]], but it cannot match a tightly coupled true posterior, so the ELBO stays loose. Planar/radial flows ([[2015-rezende-normalizing-flows]]) fix the family in principle, yet each step funnels information through a rank-1 (or similarly thin) map, so they do not scale to image-sized latents. This paper turns the *inverse* of a Gaussian autoregressive density estimator (MADE / PixelCNN / WaveNet-style) into a normalizing flow: each IAF step is an elementwise affine transform whose scale and shift are autoregressive in the *current* \(z\), the Jacobian is triangular with \(\sigma\) on the diagonal, and the whole vector update runs in parallel. Coupled with a ResNet VAE (and, on CIFAR-10, a bidirectional hierarchical latent), IAF closes much of the gap to neural autoregressive likelihood models while sampling orders of magnitude faster.

## Key claims / results

- **IAF is the high-dimensional NF:** unlike planar/radial maps, one IAF step mixes *all* coordinates with a cheap \(\sum_i\log\sigma_i\) log-det, so depth \(T\) and MADE/PixelCNN width are practical knobs rather than a bottleneck-unit stack.
- **Expressivity tightens both VLB and IW likelihood:** on dynamically binarized MNIST (32-D latent, convolutional VAE), diagonal covariance is \(\mathrm{VLB}=-84.08\), \(\log p\approx-81.08\); IAF depth 8 / width 1920 reaches \(\mathrm{VLB}=-80.80\), \(\log p\approx-79.10\) (128-sample IW) — best published number they report on that protocol, beating HVI / IWAE / LVAE / DRAW+VGP in their table.
- **CIFAR-10 ResNet VAE + IAF:** 3.11 bits/dim (IW estimate), better than other published latent-variable models in the table (Deep Diffusion 5.40, Conv DRAW 3.58) and close to Gated PixelCNN (3.03) / PixelRNN (3.00).
- **Synthesis is parallel:** ResNet VAE sampling ~0.05 s/image vs naïve sequential PixelCNN ~52 s/image on a Titan X — the generative model is not autoregressive in pixels.
- **LSTM-style gated update is the stable parameterization:** \(\sigma_t=\mathrm{sigmoid}(s_t)\), \(z_t=\sigma_t\odot z_{t-1}+(1-\sigma_t)\odot m_t\), with forget-gate-like positive init on \(s_t\); reversing coordinate order between steps is volume-preserving and helps.
- **Linear IAF recovers a full-covariance Gaussian** (inverse Cholesky); a single MADE/PixelCNN step with hidden layers is the nonlinear generalization.

## Methodology

- **Flow:** \(z_0=\mu_0+\sigma_0\odot\varepsilon\), \(\varepsilon\sim\mathcal{N}(0,I)\); \(T\) autoregressive affine steps (Alg. 1); \(\log q(z_T|x)=-\sum_i\bigl(\tfrac12\varepsilon_i^2+\tfrac12\log(2\pi)+\sum_{t=0}^T\log\sigma_{t,i}\bigr)\). Extra encoder output \(h\) conditions every step.
- **Autoregressive nets:** 2-layer MADE on MNIST; masked PixelCNN (0–2 hidden layers) on CIFAR-10. Reverse variable order after each step.
- **MNIST:** one 32-D Gaussian stochastic layer; ResNet encoder/decoder with weight norm; report VLB and \(K=128\) IW \(\log p\).
- **CIFAR-10 ResNet VAE:** many stochastic feature-map layers inside wide pre-activation ResNet blocks; autoregressive *prior* \(p(z_l|z_{>l})\); **bidirectional inference** (deterministic bottom-up pass, then top-down posterior sampling, citing LVAE / Salimans 2016); each layer’s \(q(z_l|\cdot)\) is its own IAF.
- **Objective:** standard reparameterized ELBO; code at `openai/iaf`.

## Related

- extends [[2013-kingma-vae]] — same amortized ELBO / reparameterization; replaces diagonal-Gaussian \(q\) with a parallelizable autoregressive flow
- extends [[2015-rezende-normalizing-flows]] — keeps the finite-flow construction; replaces planar/radial rank-1 maps with inverse-autoregressive steps that scale to tensors
- benchmarks [[2016-burda-importance-weighted-autoencoders]] — MNIST table reports IWAE as a prior SOTA; IAF instead tightens the *single-sample* bound via richer \(q\)
- benchmarks [[2016-sonderby-ladder-vae]] — LVAE is a MNIST baseline; CIFAR ResNet VAE reuses Ladder-style bidirectional inference, with IAF on each layer’s posterior
- introduces [[inverse-autoregressive-flow]] — inverse of a Gaussian autoregressive model as a cheap-Jacobian normalizing flow
- applies [[normalizing-flow-posterior]] — IAF is the high-dimensional member of that family
- applies [[vae-elbo-scrna-count-models]] — same ELBO split; IAF attacks the KL / posterior-mismatch term, not the observation model
- [[Sources MOC]]
- [[Autoencoder MOC]]
