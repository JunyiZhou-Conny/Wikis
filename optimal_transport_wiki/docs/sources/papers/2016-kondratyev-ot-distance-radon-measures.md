---
title: "A new optimal transport distance on the space of finite Radon measures"
type: source
status: done
date: 2026-09-03
source_kind: paper
tier: A
venue: "Advances in Differential Equations"
year: 2016
authors: ["Kondratyev", "Monsaingeon", "Vorotnikov"]
approx_citations: 200
doi: "10.57262/ade/1476369298"
source_path: ""
tags:
  - source
  - domain/math
  - domain/literature
  - topic/unbalanced-ot
  - topic/wasserstein
  - method/unbalanced-ot
---

# A new optimal transport distance on the space of finite Radon measures

Kondratyev, Monsaingeon & Vorotnikov, *Advances in Differential Equations* 2016. One of the
three independent constructions of the **Wasserstein–Fisher–Rao / Hellinger–Kantorovich**
metric — OT between nonnegative finite Radon measures of *unequal* mass.

## Summary

Classical Wasserstein distances live on probability measures of equal mass and need moment
control (tightness). This paper defines a new distance \(d\) on all of \(\mathcal{M}^+(\mathbb{R}^d)\)
via a **modified Benamou–Brenier** formula: minimize the action
\(\int_0^1\int(|\nabla u_t|^2+|u_t|^2)\,d\rho_t\,dt\) over curves solving the
**non-conservative** continuity equation \(\partial_t\rho+\operatorname{div}(\rho\nabla u)=\rho u\).
The reaction term \(\rho u\) creates and destroys mass; the potential \(u\) is interpreted as
population **fitness** (growth rate and advection). The resulting \((\mathcal{M}^+,d)\) is a
complete geodesic space that metrizes narrow convergence, carries a formal Otto Riemannian
structure, and makes the MacCall–Cosner fitness-driven dispersal model a gradient flow with
an exponential rate to the ideal-free distribution. A note added in proof records the
simultaneous independent constructions by Chizat–Peyré–Schmitzer–Vialard and Liero–Mielke–Savaré
of the same distance.

## Key claims / results

- \(d\) is a genuine metric on \(\mathcal{M}^+(\mathbb{R}^d)\); the infimum in the dynamic
  formula is attained, so \((\mathcal{M}^+,d)\) is a **geodesic space** (Theorems 1, 6).
- \(d\) is topologically equivalent to the bounded-Lipschitz metric, **metrizes narrow
  convergence**, and is complete; \(d_{BL}(\rho_0,\rho_1)\le 6\sqrt{m_0+m_1}\,d(\rho_0,\rho_1)\)
  (Theorem 3). Sequential lower semicontinuity holds in the weak-\(*\) topology (Theorem 5).
  Compactly supported measures are dense (Theorem 2).
- Pure mass change is cheaper than transport when sending \(\rho_0\) to \(0\): the geodesic is
  \(\rho_t=(1-t)^2\rho_0\) with \(\nabla u_t\equiv 0\), and \(d(\rho_0,0)=2\sqrt{m_0}\)
  (Proposition 2.6). Proportional measures satisfy \(d(\rho_0,\rho_1)=2|\sqrt{m_0}-\sqrt{m_1}|\);
  the metric is homogeneous of degree \(1/2\) under mass scaling (Proposition 2.8).
- Lipschitz curves are characterized by potentials \(\mathfrak{u}\in L^2(0,1;H^1(d\rho_t))\)
  solving the non-conservative continuity equation (Theorem 4). The formal tangent space is
  \(T_\rho\mathcal{M}^+=\{\partial_t\rho=-\operatorname{div}(\rho\nabla u)+\rho u:u\in H^1(d\rho)\}\).
- On a bounded domain, the fitness-driven model
  \(\partial_t\rho=\operatorname{div}(\rho\nabla(\rho-m))+\rho(m-\rho)\) is the gradient flow of
  \(\mathcal{E}(\rho)=\frac12\|\rho-m\|_{L^2}^2\). For \(m>0\) and \(\rho_0\not\equiv 0\),
  \(\|\rho(t)-m\|_{L^2}\le e^{-\gamma t}\|\rho_0-m\|_{L^2}\) (Theorem 7) — a rate that Cosner–Winkler
  (2014) did not obtain.

## Methodology

- Dynamic (Benamou–Brenier-type) construction only: no static Kantorovich coupling in this paper.
  Admissible paths are narrowly continuous curves with potentials in the measure-Sobolev space
  \(H^1(d\rho)\) (completion of \(C_b^1\) under \(\|u\|_{H^1(d\rho)}^2=\int(|\nabla u|^2+|u|^2)\,d\rho\)).
- Metric axioms via time-rescaling, connecting through \(0\), and energy estimates; Hopf–Rinow /
  Arzelà–Ascoli plus weak-\(*\) compactness for geodesics.
- Formal first- and second-order Otto calculus; “trajectory geodesics” and Hamilton–Jacobi
  equations for the Hessian. Gradient-flow application via an entropy–entropy-production
  (generalized Beckner) inequality rather than \(\lambda\)-convexity of \(\mathcal{E}\).

## Related

- introduces [[wasserstein-fisher-rao-metric]] — the dynamic WFR / Hellinger–Kantorovich metric, constructed here independently of Chizat and Liero
- applies [[balanced-vs-unbalanced-ot]] — unequal-mass OT via a reaction term in the continuity equation rather than soft Kantorovich marginals
- extends [[wasserstein-distance]] — replaces conservative \(W_2\) dynamics with a reaction–advection action that stays finite for unequal mass and needs no moments
- background-for [[2018-chizat-unbalanced-ot-formulations]] — Chizat later records this construction as one of the concurrent WFR introductions and adds the equivalent static Kantorovich formulation
- background-for [[2018-chizat-scaling-algorithms-unbalanced]] — the metric those scaling algorithms compute in the WFR case
- [[Sources MOC]]
- [[Optimal Transport MOC]]
