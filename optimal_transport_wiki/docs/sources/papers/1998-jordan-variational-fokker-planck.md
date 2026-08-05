---
title: "The Variational Formulation of the Fokker–Planck Equation"
type: source
status: done
date: 2026-08-05
source_kind: paper
tier: A
venue: "SIAM Journal on Mathematical Analysis"
year: 1998
authors: ["Jordan", "Kinderlehrer", "Otto"]
approx_citations: 2100
doi: "10.1137/S0036141096303359"
source_path: ""
tags:
  - source
  - domain/math
  - domain/literature
  - topic/wasserstein
---

# The Variational Formulation of the Fokker–Planck Equation

Jordan, Kinderlehrer & Otto, *SIAM J. Math. Anal.* 1998. The canonical paper that identifies
Fokker–Planck dynamics as a **Wasserstein gradient flow** of free energy — origin of the JKO
scheme.

## Summary

For Fokker–Planck equations whose drift is the gradient of a potential, the paper constructs a
**time-discrete iterative variational scheme** in which each step is a proximal minimization of
free energy with step size measured in the **Wasserstein metric** on probability measures. The
discrete solutions converge to the continuum Fokker–Planck flow, revealing that the dynamics are
a **steepest descent / gradient flux** of free energy with respect to the Wasserstein geometry —
not the usual L² geometry on densities.

## Key claims / results

- Introduces the **JKO scheme**: ρ_{k+1} ∈ argmin_ρ { F(ρ) + (1/(2h)) W₂²(ρ, ρ_k) }, where F is
  the free-energy functional (internal energy + potential energy) and h is the time step.
- Proves that the discrete iterates converge (as h → 0) to the solution of the Fokker–Planck PDE.
- Establishes that Fokker–Planck evolution is the **Wasserstein gradient flow** of free energy —
  the metric that governs the time step is W₂, not an L² density norm.
- Applies for a broad class of potentials; opens the Otto calculus / Wasserstein-space PDE program
  used throughout modern OT analysis.

## Methodology

- Discrete proximal / minimizing-movements scheme in (P(ℝᵈ), W₂); Γ-convergence / energy-dissipation
  arguments to pass to the continuum Fokker–Planck limit.

## Related

- introduces [[wasserstein-gradient-flow]] — Wasserstein steepest descent of free energy / JKO scheme
- applies [[wasserstein-distance]] — uses W₂ as the geometry that times each proximal step
- applies [[monge-kantorovich-formulations]] — each JKO step is a quadratic OT problem between successive measures
- background-for [[benamou-brenier-formulation]] — dynamic W₂ geodesics later give the continuum velocity field for the same geometry (grey until Benamou PR merges)
- background-for [[2000-benamou-dynamic-formulation]] — Benamou–Brenier CFD formulation builds on the Wasserstein metric structure crystallized here (grey until that PR merges)
- background-for [[2018-chizat-unbalanced-ot-formulations]] — unbalanced / WFR dynamic formulations extend Wasserstein gradient-flow geometry beyond mass conservation
- background-for [[2019-peyre-computational-optimal-transport]] — monograph surveys Wasserstein geometry and dynamic OT rooted in this viewpoint
- [[Sources MOC]]
- [[Optimal Transport MOC]]
