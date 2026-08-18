---
title: "On the rate of convergence in Wasserstein distance of the empirical measure"
type: source
status: done
date: 2026-08-18
source_kind: paper
tier: A
venue: "Probability Theory and Related Fields"
year: 2015
authors: ["Fournier", "Guillin"]
approx_citations: 1500
doi: "10.1007/s00440-014-0583-7"
source_path: ""
tags:
  - source
  - domain/math
  - domain/literature
  - topic/wasserstein
  - topic/optimal-transport
  - method/empirical-ot
---

# On the rate of convergence in Wasserstein distance of the empirical measure

Fournier & Guillin, *Probability Theory and Related Fields* 2015 (vol. 162:707–738;
arXiv:1312.2128). Canonical **statistical** root for empirical Wasserstein rates: sharp
non-asymptotic \(L^p\) bounds and concentration for \(W_p(\mu_N,\mu)\). Tier A as the
method-canonical rates paper (top probability venue; ~1500 Semantic Scholar cites —
Crossref ~719 / OpenAlex undercount the Springer record).

## Summary

Let \(\mu_N\) be the empirical measure of an i.i.d. \(N\)-sample from \(\mu\in\mathcal{P}(\mathbb{R}^d)\).
Classical Glivenko–Cantelli gives weak convergence of \(\mu_N\to\mu\); this paper
**quantifies** that convergence in the Wasserstein cost \(T_p\) / distance \(W_p\) for **any**
order \(p>0\) and dimension \(d\ge 1\). Under moment (or exponential-moment) assumptions on
\(\mu\), it supplies matching non-asymptotic expectation bounds whose leading rates flip
with the regime \(p\gtrless d/2\), plus deviation inequalities, then extends the moment
bounds beyond i.i.d. samples to \(\rho\)-mixing sequences, Markov chains, and some
interacting particle systems.

## Key claims / results

- **Moment rates (Thm. 1):** if \(M_q(\mu)<\infty\) for some \(q>p\), then
  \(\mathbb{E}[T_p(\mu_N,\mu)]\lesssim M_q(\mu)^{p/q}\) times
  \(N^{-1/2}\) when \(p>d/2\), \(N^{-1/2}\log(1+N)\) when \(p=d/2\), and
  \(N^{-p/d}\) when \(p<d/2\) (plus a moment-tail term \(N^{-(q-p)/q}\) that vanishes for
  large \(q\)).
- **Sharpness:** matching lower bounds for two-point / separated-support laws
  (\(N^{-1/2}\)), uniform-on-cube laws (\(N^{-p/d}\)), Ajtai–Komlós–Tusnády-type
  \(\sqrt{\log N/N}\) at \(p=d/2=1\), and heavy-tailed laws (moment-tail term).
- **Concentration (Thm. 2):** under exponential moments or \(M_q\) with \(q>2p\),
  sub-Gaussian / sub-Weibull / polynomial tails for \(T_p(\mu_N,\mu)\), with dimension
  entering via \(\exp(-c N x^{d/p})\) when \(p<d/2\).
- **Beyond i.i.d.:** the same \(L^p\) rates carry over to stationary \(\rho\)-mixing
  sequences, geometrically ergodic Markov chains, and McKean–Vlasov-type particle systems.

## Methodology

- Quantization / dyadic partitioning arguments in the spirit of Dereich–Scheutzow–Schottstedt,
  simplified and extended to all \(p>0\) and the critical line \(p=d/2\).
- Moment and exponential-moment assumptions \(M_q(\mu)\), \(E_{\alpha,\gamma}(\mu)\) to control
  tails; coupling / transportation cost \(T_p\) analyzed directly (then \(W_p=T_p^{1/p}\) for
  \(p>1\)).
- Deviation inequalities via moment-generating-function / truncation arguments; dependence
  handled by mixing coefficients or particle-system couplings.

## Related

- introduces [[empirical-wasserstein-rates]] — canonical non-asymptotic \(W_p(\mu_N,\mu)\) rates and concentration
- applies [[wasserstein-distance]] — statistical convergence of empirical measures in \(W_p\) / \(T_p\)
- applies [[monge-kantorovich-formulations]] — rates for the Kantorovich cost between \(\mu_N\) and \(\mu\)
- background-for [[2019-peyre-computational-optimal-transport]] — the classical empirical-\(W_p\) rate picture that monograph surveys
- background-for [[2013-cuturi-sinkhorn-distances]] — statistical counterpart to the computational Sinkhorn engine used on samples
- background-for [[sample-complexity-ot]] — classical \(n^{-p/d}\) / \(n^{-1/2}\) root that entropic Sinkhorn sample-complexity improves on *(grey until Genevay sample-complexity PR merges)*
- background-for [[2019-genevay-sample-complexity-sinkhorn]] — classical OT rates that Sinkhorn divergences beat statistically *(grey until that PR merges)*
- [[Sources MOC]]
- [[Optimal Transport MOC]]
