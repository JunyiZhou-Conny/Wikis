---
title: "Polar Factorization and Monotone Rearrangement of Vector-Valued Functions"
type: source
status: done
date: 2026-08-07
source_kind: paper
tier: A
venue: "Communications on Pure and Applied Mathematics"
year: 1991
authors: ["Brenier"]
approx_citations: 2200
doi: "10.1002/cpa.3160440402"
source_path: ""
tags:
  - source
  - domain/math
  - domain/literature
  - topic/optimal-transport
  - topic/wasserstein
  - method/brenier-map
---

# Polar Factorization and Monotone Rearrangement of Vector-Valued Functions

Brenier, *Comm. Pure Appl. Math.* 1991. The canonical **Brenier theorem / polar factorization**
paper: quadratic-cost optimal maps are gradients of convex potentials.

## Summary

Brenier proves that a nondegenerate vector-valued map \(u\) admits a unique **polar factorization**
\(u = \nabla\Psi\circ s\), where \(\Psi\) is convex and \(s\) is measure-preserving. Equivalently,
every (sufficiently regular) probability measure on \(\mathbb{R}^d\) has a unique rearrangement in
the class of gradients of convex functions. The proof routes through a **Monge–Kantorovich**
problem with quadratic cost, and recovers the classical polar factorization of matrices, Helmholtz
decomposition, and 1-D monotone rearrangements as special cases. This is the theory root for the
claim that the \(W_2\) Monge map is \(\nabla\Psi\) for a convex potential \(\Psi\).

## Key claims / results

- **Rearrangement (Thm 1.1 / 1.3):** for \(u\in L^p(X,\mu;\mathbb{R}^d)\) (or its law \(\alpha\)), there is a
  unique rearrangement \(u^\#=\nabla\Psi\) in the convex-gradient class
  \(K=\{\nabla\Psi:\Psi\text{ convex}\}\), continuous in \(u\).
- **Polar factorization (Thm 1.2):** if \(u\) is nondegenerate
  (\(\mu(u^{-1}(E))=0\) for Lebesgue-null \(E\)), then \(u=\nabla\Psi\circ s\) uniquely, with \(s\) the
  measure-preserving map maximizing \(\int u\cdot s\,d\mu\) (Hilbert projection onto measure-preserving
  maps when \(p=2\)).
- Convex conjugate \(\Psi^*\) satisfies a **Monge–Ampère** equation in a generalized sense;
  \(\nabla\Psi\) and \(\nabla\Psi^*\) are reciprocal a.e.
- Unifies matrix polar factorization \(A=RU\), Helmholtz \(z=\nabla p+w\), and 1-D nondecreasing
  rearrangements; Helmholtz is the linearization of polar factorization about the identity.
- Anticipates / subsumes Knott–Smith (optimal correspondence maximizing \(\mathbb{E}[X\cdot Y]\) is a
  convex subdifferential) as the rearrangement viewpoint.

## Methodology

- Recast the projection onto measure-preserving maps as a **quadratic Monge–Kantorovich** problem
  (cost \(\|x-y\|^2\)) with prescribed marginals; use Kantorovich duality and convex analysis to
  identify the optimal plan with a convex potential and a measure-preserving factor.
- Work in \(L^p\) over probability spaces isomorphic to \(([0,1],|\cdot|)\); target domain \(\Omega\)
  carries a density bounded away from zero on compacta so \(W^{1,p}\) embeds compactly into \(L^p\).

## Related

- introduces [[brenier-theorem]] — polar factorization / quadratic Monge maps as gradients of convex potentials
- applies [[monge-kantorovich-formulations]] — proves the factorization via a quadratic Monge–Kantorovich problem and its dual
- background-for [[wasserstein-distance]] — the \(W_2\) geometry whose optimal maps are \(\nabla\Psi\)
- background-for [[2023-bunne-cellot-neural-ot]] — CellOT recovers Brenier maps by learning ICNN dual potentials
- background-for [[2023-korotin-neural-optimal-transport]] — neural maximin solvers target the same Brenier / weak-OT map structure
- background-for [[2019-peyre-computational-optimal-transport]] — computational-OT monograph treats Brenier maps as a foundational fact
- background-for [[2020-makkuva-icnn-optimal-transport]] — ICNN maximin dual is the neural operationalization of Brenier maps (grey until Makkuva PR merges)
- [[Sources MOC]]
- [[Optimal Transport MOC]]
