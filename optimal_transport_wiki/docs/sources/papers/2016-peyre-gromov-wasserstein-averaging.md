---
title: "Gromov-Wasserstein Averaging of Kernel and Distance Matrices"
type: source
status: done
date: 2026-08-30
source_kind: paper
tier: A
venue: "ICML 2016"
year: 2016
authors: ["Peyré", "Cuturi", "Solomon"]
approx_citations: 400
doi: ""
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/gromov-wasserstein
  - method/gromov-wasserstein
  - method/sinkhorn
---

# Gromov-Wasserstein Averaging of Kernel and Distance Matrices

Peyré, Cuturi & Solomon, *ICML 2016*. The computational paper that made Gromov-Wasserstein
usable: entropic GW with an O(N³) tensor contraction, plus Fréchet barycenters of unaligned
similarity matrices. [[2018-alvarez-melis-gromov-wasserstein-alignment]] later uses this inner
solver for word-embedding alignment.

## Summary

Classical OT needs a registered ground cost. Distance and kernel matrices often are not
registered, and they need not even share a size: molecules have different atom counts, shapes
come with different samplings, embeddings sit in their own coordinates. This paper compares
those matrices with an entropically regularized Gromov-Wasserstein discrepancy (they also call
it a softassign criterion) and defines a barycenter as a Fréchet mean under that discrepancy.
The GW objective is still a nonconvex quadratic assignment problem. For a family of losses that
includes L² and KL, the 4-tensor contraction L(C, C̄) ⊗ T reduces to matrix products, and each
projected-gradient step on the coupling is one Sinkhorn solve.

## Key claims / results

- Extends Mémoli's GW from L² on metric-measure spaces to arbitrary similarity or kernel
  matrices and to any loss L(a,b) = f₁(a) + f₂(b) − h₁(a)h₂(b). Square loss and KL both fit.
  With L = L², GW½ remains a distance on mm-spaces modulo measure-preserving isometries, as in
  Mémoli 2011.
- For those losses, L ⊗ T costs O(N₁² N₂ + N₂² N₁) rather than the naive O(N₁² N₂²). This is
  the reduction [[2018-alvarez-melis-gromov-wasserstein-alignment]] cites.
- Entropic GW_ε is nonconvex. KL-projected gradient with step 1/ε collapses to
  T ← T(L ⊗ T, p, q), one Sinkhorn projection per update. The cited inertial-FB theorem does
  not cover τ = 1/ε; they report that this step still converges in practice. For L = L² the
  iteration is Gold and Rangarajan softassign QAP.
- GW barycenter: min_C Σ_s λ_s GW_ε(C, C_s, p, p_s) with user-chosen barycenter size N.
  Block-coordinate: update each T_s by entropic GW, then C in closed form. L² keeps C PSD if
  the inputs are; KL keeps infinite divisibility (RBF kernels exp(−D²/σ²)).
- Shape tests: 500 rotated MNIST digit clouds as unaligned Euclidean distance matrices, often
  with fewer than 500 points; MDS of a 500×500 barycenter recovers a digit even from a random
  C init. Same construction on 2D shapes (Thakoor et al. 2007). Larger ε smooths the barycenter
  and cuts iteration count. Unsupervised k-means (k = 5) on 250 digits 0–4 as distance matrices
  puts every "1" in one cluster; 2 and 4 mix.
- Interpolation between two shapes: replacing Euclidean pairwise distances by inner geodesic
  distances respects articulation. KL on RBF kernels is more local (bandwidth-scale) than L²
  on raw distances.
- Quantum chemistry: 3-NN on raw N_s × N_s Coulomb matrices under GW (L²) scores MAE 10.83 /
  RMSE 29.27 on qm7 atomization energy. Hansen et al. 2013 Laplacian KRR is 3.07 / 4.84. They
  do not claim to beat the kernel methods. A metric k-NN on unpermuted, variable-size Coulomb
  matrices is already usable, against Hansen's remark that k-NN is inherently insufficient
  here.

## Methodology

- Input is a pair (C, p): C is any N×N similarity/distance/kernel, p a histogram on the rows
  (uniform if unknown). Couplings live in the Kantorovich polytope C(p, q).
- GW_ε(C, C̄, p, q) = min_{T ∈ C(p,q)} ⟨L(C, C̄) ⊗ T, T⟩ − ε H(T).
- Algorithm 1 nests three loops: block descent on {(T_s), C}, projected gradient on each T_s,
  and Sinkhorn for the KL projection onto the coupling polytope.
- p can be optimized; they keep it fixed. Code: `gpeyre/2016-ICML-gromov-wasserstein`.

## Related

- extends [[gromov-wasserstein-distance]] — entropic GW for general kernels, plus Fréchet
  barycenters of unaligned similarity matrices
- applies [[entropic-regularization-sinkhorn]] — each GW step is a Sinkhorn projection on the
  coupling polytope
- applies [[monge-kantorovich-formulations]] — couplings are Kantorovich plans; the cost is
  quadratic in the plan
- extends [[2013-cuturi-sinkhorn-distances]] — Sinkhorn is the inner solver for quadratic GW
- background-for [[2018-alvarez-melis-gromov-wasserstein-alignment]] — the cubic tensor
  contraction that paper uses as its GW iteration
- background-for [[2019-peyre-computational-optimal-transport]] — the later monograph surveys
  this GW / barycenter toolbox
- [[Sources MOC]]
- [[Optimal Transport MOC]]
