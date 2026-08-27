---
title: Low-rank optimal transport
type: concept
status: done
date: 2026-08-27
tags:
  - concept
  - domain/ml
  - topic/wasserstein
  - method/low-rank-ot
distilled_from:
  - "[[2025-halmos-hierarchical-refinement]]"
  - "[[2013-cuturi-sinkhorn-distances]]"
  - "[[2019-peyre-computational-optimal-transport]]"
---

# Low-rank optimal transport

Constrain the Kantorovich coupling to **nonnegative rank** \(r\ll n\), writing
\(\mathbf{P}=\mathbf{Q}\,\mathrm{diag}(1/\mathbf{g})\,\mathbf{R}^\top\) with
\(\mathbf{Q}\in\Pi_{\mathbf{a},\mathbf{g}}\), \(\mathbf{R}\in\Pi_{\mathbf{b},\mathbf{g}}\).
Storage and arithmetic become \(O(nr)\) instead of \(O(n^2)\), at the price of a coupling that
cannot be a permutation.

## Why it matters / where it shows up

Sinkhorn made OT differentiable and GPU-friendly, but the plan is still a dense \(n\times n\)
matrix ([[2013-cuturi-sinkhorn-distances]], [[2019-peyre-computational-optimal-transport]]).
Once \(n\) reaches \(10^5\)–\(10^6\) (spatial transcriptomics, ImageNet-scale embeddings) that
matrix does not fit. Low-rank OT is the structural fix: factor the plan through \(r\) shared
components (anchors / co-clusters). Hierarchical Refinement then *stacks* those coarse
factorizations so the finest scale is a bijection again
([[2025-halmos-hierarchical-refinement]]).

## Details

- Nonnegative rank \(\mathrm{rk}_+(\mathbf{P})\) is the smallest \(r\) such that \(\mathbf{P}\)
  is a sum of \(r\) nonnegative rank-1 matrices (Cohen–Rothblum). The feasible set is
  \(\Pi_{\mathbf{a},\mathbf{b}}(r)\).
- The Scetbon–Cuturi–Peyré factorization identifies the factors with co-clusterings of the two
  supports onto the same \(r\) labels. Anchor-point / factored-coupling variants (Forrow et al.)
  are a proxy for the same idea.
- Rank plays the inverse role of Sinkhorn's \(\varepsilon\): small rank \(\leftrightarrow\)
  coarse, high-temperature plans; annealing rank upward is the low-rank analogue of an
  \(\varepsilon\)-schedule.
- A single rank-\(r\) plan is *not* one-to-one. HiRef's contribution is the invariant that an
  *optimal* low-rank factor co-clusters each \(x\) with \(T^\star(x)\), so recursion recovers a
  Monge bijection in linear space.

## Related

- introduces [[2025-halmos-hierarchical-refinement]] — refinement of low-rank factors to a
  full-rank Monge map
- contrasts [[2013-cuturi-sinkhorn-distances]] — quadratic dense plan vs factored \(O(nr)\) plan
- background-for [[2019-peyre-computational-optimal-transport]] — the computational-OT setting
  in which the quadratic bottleneck appears
