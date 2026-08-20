---
title: "The geometry of optimal transportation"
type: source
status: done
date: 2026-08-20
source_kind: paper
tier: A
venue: "Acta Mathematica"
year: 1996
authors: ["Gangbo", "McCann"]
approx_citations: 1100
doi: "10.1007/BF02392620"
source_path: ""
tags:
  - source
  - domain/math
  - domain/literature
  - topic/optimal-transport
  - topic/wasserstein
---

# The geometry of optimal transportation

Gangbo & McCann, *Acta Mathematica* 1996 (vol. 177:113–161). Canonical existence and
uniqueness theory for **Monge maps** beyond Brenier's quadratic cost: strictly convex
\(c(x,y)=h(x-y)\), and costs that are strictly concave in Euclidean distance. Tier A as
the method-canonical general-cost map paper (top math venue; ~1100 Google Scholar cites —
other indexes around 800–900 undercount the Acta record).

## Summary

Monge's problem — find a measure-preserving map \(s\) of least cost pushing \(\mu\) onto
\(\nu\) — is nonlinear and may fail to have a solution; Kantorovich's coupling relaxation
always attains its infimum but need not be induced by a map. This paper solves both
problems for two economically natural cost classes. For strictly convex \(h\) (superlinear,
with a mild curvature-at-infinity condition), if \(\mu\) is absolutely continuous then the
Kantorovich minimizer is unique and of the form \(\gamma=(\mathrm{id}\times s)_{\#}\mu\),
with
\[
s(x)=x-(\nabla h)^{-1}(\nabla\psi(x))
\]
for a **\(c\)-concave** potential \(\psi\). For costs \(c(x,y)=\ell(|x-y|)\) with \(\ell\geq 0\)
strictly concave, shared mass stays put and the residual coupling between \([\mu-\nu]_+\) and
\([\nu-\mu]_+\) is likewise induced by a unique map of that form, provided the leftover
source measure is not too densely mixed with the target. The arguments are geometric
(\(c\)-cyclical monotonicity, \(c\)-superdifferentials) and imply Kantorovich duality rather
than assuming it.

## Key claims / results

- **Strictly convex costs (Thm. 1.2):** under (H1–H3) and \(\mu\ll\mathcal{L}^d\), there is a
  \(c\)-concave \(\psi\) such that \(s=\mathrm{id}-(\nabla h)^{-1}\circ\nabla\psi\) is the
  unique (\(\mu\)-a.e.) optimal Monge map; \(\gamma=(\mathrm{id}\times s)_{\#}\mu\) is the
  unique finite-cost Kantorovich plan. If \(\mu\) only vanishes on rectifiable
  \((d-1)\)-sets, the same holds once \(h\in C^{1,1}_{\mathrm{loc}}\).
- **Quadratic special case:** \(h(x)=|x|^2/2\) has \(\nabla h=\mathrm{id}\), so
  \(s(x)=x-\nabla\psi(x)\) and \(c\)-concavity of \(\psi\) is equivalent to ordinary convexity
  of \(|x|^2/2-\psi(x)\) — recovering Brenier / Knott–Smith.
- **Concave-in-distance costs (Thm. 1.4):** \(c\) is a metric, so common mass \(\mu\wedge\nu\)
  stays on the diagonal; the off-diagonal plan is \((\mathrm{id}\times s)_{\#}\mu_o\) for a
  unique map induced by a \(c\)-transform of a function on \(\mathrm{spt}\,\nu_o\), provided
  \(\mu_o\) vanishes on \(\mathrm{spt}\,\nu_o\) and on \((d-1)\)-rectifiable sets.
- **Geometry of concave costs:** concavity favors one long trip plus one short trip over two
  average-length trips, so optimal maps can send mass in opposite directions and need not be
  smooth; a slightly stronger condition than raw \(c\)-concavity is needed because of the
  singularity at \(x=y\).
- **PDE reading:** absolutely continuous \(\mu,\nu\) yield a measure-theoretic Monge–Ampère
  equation for \(\psi\); the map is locally orientation-preserving for convex costs and
  orientation-reversing for concave-in-distance costs.
- **Constructive special cases:** translated dilates (\(s(x)=\lambda x-z\)), spherical
  inversion and hyperplane reflection (concave costs), and finite-support targets
  (\(\psi(x)=\inf_j c(x,y_j)+\lambda_j\)).

## Methodology

- Start from \(c\)-cyclical monotonicity of \(\mathrm{spt}\,\gamma\) (Smith–Knott /
  Rüschendorf): any two support points satisfy the two-point swap inequality; on the line,
  strict convexity forces monotone support and hence a nondecreasing map.
- Lift that 1-D picture with \(c\)-concave potentials (infima of translates of \(h\)) and
  \(c\)-superdifferentials; \(\nabla h\) inverted via the Legendre transform \(h^*\) when \(h\)
  is not \(C^1\).
- Existence of some Kantorovich minimizer is the standard tightness argument; uniqueness and
  the Monge representation are proved geometrically and do not need a finite cost or a dual
  maximizer (duality is recovered afterwards).
- For metric costs, subtract the Jordan common mass, restrict \(\gamma\) to the off-diagonal,
  and characterize the residual map as a \(c\)-transform supported on \(\mathrm{spt}\,\nu_o\).

## Related

- introduces [[c-concave-potentials]] — \(c\)-concave \(\psi\) as the geometric certificate of the optimal map
- applies [[monge-kantorovich-formulations]] — when the Kantorovich plan is induced by a unique Monge map
- background-for [[wasserstein-distance]] — the maps that attain \(W_p\) for strictly convex \(|x-y|^p\) (\(p>1\))
- background-for [[neural-optimal-transport]] — the map/potential geometry that ICNN and maximin solvers parameterize
- background-for [[2019-peyre-computational-optimal-transport]] — the general-cost Brenier–Gangbo–McCann picture that monograph surveys
- background-for [[2023-bunne-cellot-neural-ot]] — CellOT's \(T=\nabla g\) is the quadratic special case of \(s=\mathrm{id}-(\nabla h)^{-1}\circ\nabla\psi\)
- background-for [[2023-korotin-neural-optimal-transport]] — strong-cost deterministic maps sit inside this existence theory; weak/stochastic plans go beyond it
- extends [[2013-cuturi-sinkhorn-distances]] — geometric Monge theory for the unregularized problem whose entropic Kantorovich relaxation Sinkhorn computes
- [[Sources MOC]]
- [[Optimal Transport MOC]]
