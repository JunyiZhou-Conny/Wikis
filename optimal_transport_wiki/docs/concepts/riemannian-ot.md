---
title: Riemannian optimal transport
type: concept
status: done
date: 2026-08-29
tags:
  - concept
  - domain/math
  - topic/wasserstein
  - topic/neural-ot
distilled_from:
  - "[[2026-micheli-riemannian-neural-ot]]"
  - "[[2023-korotin-neural-optimal-transport]]"
---

# Riemannian optimal transport

Optimal transport when the ground space is a compact Riemannian manifold \((M,g)\) rather
than \(\mathbb{R}^d\). The cost is geodesic, usually \(c(x,y)=\tfrac12 d(x,y)^2\), and the
Monge map (when it exists) is \(T(x)=\exp_x(-\nabla\varphi(x))\) for a c-concave potential,
not a Euclidean gradient of a convex function.

## Why it matters / where it shows up

Angles, axes, and directions live on spheres and tori. Protein dihedrals, paleogeography,
robot orientations. A Euclidean OT solver pretends those points sit in ambient \(\mathbb{R}^n\)
and pays a cost that is not the manifold's. The catch is computational: discrete or
finite-site parameterizations of the map on \(M\) hit a curse of dimensionality in the
intrinsic dimension \(p\).

## Details

- **McCann structure.** If \(\mu\ll\mathrm{vol}_M\), the quadratic-cost OT map exists and
  is \(\mu\)-a.e. unique, recovered from a c-concave potential via the exponential map
  ([[2026-micheli-riemannian-neural-ot]], after McCann 2001). This is the manifold analogue
  of Brenier's \(\nabla\varphi\) formula.
- **c-transform, not ICNN convexity.** On \(M\) the structural constraint is c-concavity
  (\(\varphi=\psi^c\)). Euclidean neural OT often hard-codes convexity with ICNNs or learns
  an unconstrained map/plan ([[2023-korotin-neural-optimal-transport]]). RNOT takes the
  c-transform of a network on a landmark-distance embedding so the constraint is
  definitional.
- **Discretization vs continuous maps.** A map whose pushforward is supported on \(m\)
  sites cannot approximate an absolutely continuous target faster than \(m^{-1/p}\) in
  RMSE. Continuous neural maps dodge that quantization bound
  ([[2026-micheli-riemannian-neural-ot]]).

## Related

- introduces [[2026-micheli-riemannian-neural-ot]] — RNOT maps and the discrete-output CoD barrier
- contrasts [[2023-korotin-neural-optimal-transport]] — Euclidean neural OT (strong/weak costs, stochastic plans) as the flat-space counterpart
- extends [[neural-optimal-transport]] — amortized dual/map learning, now with manifold geometry baked in
- applies [[monge-kantorovich-formulations]] — Kantorovich semi-dual plus McCann's map formula
- background-for [[wasserstein-distance]] — \(W_2\) with geodesic ground cost
