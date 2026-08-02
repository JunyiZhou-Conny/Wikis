---
title: Sinkhorn divergence
type: concept
status: done
date: 2026-08-02
tags:
  - concept
  - domain/ml
  - topic/optimal-transport
  - topic/wasserstein
  - method/sinkhorn
  - method/entropic-ot
distilled_from:
  - "[[2019-feydy-sinkhorn-divergences]]"
  - "[[2019-sejourne-unbalanced-sinkhorn-divergences]]"
  - "[[2013-cuturi-sinkhorn-distances]]"
---

# Sinkhorn divergence

A **debiased entropic optimal-transport loss**: subtract the self-transport terms so the loss
vanishes when the two measures agree —
\(S_\varepsilon(\alpha,\beta)=\mathrm{OT}_\varepsilon(\alpha,\beta)-\tfrac12\mathrm{OT}_\varepsilon(\alpha,\alpha)-\tfrac12\mathrm{OT}_\varepsilon(\beta,\beta)\).

## Why it matters / where it shows up

Plain Sinkhorn / entropic OT is a biased discrepancy (nonzero at \(\alpha=\beta\)) and blurs
couplings. Debiasing yields a positive, convex, weak\*-metrizing ML loss that still runs on
Sinkhorn iterations, interpolates toward MMD as \(\varepsilon\to\infty\), and extends to
unbalanced mass transport.

## Details

- Geometric guarantees (positivity, separate convexity, metrization of convergence in law) are
  proved via a Sinkhorn-entropy Bregman divergence
  ([[2019-feydy-sinkhorn-divergences]]).
- Built on entropic OT / Sinkhorn distances ([[2013-cuturi-sinkhorn-distances]]).
- Extended to **unbalanced** marginals via divergence-penalized formulations
  ([[2019-sejourne-unbalanced-sinkhorn-divergences]]).
- Used as a generative / measure-fitting training loss in the balanced setting
  ([[2018-genevay-sinkhorn-divergences]] — grey until that PR merges).

## Related

- introduces [[2019-feydy-sinkhorn-divergences]] — positivity / convexity / weak\* metrization of \(S_\varepsilon\)
- extends [[2019-sejourne-unbalanced-sinkhorn-divergences]] — unbalanced Sinkhorn divergences
- applies [[2013-cuturi-sinkhorn-distances]] — debiasing sits on top of entropic OT / Sinkhorn
- applies [[2018-genevay-sinkhorn-divergences]] — Sinkhorn loss for generative models *(grey until Genevay PR merges)*
