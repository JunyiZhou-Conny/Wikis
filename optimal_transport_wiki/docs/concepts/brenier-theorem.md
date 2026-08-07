---
title: Brenier theorem / polar factorization
type: concept
status: done
date: 2026-08-07
tags:
  - concept
  - domain/math
  - topic/optimal-transport
  - topic/wasserstein
  - method/brenier-map
distilled_from:
  - "[[1991-brenier-polar-factorization]]"
  - "[[2023-bunne-cellot-neural-ot]]"
  - "[[2023-korotin-neural-optimal-transport]]"
  - "[[2019-peyre-computational-optimal-transport]]"
---

# Brenier theorem / polar factorization

For quadratic cost, the optimal Monge map (when it exists) is the **gradient of a convex
potential** \(\nabla\Psi\). Equivalently, a nondegenerate vector field factors uniquely as
\(\nabla\Psi\circ s\) with \(s\) measure-preserving — Brenier's **polar factorization**.

## Why it matters / where it shows up

This is why modern neural OT parameterizes **convex** dual potentials (ICNNs) and recovers the
transport map as a gradient: convexity is not an implementation trick, it is the structure of
\(W_2\)-optimal maps. It also links OT to the Monge–Ampère equation and to classical
factorizations (matrices, Helmholtz, 1-D rearrangements).

## Details

- **Statement (Brenier 1991):** nondegenerate \(u\) admits unique \(u=\nabla\Psi\circ s\) with
  \(\Psi\) convex and \(s\) measure-preserving; the rearrangement \(u^\#=\nabla\Psi\) is unique in
  the convex-gradient class ([[1991-brenier-polar-factorization]]).
- **OT reading:** for absolutely continuous source measures, the \(W_2\) Monge map pushing \(\mu\)
  onto \(\nu\) is \(\nabla\Psi\) for some convex \(\Psi\) (Knott–Smith / Brenier).
- **Neural OT:** CellOT and related ICNN solvers learn the dual potentials and set
  \(T=\nabla g\) ([[2023-bunne-cellot-neural-ot]]); Korotin's NOT recovers deterministic Brenier
  maps as the strong-cost / \(\gamma\to 0\) case of its stochastic maximin solver
  ([[2023-korotin-neural-optimal-transport]]).
- Surveyed as a foundational fact in computational OT ([[2019-peyre-computational-optimal-transport]]).

## Related

- introduces [[1991-brenier-polar-factorization]] — original polar-factorization / rearrangement theorems
- applies [[2023-bunne-cellot-neural-ot]] — ICNN dual → Brenier map for single-cell perturbation
- applies [[2023-korotin-neural-optimal-transport]] — neural maximin maps specialize to Brenier maps for strong quadratic cost
- background-for [[2019-peyre-computational-optimal-transport]] — monograph treatment of Brenier maps and quadratic OT
- extends [[monge-kantorovich-formulations]] — identifies the quadratic Monge solution inside the Kantorovich dual
- background-for [[wasserstein-distance]] — \(W_2\) optimal maps inherit convex-gradient structure
- background-for [[neural-optimal-transport]] — convexity constraints in neural solvers encode Brenier's theorem
- background-for [[2020-makkuva-icnn-optimal-transport]] — ICNN maximin dual is the standard neural Brenier-map solver (grey until that PR merges)
