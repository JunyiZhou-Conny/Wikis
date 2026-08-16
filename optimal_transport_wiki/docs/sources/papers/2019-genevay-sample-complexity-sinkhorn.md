---
title: "Sample Complexity of Sinkhorn Divergences"
type: source
status: done
date: 2026-08-16
source_kind: paper
tier: A
venue: "AISTATS 2019"
year: 2019
authors: ["Genevay", "Chizat", "Bach", "Cuturi", "Peyré"]
approx_citations: 250
doi: "10.48550/arXiv.1810.02733"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/math
  - domain/literature
  - topic/wasserstein
  - method/sinkhorn
  - method/entropic-ot
---

# Sample Complexity of Sinkhorn Divergences

Genevay, Chizat, Bach, Cuturi & Peyré, *AISTATS 2019* (PMLR 89:1574–1583). Canonical
**statistical** companion to Sinkhorn divergences: first sample-complexity bound showing
entropic OT / Sinkhorn divergences scale like MMD (\(1/\sqrt{n}\)), with an
\(\varepsilon\)-dependent constant that completes the OT↔MMD bridge. Tier A as the
method-defining sample-complexity result (OpenAlex ~141 undercounts the arXiv record;
~250 approx Scholar-scale).

## Summary

Wasserstein distances suffer a statistical **curse of dimensionality**
(\(\sim n^{-1/d}\)), while MMD enjoys parametric \(1/\sqrt{n}\) rates. Sinkhorn
divergences interpolate the two computationally; this paper shows they also interpolate
**statistically**. By bounding how well Sinkhorn costs approximate OT as
\(\varepsilon\to 0\), proving Sinkhorn potentials live in an \(\varepsilon\)-controlled
Sobolev / RKHS ball independent of the measures, and rewriting the dual as an RKHS
maximization, the authors obtain the first sample-complexity guarantee for Sinkhorn
divergences: expectation gap \(O(e^{\kappa/\varepsilon}n^{-1/2}(1+\varepsilon^{-\lfloor d/2\rfloor}))\).
Large \(\varepsilon\) recovers MMD-like rates; small \(\varepsilon\) pays an exponential
price that recovers the OT curse.

## Key claims / results

- **Approximation (Thm. 1):** for \(L\)-Lipschitz costs on bounded supports of diameter
  \(D\), \(0\le W_\varepsilon(\alpha,\beta)-W(\alpha,\beta)\le 2\varepsilon d\log(e^{2}LD/(\sqrt{d}\,\varepsilon))\),
  hence \(\sim 2\varepsilon d\log(1/\varepsilon)\) as \(\varepsilon\to 0\).
- **Potential regularity (Thm. 2):** for smooth costs on compact sets, Sinkhorn potentials
  \((u,v)\) are uniformly bounded in \(\mathbf{H}^{s}(\mathbb{R}^{d})\) with
  \(\|u\|_{\mathbf{H}^{s}}=O(1+\varepsilon^{1-s})\) (constants independent of the two
  measures) — so potentials live in a fixed RKHS ball.
- **Sample complexity (Thm. 3):**
  \(\mathbb{E}|W_\varepsilon(\alpha,\beta)-W_\varepsilon(\hat\alpha_n,\hat\beta_n)|
  =O\bigl(e^{\kappa/\varepsilon}n^{-1/2}(1+\varepsilon^{-\lfloor d/2\rfloor})\bigr)\)
  with \(\kappa=2L|\mathcal{X}|+\|c\|_\infty\). Asymptotically MMD-like for large
  \(\varepsilon\), and exponentially worse as \(\varepsilon\to 0\).
- Concentration corollary: same rate with high probability via Rademacher arguments.
- Experiments illustrate the bias–variance tradeoff in \(\varepsilon\) when estimating
  population Sinkhorn divergences from samples.

## Methodology

- Dual / Sinkhorn-potential analysis of entropic OT and the debiased Sinkhorn divergence.
- Sobolev embedding of potentials → RKHS formulation of the Sinkhorn dual.
- Rademacher complexity (Bartlett–Mendelson) to control the empirical process over the
  RKHS ball, yielding the \(1/\sqrt{n}\) rate with explicit \(\varepsilon\) dependence.

## Related

- introduces [[sample-complexity-ot]] — first \(1/\sqrt{n}\) sample-complexity theorem for Sinkhorn divergences / entropic OT
- applies [[entropic-regularization-sinkhorn]] — statistical rates for the entropic / Sinkhorn dual
- applies [[wasserstein-distance]] — shows how regularization trades OT approximation for parametric rates
- extends [[2013-cuturi-sinkhorn-distances]] — adds population-vs-sample analysis on top of Sinkhorn distances
- background-for [[2019-peyre-computational-optimal-transport]] — the statistical half of the computational-OT story that monograph surveys
- extends [[2019-feydy-sinkhorn-divergences]] — supplies sample-complexity theory for the Sinkhorn-divergence loss *(grey until Feydy PR merges)*
- extends [[2018-genevay-sinkhorn-divergences]] — statistical companion to learning with Sinkhorn divergences *(grey until Genevay 2018 PR merges)*
- applies [[sinkhorn-divergence]] — rates for the debiased entropic loss *(grey until that concept lands)*
- [[Sources MOC]]
- [[Optimal Transport MOC]]
