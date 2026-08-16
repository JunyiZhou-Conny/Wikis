---
title: Sample complexity of OT / Sinkhorn divergences
type: concept
status: done
date: 2026-08-16
tags:
  - concept
  - domain/ml
  - domain/math
  - topic/optimal-transport
  - topic/wasserstein
  - method/sinkhorn
  - method/entropic-ot
distilled_from:
  - "[[2019-genevay-sample-complexity-sinkhorn]]"
  - "[[2013-cuturi-sinkhorn-distances]]"
  - "[[2019-peyre-computational-optimal-transport]]"
---

# Sample complexity of OT / Sinkhorn divergences

How fast empirical optimal-transport costs (or their entropic / Sinkhorn-divergence
surrogates) converge to their population values as the sample size \(n\) grows — the
**statistical** counterpart of computational OT.

## Why it matters / where it shows up

Plain Wasserstein distances suffer a curse of dimensionality (\(\sim n^{-1/d}\)), so
plug-in OT losses overfit in high \(d\). Entropic regularization / Sinkhorn divergences
restore parametric \(1/\sqrt{n}\) rates (at the price of an \(\varepsilon\)-dependent
constant), which is why regularized OT is usable as an ML loss on samples.

## Details

- Classical OT between empirical measures converges slowly in dimension
  ([[2019-peyre-computational-optimal-transport]] surveys the statistical picture;
  Dudley / Fournier–Guillin-type rates).
- Entropic OT and **Sinkhorn divergences** achieve MMD-like \(1/\sqrt{n}\) sample
  complexity with constants that blow up as \(\varepsilon\to 0\)
  ([[2019-genevay-sample-complexity-sinkhorn]]).
- The same entropic Sinkhorn scheme that made OT computationally practical
  ([[2013-cuturi-sinkhorn-distances]]) is what unlocks the better statistical rate.

## Related

- introduces [[2019-genevay-sample-complexity-sinkhorn]] — first sample-complexity bound for Sinkhorn divergences
- background-for [[2013-cuturi-sinkhorn-distances]] — the computational Sinkhorn engine whose statistical rates are analyzed later
- background-for [[2019-peyre-computational-optimal-transport]] — monograph context for OT sample complexity vs MMD
- applies [[sinkhorn-divergence]] — rates specifically for the debiased Sinkhorn loss *(grey until that concept lands)*
