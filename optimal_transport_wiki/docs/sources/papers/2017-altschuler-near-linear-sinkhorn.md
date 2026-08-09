---
title: "Near-linear time approximation algorithms for optimal transport via Sinkhorn iteration"
type: source
status: done
date: 2026-08-09
source_kind: paper
tier: A
venue: "NeurIPS 2017"
year: 2017
authors: ["Altschuler", "Weed", "Rigollet"]
approx_citations: 900
doi: "10.48550/arXiv.1705.09634"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/math
  - domain/literature
  - topic/wasserstein
  - topic/computational-ot
  - method/sinkhorn
  - method/entropic-ot
---

# Near-linear time approximation algorithms for optimal transport via Sinkhorn iteration

Altschuler, Weed & Rigollet, *NeurIPS 2017*. The first near-linear-time approximation
guarantee for discrete OT — via a new analysis of Cuturi's Sinkhorn iteration, plus the
greedy **Greenkhorn** variant.

## Summary

Exact discrete OT is a dense transportation LP; even specialized solvers were far from
near-linear in the \(n^2\) cost-matrix size. This paper shows that **entropic Sinkhorn
projection**, with carefully chosen temperature and a simple rounding step, yields an
\(\varepsilon\)-approximate feasible coupling in \(\tilde O(n^2/\varepsilon^3)\) time for
bounded nonnegative costs. The proof analyzes Sinkhorn in KL / Pinsker geometry (giving
dimension-free iteration counts in \(\ell_1\)), and the same potential immediately yields
**Greenkhorn**: a greedy single-row/column coordinate update with identical asymptotic
guarantees and better empirical wall-clock.

## Key claims / results

- With \(\eta = 4\log n/\varepsilon\) and an \(\ell_1\)-approximate Sinkhorn projection, Algorithm
  APPROXOT returns \(P̂ ∈ U(r,c)\) with \(\langle P̂, C\rangle ≤ \mathrm{OT}(r,c;C)+\varepsilon\).
- Classical Sinkhorn reaches \(\ell_1\) marginal error \(\varepsilon_0\) in
  \(O(\varepsilon_0^{-2}\log(s/\ell))\) iterations — **independent of \(n\)** beyond the log
  factor — improving prior \(\ell_2\)-based analyses that paid an extra \(n\) factor after
  norm conversion.
- **Greenkhorn** matches the near-linear runtime (\(O(n)\) work per iteration ×
  \(O(n/\varepsilon_0^2)\) iterations) and empirically outperforms full Sinkhorn updates.
- A cheap **rounding** procedure converts an approximate scaling \(XAY\) into a feasible
  coupling without spoiling the \(\varepsilon\) additive guarantee.
- Guarantees hold for general nonnegative bounded \(C\) (not only metric costs), hence for
  discrete Wasserstein-\(p\) distances.

## Methodology

- Entropic target \(P_\eta = \arg\min_{P∈U(r,c)}\langle P,C\rangle - \eta^{-1}H(P)\), equivalently
  the Sinkhorn projection \(\Pi_S(A,U(r,c))\) of \(A=\exp(-\eta C)\).
- PROJ via Sinkhorn–Knopp or Greenkhorn until
  \(\|r(B)-r\|_1+\|c(B)-c\|_1≤\varepsilon_0\); potential
  \(f(x,y)=\sum_{ij}A_{ij}e^{x_i+y_j}-\langle r,x\rangle-\langle c,y\rangle\) with KL progress
  and Pinsker.
- ROUND: diagonal residual correction then rank-one fill of leftover mass to land in
  \(U(r,c)\).

## Related

- extends [[2013-cuturi-sinkhorn-distances]] — first near-linear complexity + Greenkhorn for Cuturi's entropic Sinkhorn scheme
- introduces [[near-linear-sinkhorn]] — near-linear OT via Sinkhorn/Greenkhorn + rounding
- applies [[monge-kantorovich-formulations]] — approximates the discrete Kantorovich LP over \(U(r,c)\)
- background-for [[wasserstein-distance]] — near-linear additive approximation of discrete Wasserstein/\(p\)-costs
- background-for [[2019-peyre-computational-optimal-transport]] — complexity result systematized in the computational-OT monograph
- [[Sources MOC]]
- [[Optimal Transport MOC]]
