---
title: Near-linear Sinkhorn / Greenkhorn
type: concept
status: done
date: 2026-08-09
tags:
  - concept
  - domain/ml
  - domain/math
  - topic/optimal-transport
  - topic/computational-ot
  - method/sinkhorn
distilled_from:
  - "[[2017-altschuler-near-linear-sinkhorn]]"
  - "[[2013-cuturi-sinkhorn-distances]]"
---

# Near-linear Sinkhorn / Greenkhorn

The complexity viewpoint on entropic OT: with the right temperature and rounding, **Sinkhorn
matrix scaling** (or its greedy **Greenkhorn** cousin) approximates discrete optimal transport
to additive accuracy \(\varepsilon\) in time nearly linear in the \(n^2\) cost-matrix entries.

## Why it matters / where it shows up

Cuturi made Sinkhorn the practical engine of ML-scale OT; this line supplies the matching
**theory** — why entropic OT is not just fast empirically but a true near-linear approximation
algorithm — and a greedy update rule that often wins in wall-clock.

## Details

- Approximate the Kantorovich LP by entropic projection of \(A=\exp(-\eta C)\), then **round**
  to exact marginals ([[2017-altschuler-near-linear-sinkhorn]]).
- KL / Pinsker analysis gives \(\ell_1\) marginal control with iteration counts free of an
  extra \(n\) factor that earlier \(\ell_2\) analyses paid ([[2017-altschuler-near-linear-sinkhorn]]).
- **Greenkhorn** updates the single most violating row or column each step — same asymptotics,
  less work per iteration in practice ([[2017-altschuler-near-linear-sinkhorn]]).
- Builds directly on the entropic Sinkhorn scheme of [[2013-cuturi-sinkhorn-distances]].

## Related

- introduces [[2017-altschuler-near-linear-sinkhorn]] — near-linear guarantee + Greenkhorn
- extends [[2013-cuturi-sinkhorn-distances]] — complexity and greedy refinement of Sinkhorn distances
- applies [[entropic-regularization-sinkhorn]] — the scaling engine being analyzed
- background-for [[wasserstein-distance]] — additive approximation of discrete Wasserstein costs
