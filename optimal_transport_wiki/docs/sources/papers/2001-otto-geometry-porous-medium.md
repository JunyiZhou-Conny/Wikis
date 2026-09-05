---
title: "The Geometry of Dissipative Evolution Equations: the Porous Medium Equation"
type: source
status: done
date: 2026-09-05
source_kind: paper
tier: A
venue: "Communications in Partial Differential Equations"
year: 2001
authors: ["Otto"]
approx_citations: 1821
doi: "10.1081/PDE-100002243"
source_path: ""
tags:
  - source
  - domain/math
  - domain/literature
  - topic/wasserstein
  - topic/optimal-transport
---

# The Geometry of Dissipative Evolution Equations: the Porous Medium Equation

Otto, *Comm. PDE* 2001. The canonical paper for **Otto calculus**: it equips the space of
mass-preserving densities with a Riemannian structure whose induced distance is \(W_2\), and
shows the porous medium equation is the gradient flow of the physical free energy in that metric.

## Summary

The porous medium equation \(\partial_t\varrho=\Delta(\varrho^m)\) is a mass-preserving diffusion
on densities. A traditional reading treats it as an \(H^{-1}\) gradient flow of \(\int\varrho^m\);
Otto replaces that Euclidean structure by a **density-dependent metric tensor**
\(g_\varrho(s_1,s_2)=\int\varrho\,\nabla p_1\cdot\nabla p_2\), where \(-\operatorname{div}(\varrho\nabla p)=s\).
The resulting infinite-dimensional Riemannian manifold \((M,g)\) has geodesics and induced
distance equal to the quadratic Wasserstein (Monge–Kantorovich) problem. In this geometry the
PME is the gradient flow of the thermodynamic free energy
\(E(\varrho)=\int e(\varrho)\) with \(e(z)=z^m/(m-1)\) (\(m\neq 1\)) or \(z\ln z\) (\(m=1\)). Formal
Riemannian calculus then yields quantitative exponential convergence of a rescaled solution to
the Barenblatt profile, later made rigorous for weak solutions.

## Key claims / results

- **Physical naturalness.** Darcy's law plus a thermodynamic pressure \(p=e'(\varrho)\) recover
  the PME if and only if \(E\) is the free energy above. The metric \(g_\varrho(s,s)\) is the
  minimal frictional dissipation of kinetic energy needed to produce the density increment \(s\).
  Energetics (\(E\)) and kinetics (\(g\)) separate.
- **Identification with \(W_2\).** Pushing the structure forward from a flat space of maps
  (Lagrangian coordinates / isometric Riemannian submersion) shows that geodesics are
  displacement interpolations and that the induced distance is
  \(d(\varrho_0,\varrho_1)^2=\inf\int|\mathrm{id}-\Phi|^2\,\varrho_0\), i.e. the quadratic
  Wasserstein metric (relaxed to Kantorovich plans).
- **Asymptotics via Riemannian calculus.** After the Barenblatt rescaling, the profile evolves as
  the gradient flow of \(F=E+M\) (\(M=\) second moment). \(F\) is uniformly strictly convex
  (\(\operatorname{Hess} E\geq 0\) when \(m\geq 1-1/N\), \(\operatorname{Hess} M=\mathrm{id}\)), so
  \(F-F_\infty\), \(|\operatorname{grad} F|\), and \(d(\cdot,\varrho_\infty)\) all decay as
  \(e^{-\tau}\) in rescaled time (polynomial in original time). For \(m=1\) this recovers Fisher
  information / entropy decay.
- **Sectional curvature.** The formal sectional curvature of \((M,g)\) is nonnegative and
  vanishes iff the Hessians of the two potentials commute; the geometry is "orthogonal" to
  Arnold's volume-preserving diffeomorphism group (positive vs mostly negative curvature).
- **Minimizing-movement scheme.** The implicit Euler step
  \(\varrho_k\in\operatorname{argmin}\bigl(\tfrac12 h^{-1}d(\varrho,\varrho_{k-1})^2+E(\varrho)\bigr)\)
  is the natural time discretization, connecting the PDE to \(W_2\) without using the formal
  tangent structure (convergence of the scheme cited from Otto's earlier work).
- **Rigorous theorem.** For weak PME solutions with finite mass and second moment
  (\(1-1/N\le m\le 1+2/N\)), the three exponential inequalities hold in the distributional sense
  with \(d\) the Wasserstein distance.

## Methodology

- Equip \(M=\{\varrho\ge 0:\int\varrho=1\}\) with the Otto metric via the continuity equation
  \(s=-\operatorname{div}(\varrho\nabla p)\); recover PME as \(\partial_t\varrho=-\operatorname{grad}_g E\).
- Realize \((M,g)\) as the image of a flat \(L^2(\varrho_0)\) space of maps under the
  push-forward submersion; compute geodesics, Hessians, and curvature by pulling back.
- Mimic the formal calculus first in a smooth setting, then pass to weak solutions by
  approximation. Relax the Monge formulation of \(d\) to Kantorovich plans and invoke Brenier's
  characterization that the optimal plan is the graph of \(\nabla\psi\).

## Related

- introduces [[wasserstein-distance]] — identifies the Otto Riemannian distance with quadratic \(W_2\)
- applies [[monge-kantorovich-formulations]] — geodesics are Monge maps; \(d\) is the Kantorovich problem with cost \(|y-y'|^2\)
- background-for [[wasserstein-fisher-rao-metric]] — WFR is the unbalanced (mass-changing) counterpart of this mass-preserving \(W_2\) geometry
- background-for [[2019-peyre-computational-optimal-transport]] — the monograph's dynamic / Wasserstein-geometry chapters rest on this calculus
- background-for [[2018-chizat-unbalanced-ot-formulations]] — unbalanced dynamic formulations extend the Otto/Benamou–Brenier picture off the probability simplex
- [[Sources MOC]]
- [[Optimal Transport MOC]]
