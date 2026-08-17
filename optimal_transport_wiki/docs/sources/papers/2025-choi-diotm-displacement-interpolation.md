---
title: "Improving Neural Optimal Transport via Displacement Interpolation"
type: source
status: done
date: 2026-08-17
source_kind: paper
tier: A
venue: "ICLR 2025"
year: 2025
authors: ["Choi", "Chen", "Choi"]
approx_citations: 9
doi: "10.48550/arXiv.2410.03783"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/neural-ot
  - topic/wasserstein
  - method/neural-ot
---

# Improving Neural Optimal Transport via Displacement Interpolation

Choi, Chen & Choi, *ICLR 2025*. **DIOTM** stabilizes maximin neural OT-map learning by
training on the full **displacement-interpolation** trajectory, with an HJB regularizer on the
time-dependent Kantorovich potential.

## Summary

Static neural OT-map solvers that optimize a max–min semi-dual (OTM / related NOT-style
adversarial maps) are often unstable and hyperparameter-sensitive in high dimension. DIOTM
reuses McCann displacement interpolants \(\rho_t^\star = [(1-t)\mathrm{Id} + t\,T^\star]_{\#}\mu\) —
equivalently the Benamou–Brenier dynamic plan under quadratic cost — and derives a dual
max–min at each \(t\) over bidirectional maps and a time-dependent potential \(V_t\). Parametrizing
intermediate generators through boundary maps \({\overrightarrow{T}},{\overleftarrow{T}}\) lets one
pair of networks match the whole interpolant path; an **HJB regularizer**
\(\partial_t V + \tfrac{1}{4\alpha}\|\nabla V\|^2 = 0\) further stabilizes the potential. Empirically
DIOTM recovers synthetic OT maps more accurately than OTM and reports stronger, more
\(\lambda\)-robust FID on unpaired I2I (e.g. Male→Female 64² FID 5.27; Wild→Cat 64² FID 10.72).

## Key claims / results

- Dual of the DI barycenter characterization
  \(\rho_t^\star = \arg\inf_\rho\,(1-t)W_2^2(\mu,\rho)+t\,W_2^2(\rho,\nu)\) yields a constrained
  two-potential problem; collapsing potentials to \(V_t\) gives a time-indexed semi-dual with
  rescaled costs \(c_{s,t}(x,y)=\alpha\|x-y\|^2/(t-s)\).
- Optimal \(V_t^\star\) can be chosen to satisfy the HJB PDE along \(\rho^\star\); enforcing it as a
  regularizer \(\mathcal{R}(V_\phi)\) improves map accuracy vs OTM / R1 penalties and is less
  brittle in \(\lambda\).
- Intermediate maps are tied to static bidirectional OT maps via
  \({\overrightarrow{T}}_t(x)=(1-t)x+t\,{\overrightarrow{T}}(x)\) (and the reverse), so
  training aggregates \(t\sim U[0,1]\) rather than only the \(t=1\) OTM endpoint.
- Synthetic OT recovery (POT proxy): lower \(W_2\) on 3/4 tasks and better \(L^2\) map error vs OTM
  on all four (G→8G / 25G, Moon→Spiral, G→Circles).
- I2I FID vs NOT / OTM / DSBM / ASBM: DIOTM is best among reported OT baselines on the three
  benchmarks; training curves stay stable where OTM’s map loss diverges.
- Limitations: needs both forward and reverse maps; theory/parametrization restricted to
  **quadratic** cost.

## Methodology

- Start from Benamou–Brenier / McCann DI equivalence under \(c(x,y)=\alpha\|x-y\|^2\).
- Derive DI dual (Thm 3.1) and HJB optimality for \(V_t\) (Thm 3.3); form max–min objective
  \(\mathcal{L}^{\mathrm{DI}}\) over \(V_\phi\), \({\overrightarrow{T}}_{\theta_1}\),
  \({\overleftarrow{T}}_{\theta_2}\) plus \(\lambda\mathcal{R}(V_\phi)\).
- Alternate potential ascent (with HJB on both generated interpolants) and map descent
  (Alg. 1); \(t\sim U[0,1]\) (degenerate \(t=\delta_1\) recovers OTM-like training).
- Evaluate with POT discrete OT on synthetics; FID on CelebA Male↔Female and AFHQ Wild↔Cat.

## Related

- extends [[neural-optimal-transport]] — displacement-interpolation maximin + HJB regularizer for stable OT maps
- applies [[displacement-interpolation]] — McCann DI / dynamic OT path as the training signal for static maps
- applies [[monge-kantorovich-formulations]] — time-indexed semi-dual / \(c\)-transform parametrization of maps
- background-for [[wasserstein-distance]] — \(W_2\) barycenter view of DI and quadratic-cost geometry
- extends [[2023-korotin-neural-optimal-transport]] — sibling maximin neural OT-map line; DIOTM targets static quadratic maps via the full DI trajectory rather than weak/stochastic plans
- grey-links [[benamou-brenier-formulation]] / [[2000-benamou-dynamic-formulation]] — dynamic OT root of DI (pending open PR)
- [[Sources MOC]]
- [[Optimal Transport MOC]]
