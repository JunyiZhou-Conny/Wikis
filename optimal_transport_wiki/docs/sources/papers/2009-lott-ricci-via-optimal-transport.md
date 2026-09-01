---
title: "Ricci curvature for metric-measure spaces via optimal transport"
type: source
status: done
date: 2026-09-01
source_kind: paper
tier: A
venue: "Annals of Mathematics"
year: 2009
authors: ["Lott", "Villani"]
approx_citations: 1300
doi: "10.4007/annals.2009.169.903"
source_path: ""
tags:
  - source
  - domain/math
  - domain/literature
  - topic/wasserstein
  - topic/optimal-transport
---

# Ricci curvature for metric-measure spaces via optimal transport

Lott & Villani, *Annals of Mathematics* 2009. The canonical **synthetic Ricci** paper: lower
Ricci bounds on a measured length space are defined as **weak displacement convexity** of
entropy-type functionals on the 2-Wasserstein space \(P_2(X)\). Concurrent with Sturm's
CD\((K,N)\) work; together they are the Lott–Sturm–Villani theory.

## Summary

Classical Ricci curvature is a tensor on a smooth Riemannian manifold. This paper gives a
**synthetic** replacement that makes sense on a compact measured length space \((X,d,\nu)\):
nonnegative \(N\)-Ricci curvature (and \(\infty\)-Ricci curvature bounded below by \(K\)) means
that a McCann-style family of internal-energy functionals \(U_\nu\) is convex along *some*
Wasserstein geodesic between any two measures supported in \(\operatorname{supp}(\nu)\)
("weak" displacement convexity). On a weighted Riemannian manifold the definition is equivalent
to a Bakry–Émery \(N\)-Ricci tensor bound. The condition is **stable under measured
Gromov–Hausdorff limits**, so GH-limits of manifolds with \(\operatorname{Ric}\ge K\) inherit the
bound, and it yields Bishop–Gromov volume comparison plus log-Sobolev, Talagrand, and Poincaré
inequalities on the nonsmooth space.

## Key claims / results

- **Definition (0.7).** Nonnegative \(N\)-Ricci (\(N\in[1,\infty)\)): for every \(\mu_0,\mu_1\)
  supported in \(\operatorname{supp}(\nu)\) there is a \(W_2\)-geodesic \(\{\mu_t\}\) along which
  every \(U\in\mathcal{DC}_N\) satisfies \(U_\nu(\mu_t)\le(1-t)U_\nu(\mu_0)+t U_\nu(\mu_1)\).
  \(\infty\)-Ricci \(\ge K\) is the same for \(U\in\mathcal{DC}_\infty\), with an extra
  \(-\frac12\lambda(U)\,t(1-t)W_2(\mu_0,\mu_1)^2\) remainder.
- **Equivalence on manifolds (Thm 0.12).** For \((M,g)\) with \(d\nu=e^{-\Psi}\mathrm{dvol}_M\),
  the synthetic bound holds iff \(\operatorname{Ric}_N\ge 0\) (resp. \(\operatorname{Ric}_\infty\ge Kg\)),
  recovering ordinary Ricci when \(\Psi\) is constant and \(N\ge n\).
- **Stability (Thm 0.13, the main theorem).** Both notions pass to measured Gromov–Hausdorff
  limits of compact measured length spaces.
- **Bishop–Gromov (Thm 5.31).** Nonnegative \(N\)-Ricci \(\Rightarrow\)
  \(\nu(B_{r_2}(x))\le(r_2/r_1)^N\nu(B_{r_1}(x))\) for \(x\in\operatorname{supp}(\nu)\).
- **Functional inequalities (Thm 0.16, Cor. 0.19, §6).** \(\infty\)-Ricci \(\ge K>0\) implies
  LSI\((K)\) \(\int f^2\log(f^2)\,d\nu\le\frac2K\int|\nabla f|^2\,d\nu\), the Talagrand bound
  \(W_2(\mu,\nu)\le\sqrt{2H_{\infty,\nu}(\mu)/K}\), and Poincaré \(\int h^2\le K^{-1}\int|\nabla h|^2\).
  Also a weak Bonnet–Myers diameter bound when combined with nonnegative \(N\)-Ricci.
- **Appendix A.** If \(M\) has nonnegative sectional curvature then \(P_2(M)\) has nonnegative
  Alexandrov curvature; tangent cones at absolutely continuous measures make Otto's formal
  Riemannian metric on \(P_2(M)\) rigorous.
- Scope: body of the paper assumes compact \(X\); Appendix E extends to complete pointed locally
  compact measured length spaces. Finite-\(N\) bounds with \(K\neq 0\) are not defined here
  (Sturm's concurrent CD\((K,N)\) papers treat that). Displacement convexity is required only
  along *some* geodesic, not all.

## Methodology

- \(P_2(X)=(P(X),W_2)\) with quadratic ground cost \(d^2\); if \(X\) is a length space so is
  \(P_2(X)\), and its geodesics are displacement interpolations of optimal couplings
  (Kantorovich plans).
- Functionals \(U_\nu(\mu)=\int U(\rho)\,d\nu+U'(\infty)\,\mu_s(X)\) from the Lebesgue
  decomposition \(\mu=\rho\nu+\mu_s\), for convex \(U\) in the displacement-convexity classes
  \(\mathcal{DC}_N\) (\(\psi(\lambda)=\lambda^N U(\lambda^{-N})\) convex) and \(\mathcal{DC}_\infty\).
  Model examples: \(U_N(r)=Nr(1-r^{-1/N})\) and \(U_\infty(r)=r\log r\).
- Stability uses lower semicontinuity of \(U_\nu\) in both arguments and approximation of
  measures by continuous densities (Appendices B–C). Manifold equivalence is a Hessian
  computation for \(U_\nu\) on \(P_2(M)\) plus the identification \(\operatorname{Ric}_N\).

## Related

- applies [[wasserstein-distance]] — Ricci bounds are convexity statements for entropy-type
  functionals on the metric space \((P_2(X),W_2)\)
- applies [[monge-kantorovich-formulations]] — Wasserstein geodesics are displacement
  interpolations of optimal Kantorovich couplings
- background-for [[2019-peyre-computational-optimal-transport]] — geometric \((P_2,W_2)\) picture
  that the computational monograph later takes as given
- background-for [[2013-cuturi-sinkhorn-distances]] — same \(W_2\) geometry, later computed by
  Sinkhorn; here the geodesic convexity of entropy on \(P_2\) is the object of study
- [[displacement-convexity]] — McCann's convexity-along-\(W_2\)-geodesics is the definitional
  engine (grey: note not yet on this branch)
- [[Sources MOC]]
- [[Optimal Transport MOC]]
