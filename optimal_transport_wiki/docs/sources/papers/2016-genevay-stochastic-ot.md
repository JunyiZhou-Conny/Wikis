---
title: "Stochastic Optimization for Large-scale Optimal Transport"
type: source
status: done
date: 2026-08-12
source_kind: paper
tier: A
venue: "NeurIPS 2016"
year: 2016
authors: ["Genevay", "Cuturi", "Peyré", "Bach"]
approx_citations: 450
doi: "10.48550/arXiv.1605.08527"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/wasserstein
  - topic/optimal-transport
  - method/sinkhorn
  - method/entropic-ot
---

# Stochastic Optimization for Large-scale Optimal Transport

Genevay, Cuturi, Peyré & Bach, *NeurIPS 2016*. Recasts (entropic) OT duals as **expectation
maximization** so SAG/SGD/kernel-SGD can solve discrete, semi-discrete, and continuous OT by
sampling — the classic bridge from Sinkhorn batches to online large-scale OT.

## Summary

Exact and Sinkhorn OT solvers assume discrete supports (or prior discretization), which is costly
and introduces bias when the true measures are continuous. This paper shows that dual and
semi-dual OT objectives are expectations over samples from the marginals, so **stochastic
optimization** applies directly. Entropic regularization makes the dual smooth and speeds
convergence. Instantiations cover all three regimes: discrete–discrete (incremental SAG, often
faster than Sinkhorn), discrete–continuous (averaged SGD without discretizing the continuous
side), and continuous–continuous (SGD in an RKHS for the dual potentials — then the first
convergent sampler-only solver for that setting).

## Key claims / results

- Dual \((D_\varepsilon)\) and semi-dual \((S_\varepsilon)\) rewrite as \(\mathbb{E}[f_\varepsilon]\) / \(\mathbb{E}[h_\varepsilon]\) over
  independent samples from \(\mu\) and \(\nu\); for \(\varepsilon>0\) the smoothed \(c\)-transform yields a
  Lipschitz gradient (Lipschitz constant \(\propto 1/\varepsilon\)).
- **Discrete OT:** SAG on the semi-dual uses \(O(N)\) work per step (vs Sinkhorn's full
  matrix–vector product) with \(O(1/k)\) convergence; on 20k-point Word Mover's Distance corpora
  (\(\mathbb{R}^{300}\)), tuned SAG is ~2.5× faster than Sinkhorn to the same dual residual.
- **Semi-discrete OT:** averaged SGD converges at \(O(1/\sqrt{k})\) to the true continuous–discrete
  problem; discretize-then-Sinkhorn/SAG stays biased unless the sample size grows.
- **Continuous OT:** dual SGD in an RKHS expands potentials as kernel sums; under a
  large-enough ball projection and RKHS-representable optima, iterates converge to a dual
  solution of regularized OT — previously open beyond finite-sample proxies.
- Unregularized semi-dual (\(\varepsilon=0\)) is still SGD-amenable (nonsmooth subgradient); fully
  continuous unregularized dual is not cast as unconstrained EM, so continuous experiments use
  \(\varepsilon>0\).

## Methodology

- Start from Kantorovich primal with optional KL entropic penalty \(W_\varepsilon\); derive dual and
  semi-dual via Fenchel–Rockafellar / \(c\)-transform (smoothed log-sum-exp when \(\varepsilon>0\)).
- Discrete: Algorithm 1 — SAG on \(v\in\mathbb{R}^J\), sampling atoms of \(\mu\); optional minibatches.
- Semi-discrete: Algorithm 2 — Polyak–Ruppert averaged SGD sampling from continuous \(\mu\).
- Continuous: Algorithm 3 — SGD in \(\mathcal{H}\times\mathcal{G}\) with universal kernels (e.g. Gaussians);
  evaluate running kernel expansions at new samples (\(O(k^2)\) naive; Fourier / incomplete
  Cholesky noted as accelerators).
- Empirics: Glove word-cloud WMD, 3-D Gaussian-mixture semi-discrete, 1-D Gaussian→mixture
  continuous dual potentials.

## Related

- introduces [[stochastic-dual-ot]] — dual/semi-dual OT as sampleable expectations + SAG/SGD/RKHS solvers
- extends [[entropic-regularization-sinkhorn]] — keeps Sinkhorn's \(\varepsilon\)-smoothing but replaces batch scaling by stochastic dual ascent
- applies [[monge-kantorovich-formulations]] — works the Kantorovich dual / semi-dual (Kantorovich potentials)
- background-for [[wasserstein-distance]] — computes regularized \(W_\varepsilon\) (and \(\varepsilon\to 0\) limits) between discrete or continuous measures
- extends [[2013-cuturi-sinkhorn-distances]] — online dual alternative that can beat Sinkhorn on large discrete supports
- background-for [[2019-peyre-computational-optimal-transport]] — early stochastic / semi-discrete chapter of the computational-OT stack that monograph surveys
- [[Sources MOC]]
- [[Optimal Transport MOC]]
