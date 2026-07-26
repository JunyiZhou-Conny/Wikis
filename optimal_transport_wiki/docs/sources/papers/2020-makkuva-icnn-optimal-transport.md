---
title: "Optimal Transport Mapping via Input Convex Neural Networks"
type: source
status: done
date: 2026-07-26
source_kind: paper
tier: A
venue: "ICML 2020"
year: 2020
authors: ["Makkuva", "Taghvaei", "Oh", "Lee"]
approx_citations: 180
doi: "10.48550/arXiv.1908.10962"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/neural-ot
  - topic/wasserstein
  - method/neural-ot
  - method/icnn
---

# Optimal Transport Mapping via Input Convex Neural Networks

Makkuva, Taghvaei, Oh & Lee, *ICML 2020*. Canonical **ICNN dual / Brenier-map** solver for
continuous \(W_2\) OT — the method root that CellOT and related neural Monge-map work build on.

## Summary

Learning a continuous OT map from samples is hard: the Kantorovich dual (3) has pointwise
constraints that are awkward to enforce, and entropic/quadratic regularizers bias the recovered
map. This paper reparametrizes the dual so the search is over **convex potentials**, then replaces
the convex conjugate with a second convex function to obtain a **minimax** problem whose
saddle \(g\) has gradient equal to the Brenier OT map. Both potentials are parameterized by
**input-convex neural networks (ICNNs)** (Amos et al.), yielding a scalable stochastic solver for
deterministic \(W_2\) maps and a generative model that is initialization-stable and can represent
discontinuous transports via \(\nabla g\).

## Key claims / results

- Convexification of the \(W_2\) dual (Villani) plus Knott–Smith / Brenier: an optimal convex
  pair \((f,f^*)\) recovers the unique Monge map \(T^*=\nabla f^*\) when the source has a density.
- Theorem 3.3: \(W_2^2\) equals a **sup–inf** over convex \(f,g\) of
  \(\mathcal{V}_{P,Q}(f,g)+C_{P,Q}\), with
  \(\mathcal{V}=-\mathbb{E}_P[f]-\mathbb{E}_Q[\langle Y,\nabla g\rangle-f(\nabla g)]\); at
  optimality \(\nabla g\) is the OT map \(Q\to P\).
- Consistency + stability: exact saddle recovers the true map; approximate saddles control
  \(L^2\) map error via minimization/maximization gaps (Thm. 3.6 / Hütter–Rigollet).
- Empirically recovers checkerboard / Gaussian-mixture maps better than barycentric-OT,
  \(W_1\)-LP, and W2-GAN baselines; as a latent→data generator, the map is **robust to
  initialization** (unlike WGAN) and yields **sharp discontinuous supports**.
- Limitation called out by the authors: scaling the ICNN minimax to large high-dimensional
  datasets remains challenging.

## Methodology

- Start from Monge (1) / Kantorovich \(W_2\) (2); rewrite dual via \(f\leftarrow\tfrac12\|\cdot\|^2-f\)
  and reduce to a single convex \(f\) with conjugate \(f^*\) (4).
- Replace \(f^*\) by a free convex \(g\) and interchange to the minimax (5)–(6); optionally relax
  \(g\in\mathrm{CVX}\) to \(g\in L^1\) in practice.
- Parameterize \(f,g\) as ICNNs (nonnegative hidden weights, convex nondecreasing activations);
  train with alternating SGD on batches from \(P\) and \(Q\); recover \(T=\nabla g\).
- Generative use: push a simple latent \(Q\) through \(\nabla g\) to match target \(P\).

## Related

- introduces [[neural-optimal-transport]] — ICNN maximin dual as the canonical continuous \(W_2\) map solver
- applies [[monge-kantorovich-formulations]] — Brenier / Knott–Smith: OT map as gradient of a convex potential
- background-for [[wasserstein-distance]] — targets unregularized \(W_2^2\) rather than entropic surrogates
- background-for [[2023-bunne-cellot-neural-ot]] — CellOT instantiates this ICNN dual for single-cell perturbation maps
- contrasts [[2023-korotin-neural-optimal-transport]] — deterministic ICNN Monge maps vs Korotin's stochastic weak-cost plans
- [[Sources MOC]]
- [[Optimal Transport MOC]]
