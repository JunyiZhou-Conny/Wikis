---
title: Displacement interpolation
type: concept
status: done
date: 2026-08-17
tags:
  - concept
  - domain/ml
  - domain/math
  - topic/wasserstein
  - topic/neural-ot
distilled_from:
  - "[[2025-choi-diotm-displacement-interpolation]]"
  - "[[2019-peyre-computational-optimal-transport]]"
---

# Displacement interpolation

McCann’s **displacement interpolation** (DI) is the constant-speed geodesic in Wasserstein-2
space: for a Monge map \(T^\star\),
\(\rho_t = [(1-t)\mathrm{Id} + t\,T^\star]_{\#}\mu\) for \(t\in[0,1]\). Under quadratic cost it
coincides with the Benamou–Brenier dynamic OT plan and with the two-marginal \(W_2\) barycenter
path.

## Why it matters / where it shows up

DI is the geometric bridge between **static** OT maps and **dynamic** OT / Wasserstein gradient
flows. Neural methods that only match endpoints (\(t=0,1\)) miss this path; using the whole
interpolant can regularize learning of \(T^\star\) (as in DIOTM).

## Details

- Equivalence (quadratic cost): DI curve = dynamic OT density path = argmin of
  \((1-t)W_2^2(\mu,\rho)+t\,W_2^2(\rho,\nu)\) at each \(t\).
- Velocity along DI geodesics is constant in \(t\) along characteristics; potentials along the
  path obey an HJB-type optimality condition.
- Survey treatment in [[2019-peyre-computational-optimal-transport]]; neural use for stable
  OT-map training in [[2025-choi-diotm-displacement-interpolation]].

## Related

- introduces [[2025-choi-diotm-displacement-interpolation]] — DI dual + HJB regularizer for neural OT maps
- background-for [[2019-peyre-computational-optimal-transport]] — monograph coverage of DI / dynamic OT
- extends [[wasserstein-distance]] — \(W_2\) geodesics / barycentric characterization
- background-for [[neural-optimal-transport]] — DI as a training geometry for neural OT maps
