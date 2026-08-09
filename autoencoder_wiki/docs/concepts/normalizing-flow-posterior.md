---
title: Normalizing-flow approximate posteriors
type: concept
status: done
date: 2026-08-09
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/autoencoder
  - method/normalizing-flow
distilled_from:
  - "[[2015-rezende-normalizing-flows]]"
  - "[[2013-kingma-vae]]"
---

# Normalizing-flow approximate posteriors

Build a flexible variational density by **pushing a simple base distribution through a chain of invertible maps**, correcting \(\log q\) with the sum of log absolute Jacobian determinants — so \(q_\phi(z|x)\) can be multimodal / tightly curved while staying reparameterizable and amortized.

## Why it matters / where it shows up

Diagonal-Gaussian recognition nets are the default in [[2013-kingma-vae|Kingma & Welling VAEs]], but they structurally cannot match many true posteriors. Normalizing-flow posteriors are the classical fix on the **\(q\)-family** axis (complementary to multi-sample bounds like IWAE): keep the generative model, enrich the encoder distribution until the KL gap shrinks. Planar/radial flows, NICE-style coupling, and later autoregressive / residual flows all instantiate the same idea.

## Details

- **Finite flow:** \(z_K=f_K\circ\cdots\circ f_1(z_0)\), \(z_0\sim q_0(\cdot|x)\); \(\ln q_K(z_K)=\ln q_0(z_0)-\sum_k\ln|\det\partial f_k/\partial z_{k-1}|\).
- **Cheap Jacobians matter:** planar / radial maps give \(O(D)\) log-dets; volume-preserving maps (det \(=1\)) push complexity into the transform design instead.
- **Amortization unchanged:** an inference network still predicts base parameters and flow parameters from \(x\); gradients flow with ordinary reparameterization.
- **Capacity knob:** increasing flow length \(K\) systematically tightens free energy when the true posterior is non-Gaussian ([[2015-rezende-normalizing-flows]]).

## Related

- introduces [[2015-rezende-normalizing-flows]] — planar/radial NF-VAEs, infinitesimal-flow taxonomy, MNIST/CIFAR DLGM study
- extends [[2013-kingma-vae]] — amortized ELBO VAE with a much richer recognition family
- contrasts [[2016-burda-importance-weighted-autoencoders]] — tighten the bound by changing \(q\) vs by importance-weighted multi-sample estimators
- applies [[vae-elbo-scrna-count-models]] — ELBO still splits into reconstruction + KL; flows target fidelity of \(q\) inside that KL
