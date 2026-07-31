---
title: "Optimal Entropy-Transport problems and a new Hellinger–Kantorovich distance between positive measures"
type: source
status: done
date: 2026-07-31
source_kind: paper
tier: A
venue: "Inventiones Mathematicae"
year: 2018
authors: ["Liero", "Mielke", "Savaré"]
approx_citations: 210
doi: "10.1007/s00222-017-0759-8"
source_path: ""
tags:
  - source
  - domain/math
  - domain/literature
  - topic/unbalanced-ot
  - topic/wasserstein
  - method/unbalanced-ot
---

# Optimal Entropy-Transport problems and a new Hellinger–Kantorovich distance

Liero, Mielke & Savaré, *Inventiones Mathematicae* 2018 (vol. 211). The canonical
**entropy-transport** theory paper and co-introduction of the **Hellinger–Kantorovich**
distance — the pure-math sibling of Chizat et al.'s Wasserstein–Fisher–Rao metric.

## Summary

Classical Kantorovich OT enforces exact marginals, so source and target must have equal
mass. This paper relaxes those constraints: given nonnegative finite Radon measures
(possibly of unequal mass), one minimizes a linear transport cost plus two convex
**entropy / Csiszár \(f\)-divergence** penalties that measure how far the plan's marginals
deviate from the assigned measures. Part I develops existence, duality, and optimality
conditions for this general **Optimal Entropy-Transport (ET)** class. Part II specializes
to **logarithmic** entropies and constructs the **Hellinger–Kantorovich (HK)** geodesic
distance on nonnegative measures — an inf-convolution of Hellinger–Kakutani and
Kantorovich–Wasserstein — with cone-lifting, dynamic Benamou–Brenier, and Hamilton–Jacobi
dual characterizations.

## Key claims / results

- **Entropy-Transport** \(\mathsf{ET}(\mu_1,\mu_2)\) minimizes
  \(\mathscr{F}_1(\gamma_1|\mu_1)+\mathscr{F}_2(\gamma_2|\mu_2)+\int c\,d\gamma\) over
  couplings of possibly unequal mass; classical OT is the indicator-entropy special case.
- Duality \(\mathsf{ET}={\sf D}\) holds in great generality; for logarithmic entropy the dual
  keeps the \(\varphi_1\oplus\varphi_2\leq c\) constraint but replaces the linear dual objective
  with \(\int(1-e^{-\varphi_i})\,d\mu_i\).
- A third **homogeneous / marginal-perspective** formulation (via \(H(x_1,r_1;x_2,r_2)\)) is
  equivalent and is the bridge to cone geometry; for log-entropy,
  \(H=r_1+r_2-2\sqrt{r_1 r_2}\,e^{-c/2}\).
- **Hellinger–Kantorovich** \(\mathsf{HK}\) arises as Logarithmic Entropy-Transport with a
  truncated squared-distance cost, equivalently as Wasserstein distance of homogeneous
  lifts on the metric cone over \(X\).
- \((\mathcal{M}(X),\mathsf{HK})\) is a geodesic metric space metrizing weak convergence
  (Bounded Lipschitz / flat topology); it inherits completeness, separability, and length
  properties from \((X,d)\).
- Equivalent **dynamic** (Benamou–Brenier-type continuity equation with growth) and
  Hamilton–Jacobi dual characterizations; Alexandrov curvature lower bounds via
  superposition on the cone.
- Concurrent independent constructions of the same geometry appeared as WFR / unbalanced
  OT (Chizat–Peyré–Schmitzer–Vialard; Kondratyev–Monsaingeon–Vorotnikov).

## Methodology

- Convex analysis of integral entropy functionals (Csiszár divergences) on Radon measures
  in general topological spaces; primal ET, dual potentials, optimality conditions.
- Homogeneous marginal-perspective reformulation; cone lifting with 2-homogeneous
  marginals; rescaling/gluing for the triangle inequality.
- Dynamic characterization via continuity equation with reaction/growth term; duality with
  Hamilton–Jacobi subsolutions on the cone, reduced to \(X\).

## Related

- introduces [[entropy-transport]] — general ET class via entropy-penalized marginals + transport cost
- introduces [[wasserstein-fisher-rao-metric]] — Hellinger–Kantorovich as the logarithmic-ET / cone metric (WFR synonym)
- introduces [[balanced-vs-unbalanced-ot]] — entropy relaxation of hard marginals as the unbalanced mechanism
- extends [[monge-kantorovich-formulations]] — Kantorovich plans with soft entropy marginals instead of exact matching
- extends [[wasserstein-distance]] — HK interpolates Wasserstein transport with Hellinger mass change
- benchmarks [[2018-chizat-unbalanced-ot-formulations]] — concurrent WFR / unbalanced-OT theory; static ET side matches Liero's logarithmic case
- background-for [[2019-yang-scalable-unbalanced-ot-gans]] — Yang grounds its static unbalanced GAN formulation in this ET theory
- background-for [[2018-chizat-scaling-algorithms-unbalanced]] — algorithmic Sinkhorn-type solvers for the unbalanced / WFR problems this metric defines
- [[Sources MOC]]
- [[Optimal Transport MOC]]
