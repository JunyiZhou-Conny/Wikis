---
title: "Barycenters in the Wasserstein Space"
type: source
status: done
date: 2026-08-24
source_kind: paper
tier: A
venue: "SIAM Journal on Mathematical Analysis"
year: 2011
authors: ["Agueh", "Carlier"]
approx_citations: 1045
doi: "10.1137/100805741"
source_path: ""
tags:
  - source
  - domain/math
  - domain/literature
  - topic/wasserstein
  - topic/optimal-transport
---

# Barycenters in the Wasserstein Space

Agueh & Carlier, *SIAM J. Math. Anal.* 2011. The canonical existence / uniqueness /
multi-marginal theory of **Wasserstein barycenters** — Fréchet means in $(P_2(\mathbb{R}^d), W_2)$.

## Summary

The paper defines the barycenter of probabilities $\nu_1,\ldots,\nu_p\in P_2(\mathbb{R}^d)$ with
weights $\lambda_i>0$, $\sum_i\lambda_i=1$, as a minimizer of
$\nu\mapsto\sum_i\lambda_i W_2^2(\nu_i,\nu)$. For two measures this recovers McCann's
displacement interpolant; for $p>2$ it is a genuine multi-measure average in Wasserstein space.
They prove existence for any such tuple, uniqueness when at least one $\nu_i$ vanishes on small
sets (Hausdorff dimension $<d-1$), a dual characterization via Brenier potentials, equivalence
with Gangbo–Święch quadratic multi-marginal OT, $L^\infty$ regularity, an explicit Gaussian
fixed-point formula, and an extension of displacement convexity to convexity along barycenters.

## Key claims / results

- **Existence.** The primal $(P)$ and a relaxed dual $(P^*)$ both attain; $\inf(P)=\sup(P^*)$.
  Minimizing sequences are tight (bounded second moments) and Prokhorov-narrow limits are
  barycenters.
- **Uniqueness / Brenier characterization.** If some $\nu_i$ vanishes on small sets, the
  barycenter $\nu$ is unique and equals $\nabla\phi_i\#\nu_i$ for a convex potential $\phi_i$
  read off the dual. Equivalently: Brenier maps $\nabla\psi_i$ from each $\nu_i$ to $\nu$ satisfy
  $\sum_i\lambda_i\psi_i^*\le C+|\cdot|^2/2$ with equality $\nu$-a.e., which on $\mathrm{supp}(\nu)$
  becomes $\sum_i\lambda_i\nabla\psi_i^*=\mathrm{id}$.
- **Multi-marginal equivalence.** $\nu=T_\#\gamma$ where $T(x_1,\ldots,x_p)=\sum_i\lambda_i x_i$
  and $\gamma$ is the unique Gangbo–Święch coupling for the quadratic multi-marginal problem.
  Consequently $\mathrm{supp}(\nu)\subset\sum_i\lambda_i\mathrm{supp}(\nu_i)$ and the barycenter's
  mean is the weighted mean of the $\nu_i$.
- **Regularity.** If $\nu_1\in L^\infty$, then $\nu\in L^\infty$ with
  $\|\nu\|_{L^\infty}\le\lambda_1^{-d}\|\nu_1\|_{L^\infty}$.
- **Two-measure case.** The set of $W_2$ barycenters of $(\nu_0,\nu_1)$ is exactly McCann's
  geodesic $t\mapsto\nu_t$.
- **Gaussians.** For $\nu_i=\mathcal{N}(0,S_i)$ with $S_i\succ 0$, the unique barycenter is
  $\mathcal{N}(0,S)$ where $S\succ 0$ is the unique solution of
  $\sum_i\lambda_i(S^{1/2}S_i S^{1/2})^{1/2}=S$ (existence via Brouwer; uniqueness from uniqueness
  of $(P)$). Knott–Smith had the matrix equation but not existence/uniqueness of the barycenter.
- **Convexity along barycenters.** $F(\mathrm{bar}(\nu_i,\lambda_i))\le\sum_i\lambda_i F(\nu_i)$
  sits strictly between McCann displacement convexity (weaker) and Ambrosio–Gigli–Savaré
  convexity along generalized geodesics (stronger); all three coincide in $d=1$. Internal,
  potential, and interaction energies that are convex along generalized geodesics are therefore
  convex along barycenters.

## Methodology

- Primal: minimize $J(\nu)=\sum_i(\lambda_i/2)\,W_2^2(\nu_i,\nu)$ over $P_2(\mathbb{R}^d)$.
- Dual: maximize $\sum_i\int S_{\lambda_i}f_i\,d\nu_i$ subject to $\sum_i f_i=0$, with
  $S_\lambda f(x)=\inf_y\tfrac{\lambda}{2}|x-y|^2-f(y)$. Duality via inf-convolution / Fenchel
  and Kantorovich duality for each pair $(\nu_i,\nu)$.
- Multi-marginal reduction to Gangbo–Święch; Gaussian case via a compact convex matrix
  fixed-point and the linear OT maps between centered Gaussians.

## Related

- introduces [[wasserstein-barycenters]] — Fréchet means of $W_2$; the theory root that later computational notes cite (concept file lives on the Cuturi–Doucet barycenter PR)
- extends [[wasserstein-distance]] — the barycenter is the $W_2$ Fréchet mean of several measures
- applies [[monge-kantorovich-formulations]] — dual / Brenier characterization plus a quadratic multi-marginal Kantorovich problem
- background-for [[2019-peyre-computational-optimal-transport]] — theory the monograph surveys as a computational-OT primitive
- background-for [[2014-cuturi-wasserstein-barycenters]] — existence/uniqueness that the later entropic barycenter algorithms compute
- [[Sources MOC]]
- [[Optimal Transport MOC]]
