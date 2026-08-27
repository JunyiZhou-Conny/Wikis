---
title: "Hierarchical Refinement: Optimal Transport to Infinity and Beyond"
type: source
status: done
date: 2026-08-27
source_kind: paper
tier: A
venue: "ICML 2025"
year: 2025
authors: ["Halmos", "Gold", "Liu", "Raphael"]
approx_citations: 10
doi: "10.48550/arXiv.2503.03025"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/wasserstein
  - method/low-rank-ot
---

# Hierarchical Refinement: Optimal Transport to Infinity and Beyond

Halmos, Gold, Liu & Raphael, *ICML 2025* (oral). A log-linear / linear-space solver that
turns **low-rank OT** into a **bijective Monge map** on million-point datasets — the
scalability counterpart to Sinkhorn's quadratic coupling.

## Summary

Sinkhorn made discrete OT practical, but the coupling matrix is still \(O(n^2)\) in space, so
full-rank alignments stall around \(10^4\) points. Low-rank OT (Scetbon et al.) drops to
\(O(nr)\) space, at the cost of never returning a one-to-one map. When \(\mu,\nu\) are uniform
on equally sized point sets the Kantorovich problem is an assignment problem and a Monge map
exists. This paper proves that optimal rank-\(r\) factors **co-cluster each point with its
Monge image**, then uses that invariant recursively: Hierarchical Refinement (HiRef) builds a
multiscale partition on the fly by solving a sequence of low-rank subproblems, and at the
finest scale outputs a bijection. With a rank-2 schedule the runtime is \(O(n\log n)\) and
space is \(\Theta(n)\). Empirically HiRef matches Sinkhorn primal cost where both run, and
continues to \(>10^6\) points (ImageNet embeddings, MOSTA embryos) where Sinkhorn cannot
materialize the plan.

## Key claims / results

- **Proposition 3.1.** For uniform equal-sized sets of size \(2^k\), optimal factors
  \((\mathbf{Q}^\star,\mathbf{R}^\star)\) of the rank-2 problem with *uniform* inner marginal
  \(\mathbf{g}=\mathbf{1}/r\) satisfy \(\mathsf{q}^\star(\mathbf{x})=\mathsf{r}^\star(T^\star(\mathbf{x}))\)
  — a cyclical-monotonicity argument. Dummy points at infinite distance handle general \(n\).
- **Proposition 3.2.** If the black-box low-rank solver is exact, HiRef's finest coupling is
  supported on the graph of the Monge map.
- **Proposition 3.4.** Each refinement step weakly *decreases* the implicit block-coupling
  cost; the drop is at most \(\lVert\nabla c\rVert_\infty\) times the mean co-cluster diameter
  (strictly convex Lipschitz costs).
- Complexity: \(\Theta(n)\) space; \(O(n\log n)\) time when the cost admits a low-rank
  factorization (exact for squared Euclidean via a \((d+2)\)-factor; metric costs via Indyk et
  al. 2019). A DP rank-annealing schedule minimizes \(\sum_t\rho_t\) under a max-rank memory cap.
- Synthetic (Checkerboard, MAF moons/rings, half-moon/S-curve, \(n=1024\)): HiRef slightly
  lowest primal cost on 4/6 \(W_1/W_2\) evaluations; coupling has exactly \(n\) nonzeros vs
  \(\sim 3\times 10^5\)–\(7\times 10^5\) for Sinkhorn/ProgOT. Scales to \(2^{20}\) pairs;
  Sinkhorn/ProgOT stop at \(16{,}384\).
- MOSTA spatial transcriptomics (E12.5–E16.5, up to \(n\approx 1.2\times 10^5\), Euclidean in
  60-d PCA): HiRef has the lowest Kantorovich cost at every late stage (e.g. E15–16.5: 12.79 vs
  minibatch-1024 12.91 and FRLC 14.00); Sinkhorn/ProgOT OOM past E10.5.
- MERFISH slice alignment (\(\sim 84\)k spots, spatial cost only): transferred Slc17a7 cosine
  \(0.81\) vs FRLC \(0.24\), LOT \(0.34\), MOP \(0.52\); HiRef best on all five genes and lowest
  transport cost.
- ImageNet ResNet-50 embeddings (\(n=1.281\times 10^6\), \(d=2048\)): HiRef cost \(18.97\) vs
  minibatch-1024 \(19.58\) and FRLC (\(r=40\)) \(24.12\).
- Limitations: equal cardinalities; large constant from the inner low-rank solver (FRLC with
  \(\tau_{\mathrm{in}}\to\infty\)); practical LROT is nonconvex so the exactness guarantee is
  conditional.

## Methodology

- Discrete uniform \(\mu,\nu\) on \(|\mathsf{X}|=|\mathsf{Y}|=n\); cost \(c\); Kantorovich
  coupling \(\mathbf{P}\in\Pi_{\mathbf{a},\mathbf{b}}\).
- Low-rank factorization \(\mathbf{P}=\mathbf{Q}\,\mathrm{diag}(1/\mathbf{g})\,\mathbf{R}^\top\)
  (Scetbon–Cuturi–Peyré) with \(\mathbf{g}\) *fixed uniform*, so \(\mathbf{Q},\mathbf{R}\) are
  hard partitions at optimality for \(r=2\).
- Algorithm: start from the trivial co-cluster \((\mathsf{X},\mathsf{Y})\); at scale \(t\) run
  LROT of rank \(r_{t+1}\) inside each co-cluster; assign points by row-argmax of \(\mathbf{Q}\)
  / \(\mathbf{R}\); recurse until blocks have size \(r_{\mathrm{base}}\) (usually 1).
- Practical LROT: FRLC (Halmos et al., NeurIPS 2024), diagonalized to \((\mathbf{Q},\mathbf{R},\mathbf{g})\).
- Partitions are built from the data (no ambient mesh / GMRA), unlike Mérigot 2011 and
  Gerber–Maggioni 2017.

## Related

- introduces [[low-rank-ot]] — uses Scetbon-style rank-\(r\) couplings as a *subroutine*, then
  refines them to a full-rank Monge bijection
- applies [[monge-kantorovich-formulations]] — assignment-problem case where Monge and
  Kantorovich coincide; output is supported on the Monge graph
- contrasts [[entropic-regularization-sinkhorn]] — keeps a sparse full-rank plan without
  paying Sinkhorn's \(O(n^2)\) coupling storage
- background-for [[wasserstein-distance]] — reports unregularized primal \(\langle\mathbf{C},\mathbf{P}\rangle_F\)
  (\(W_c\)) rather than an entropic surrogate
- contrasts [[neural-optimal-transport]] — discrete, globally aligned pairs vs a learned
  continuous map; the discussion proposes regressing a neural \(T_\theta\) on HiRef pairs
- benchmarks [[2013-cuturi-sinkhorn-distances]] — same primal cost where Sinkhorn fits in
  memory; continues two orders of magnitude past Sinkhorn's \(n\)
- contrasts [[2023-korotin-neural-optimal-transport]] — million-point discrete bijections
  instead of a maximin neural plan
- [[Sources MOC]]
- [[Optimal Transport MOC]]
