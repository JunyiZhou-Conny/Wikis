---
title: Inverse autoregressive flow (IAF)
type: concept
status: done
date: 2026-08-31
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/autoencoder
  - method/normalizing-flow
distilled_from:
  - "[[2016-kingma-iaf]]"
  - "[[2013-kingma-vae]]"
---

# Inverse autoregressive flow (IAF)

A **normalizing-flow** step that is the *inverse* of sampling from a Gaussian autoregressive density: scale-and-shift each coordinate using an autoregressive network of the current \(z\), so the Jacobian is triangular, \(\log|\det J|=\sum_i\log\sigma_i\), and the whole vector update is parallel.

## Why it matters / where it shows up

Standard VAEs ([[2013-kingma-vae]]) use a factorized Gaussian encoder because sampling *and* \(\log q\) must be cheap per minibatch. Autoregressive *density* models (MADE, PixelCNN) are flexible but sequential to *sample*, so they are a bad direct posterior. IAF flips the arrow: use the inverse map as the flow, keep sequential work only in the (parallel) inverse, and the approximate posterior can capture high-dimensional dependencies that planar/radial flows cannot. That is the canonical high-D flexible-\(q\) move after [[2015-rezende-normalizing-flows|NF-VAE]].

## Details

- **One step:** encoder emits \((\mu_0,\sigma_0,h)\); \(z_0=\mu_0+\sigma_0\odot\varepsilon\); autoregressive net maps \((z_{t-1},h)\mapsto(m_t,s_t)\); gated update \(z_t=\sigma_t\odot z_{t-1}+(1-\sigma_t)\odot m_t\) with \(\sigma_t=\mathrm{sigmoid}(s_t)\).
- **Why inverse:** forward autoregressive sampling is \(O(D)\) sequential; the inverse \(\varepsilon=(y-\mu(y))/\sigma(y)\) has no cross-coordinate sequential dependence, so GPUs can apply it at once.
- **Special cases:** linear IAF = full-covariance Gaussian (inverse Cholesky); \(\sigma_t\equiv 1\) is volume-preserving; reversing order between steps is also volume-preserving.
- **Not the generative model:** IAF sits on \(q(z|x)\). The decoder can still be a parallel ResNet; that is why IAF-VAEs sample images much faster than PixelCNN while matching likelihoods.

## Related

- introduces [[2016-kingma-iaf]] — canonical IAF derivation, MNIST depth/width sweep, CIFAR-10 ResNet VAE
- extends [[2013-kingma-vae]] — amortized reparameterized ELBO with a much richer, still-parallel \(q\)
- applies [[normalizing-flow-posterior]] — IAF is a finite flow whose Jacobian stays \(O(D)\) even when \(z\) is a feature-map tensor
- contrasts [[vae-elbo-scrna-count-models]] — same ELBO; IAF changes the recognition family, not the count likelihood
