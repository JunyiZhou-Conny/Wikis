---
title: Entropy-Transport
type: concept
status: done
date: 2026-07-31
tags:
  - concept
  - domain/math
  - topic/unbalanced-ot
distilled_from:
  - "[[2018-liero-hellinger-kantorovich]]"
  - "[[2018-chizat-unbalanced-ot-formulations]]"
---

# Entropy-Transport

**Entropy-Transport (ET)** is the static unbalanced-OT class that minimizes a linear
transport cost plus convex **entropy / \(f\)-divergence** penalties on how far a coupling's
marginals deviate from the assigned measures — allowing unequal total mass.

## Why it matters / where it shows up

It is the variational language behind Hellinger–Kantorovich / WFR and most practical
unbalanced Sinkhorn solvers: once marginals are soft (KL, TV, …) rather than hard
equalities, growth, outliers, and population change become first-class. Neural unbalanced
OT (e.g. map + mass scaling) is usually a parameterization of this static ET problem.

## Details

- **Primal:** \(\inf_\gamma \mathscr{F}_1(\gamma_1|\mu_1)+\mathscr{F}_2(\gamma_2|\mu_2)+\int c\,d\gamma\)
  over nonnegative couplings; classical Kantorovich OT is the indicator-entropy limit
  ([[2018-liero-hellinger-kantorovich]]).
- **Dual / homogeneous forms:** entropy conjugates yield dual potentials with modified
  objectives; a 1-homogeneous marginal-perspective cost gives an equivalent cone-friendly
  formulation ([[2018-liero-hellinger-kantorovich]]).
- **Logarithmic ET → HK / WFR:** log entropies plus a truncated squared distance recover
  Hellinger–Kantorovich, equivalent to Chizat et al.'s static unbalanced / WFR geometry
  ([[2018-chizat-unbalanced-ot-formulations]], [[wasserstein-fisher-rao-metric]]).

## Related

- introduces [[2018-liero-hellinger-kantorovich]] — full ET theory + logarithmic case → Hellinger–Kantorovich
- introduces [[2018-chizat-unbalanced-ot-formulations]] — concurrent static Kantorovich unbalanced formulation (divergence-penalized marginals)
- applies [[balanced-vs-unbalanced-ot]] — ET is the static mechanism realizing unbalanced (mass-changing) transport
- background-for [[wasserstein-fisher-rao-metric]] — logarithmic ET is the static variational definition of HK / WFR
