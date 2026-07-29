---
title: "Convolutional Wasserstein Distances: Efficient Optimal Transportation on Geometric Domains"
type: source
status: done
date: 2026-07-29
source_kind: paper
tier: A
venue: "ACM TOG (SIGGRAPH) 2015"
year: 2015
authors: ["Solomon", "de Goes", "Peyré", "Cuturi", "Butscher", "Nguyen", "Du", "Guibas"]
approx_citations: 900
doi: "10.1145/2766963"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/math
  - domain/literature
  - topic/wasserstein
  - topic/convolutional-wasserstein
  - method/sinkhorn
  - method/convolutional-ot
---

# Convolutional Wasserstein Distances: Efficient Optimal Transportation on Geometric Domains

Solomon, de Goes, Peyré, Cuturi, Butscher, Nguyen, Du & Guibas, *ACM TOG / SIGGRAPH* 2015.
Canonical method for **entropic OT on images and meshes** without storing pairwise geodesic
costs — the computational root of convolutional / heat-kernel Sinkhorn.

## Summary

Discrete OT on graphics-scale domains (million-pixel images, dense triangle meshes) is blocked by
the \(O(n^2)\) coupling and pairwise-distance matrix. Building on Cuturi's entropic regularization,
this paper replaces the geodesic kernel \(K_\gamma = \exp(-d^2/\gamma)\) by a **heat / Gaussian
kernel** (Varadhan's short-time limit), so each Sinkhorn iteration is a **convolution** or a
pre-factored sparse linear solve rather than a dense matvec. The resulting
**convolutional Wasserstein distances** scale near-linearly in domain size and extend cleanly to
barycenters, displacement interpolation, and soft correspondence on geometric domains.

## Key claims / results

- Entropy-regularized \(W_2\) is the KL projection of a geodesic kernel onto the coupling polytope;
  approximating that kernel by the heat kernel \(H_{\gamma/2}\) yields a practical surrogate
  \(W_{2,H}\) computable without all-pairs distances.
- On images the heat kernel is an exact Gaussian convolution; on meshes it is an implicit-Euler
  diffusion solve against the cotangent Laplacian (Cholesky pre-factor once, back-substitute per
  Sinkhorn step).
- Optimal plans retain the Sinkhorn factorization \(\pi = D_v H_t D_w\) with area weights, so
  unknowns stay \(O(n)\) rather than \(O(n^2)\).
- Empirically orders of magnitude faster than LP transport and dense-kernel Sinkhorn on growing
  meshes; enables reflectance / BRDF interpolation, color transfer, shape barycenters on a
  \(100^3\) grid, and soft maps.

## Methodology

- Regularized primal: \(\inf_{\pi\in\Pi(\mu_0,\mu_1)}\iint d^2\,d\pi - \gamma H(\pi)\), rewritten as
  \(\gamma\bigl(1 + \min_\pi \mathrm{KL}(\pi\mid K_\gamma)\bigr)\).
- Kernel swap \(K_\gamma \approx H_{\gamma/2}\) via Varadhan; Algorithm 1 is area-weighted Sinkhorn
  with kernel application \(H_t(a\otimes\cdot)\) only.
- Barycenters / interpolation: iterative KL projections in the same convolutional algebra
  (related to Cuturi–Doucet and Benamou–Carlier–Cuturi scaling schemes).
- Domains: pixel grids, triangle meshes; same pattern applies wherever a discrete Laplacian /
  heat kernel exists (point clouds, tets, graphs).

## Related

- introduces [[convolutional-wasserstein]] — heat-kernel / convolutional Sinkhorn on geometric domains
- extends [[entropic-regularization-sinkhorn]] — replaces dense \(e^{-C/\gamma}\) matvecs by convolution / diffusion
- applies [[wasserstein-distance]] — scalable surrogate for \(W_2\) on images and meshes
- extends [[2013-cuturi-sinkhorn-distances]] — brings entropic OT to continuous geometric domains without pairwise costs
- background-for [[2019-peyre-computational-optimal-transport]] — Peyré coauthors; monograph surveys convolutional / geometric Sinkhorn
- [[Sources MOC]]
- [[Optimal Transport MOC]]
