---
title: Empirical Wasserstein rates
type: concept
status: done
date: 2026-08-18
tags:
  - concept
  - domain/math
  - topic/wasserstein
  - topic/optimal-transport
  - method/empirical-ot
distilled_from:
  - "[[2015-fournier-empirical-wasserstein-rates]]"
  - "[[2019-peyre-computational-optimal-transport]]"
  - "[[2013-cuturi-sinkhorn-distances]]"
---

# Empirical Wasserstein rates

How fast the **empirical measure** \(\mu_N\) of an \(N\)-sample converges to the population
\(\mu\) when the error is measured in Wasserstein cost \(T_p\) / distance \(W_p\) — the
classical statistical rate \(N^{-p/d}\) (or \(N^{-1/2}\) above the critical line
\(p=d/2\)).

## Why it matters / where it shows up

Plug-in OT losses compare sample measures, so the rate of \(W_p(\mu_N,\mu)\) is the
**statistical** bottleneck of unregularized OT. The curse of dimensionality
(\(N^{-p/d}\) when \(p<d/2\)) is why plain Wasserstein is hard as an ML loss in high \(d\),
and why entropic / Sinkhorn surrogates are attractive statistically as well as
computationally.

## Details

- Non-asymptotic expectation and concentration bounds for any \(p>0\), \(d\ge 1\), under
  moment assumptions: \(N^{-1/2}\) for \(p>d/2\), \(N^{-1/2}\log N\) on the critical line,
  \(N^{-p/d}\) for \(p<d/2\) ([[2015-fournier-empirical-wasserstein-rates]]).
- Surveyed as the classical statistical backdrop in
  [[2019-peyre-computational-optimal-transport]]; the computational Sinkhorn path that
  practitioners use on samples starts from [[2013-cuturi-sinkhorn-distances]].

## Related

- introduces [[2015-fournier-empirical-wasserstein-rates]] — sharp non-asymptotic empirical \(W_p\) rates + concentration
- background-for [[2019-peyre-computational-optimal-transport]] — monograph context for empirical Wasserstein statistics
- background-for [[2013-cuturi-sinkhorn-distances]] — computational engine used when estimating OT from samples
- applies [[wasserstein-distance]] — rates specifically for \(W_p(\mu_N,\mu)\)
- contrasts [[sample-complexity-ot]] — classical curse vs entropic / Sinkhorn \(1/\sqrt{n}\) rates *(grey until that concept lands)*
