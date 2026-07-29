---
title: Convolutional Wasserstein
type: concept
status: done
date: 2026-07-29
tags:
  - concept
  - domain/ml
  - domain/math
  - topic/wasserstein
  - topic/convolutional-wasserstein
  - method/convolutional-ot
  - method/sinkhorn
distilled_from:
  - "[[2015-solomon-convolutional-wasserstein]]"
  - "[[2013-cuturi-sinkhorn-distances]]"
  - "[[2019-peyre-computational-optimal-transport]]"
---

# Convolutional Wasserstein

**Convolutional Wasserstein** distances are entropy-regularized OT costs whose Sinkhorn kernel is
implemented by **Gaussian convolution** (images) or **heat diffusion** (meshes), not by an
explicit pairwise geodesic cost matrix.

## Why it matters / where it shows up

Standard Sinkhorn still needs \(K = e^{-C/\gamma}\) in memory. On graphics domains that matrix is
impossible; swapping in a heat kernel keeps the Sinkhorn algebra while each iteration costs a
near-linear convolution or sparse solve — the route that made Wasserstein barycenters and soft
maps practical on images and triangle meshes.

## Details

- **Varadhan link:** short-time heat kernel \(H_t\) recovers geodesic distance,
  \(d^2(x,y) = \lim_{t\to 0}[-2t\ln H_t(x,y)]\), so \(K_\gamma \approx H_{\gamma/2}\)
  ([[2015-solomon-convolutional-wasserstein]]).
- **Algorithm:** area-weighted Sinkhorn with kernel application only — \(\pi = D_v H_t D_w\) —
  extending the entropic factorization of [[2013-cuturi-sinkhorn-distances]].
- **Downstream:** same convolutional primitive yields barycenters, displacement interpolation, and
  soft correspondence; surveyed among geometric / scalable OT tools in
  [[2019-peyre-computational-optimal-transport]].

## Related

- introduces [[2015-solomon-convolutional-wasserstein]] — defines convolutional / heat-kernel Wasserstein on geometric domains
- extends [[2013-cuturi-sinkhorn-distances]] — Sinkhorn with convolution/diffusion instead of dense kernels
- background-for [[2019-peyre-computational-optimal-transport]] — monograph treatment of geometric entropic OT
- extends [[entropic-regularization-sinkhorn]] — a domain-structure-aware realization of Sinkhorn
- applies [[wasserstein-distance]] — practical \(W_2\) surrogate on images and meshes
