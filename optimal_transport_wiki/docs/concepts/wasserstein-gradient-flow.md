---
title: Wasserstein gradient flow
type: concept
status: done
date: 2026-08-05
tags:
  - concept
  - domain/math
  - topic/wasserstein
distilled_from:
  - "[[1998-jordan-variational-fokker-planck]]"
  - "[[2019-peyre-computational-optimal-transport]]"
  - "[[2018-chizat-unbalanced-ot-formulations]]"
---

# Wasserstein gradient flow

Evolution of a probability measure as **steepest descent of an energy** in the Wasserstein metric
W₂ — equivalently, a continuum limit of JKO proximal steps that each solve a quadratic OT problem.

## Why it matters / where it shows up

It turns OT geometry into a dynamical principle: diffusion, aggregation, and many PDEs become
gradient flows on (P(ℝᵈ), W₂). This viewpoint underpins Otto calculus, dynamic OT / displacement
interpolation, unbalanced WFR flows, and modern score-based / Schrödinger-bridge generative
models that move mass along Wasserstein-type paths.

## Details

- **JKO scheme** ([[1998-jordan-variational-fokker-planck]]): each step minimizes
  F(ρ) + (1/(2h)) W₂²(ρ, ρ_k); as h → 0 one recovers the Fokker–Planck equation as the W₂
  gradient flow of free energy.
- Continuum velocity fields realizing these curves sit in the **Benamou–Brenier** dynamic
  formulation ([[benamou-brenier-formulation]], [[2000-benamou-dynamic-formulation]] — grey until
  that PR merges).
- **Unbalanced** geometries (WFR / Hellinger–Kantorovich) extend the same gradient-flow idea when
  mass can be created or destroyed ([[2018-chizat-unbalanced-ot-formulations]],
  [[wasserstein-fisher-rao-metric]]).
- Surveyed among computational-OT primitives and Wasserstein geometry
  ([[2019-peyre-computational-optimal-transport]]).

## Related

- introduces [[1998-jordan-variational-fokker-planck]] — original JKO / Wasserstein gradient-flow identification for Fokker–Planck
- background-for [[2019-peyre-computational-optimal-transport]] — monograph treatment of Wasserstein geometry and dynamic OT
- extends [[wasserstein-distance]] — promotes W₂ from a static distance to the metric of steepest descent
- applies [[monge-kantorovich-formulations]] — each proximal step is a quadratic Monge–Kantorovich problem
- background-for [[2018-chizat-unbalanced-ot-formulations]] — unbalanced dynamic OT generalizes Wasserstein gradient-flow geometry
- background-for [[benamou-brenier-formulation]] — dynamic kinetic-energy characterization of W₂ curves (grey until Benamou PR merges)
