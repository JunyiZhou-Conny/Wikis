---
title: Stochastic dual OT
type: concept
status: done
date: 2026-08-12
tags:
  - concept
  - domain/ml
  - topic/optimal-transport
  - topic/wasserstein
  - method/entropic-ot
distilled_from:
  - "[[2016-genevay-stochastic-ot]]"
  - "[[2013-cuturi-sinkhorn-distances]]"
  - "[[2019-peyre-computational-optimal-transport]]"
---

# Stochastic dual OT

Treating the (entropic) Kantorovich **dual / semi-dual as an expectation** over samples from the
marginals, then maximizing it with SAG, averaged SGD, or RKHS SGD — so OT can be solved by
sampling alone in discrete, semi-discrete, and continuous regimes.

## Why it matters / where it shows up

Sinkhorn and LP solvers need finite supports. Many ML measures are only available as samplers
(high-dimensional densities, generative models). Stochastic dual OT removes the discretize-first
bottleneck and, for continuous–continuous pairs, gives a convergent method that does not reduce
to empirical OT on a frozen sample.

## Details

- Dual objectives \(F_\varepsilon(u,v)\) and \(H_\varepsilon(v)\) rewrite as \(\mathbb{E}_{X\sim\mu,Y\sim\nu}[f_\varepsilon]\) /
  \(\mathbb{E}_{X\sim\mu}[h_\varepsilon]\); entropic \(\varepsilon>0\) yields a smooth \(c\)-transform and Lipschitz
  gradients ([[2016-genevay-stochastic-ot]]).
- Discrete: incremental **SAG** on the semi-dual can outperform batch **Sinkhorn**
  ([[2013-cuturi-sinkhorn-distances]]) on large supports.
- Semi-discrete / continuous: averaged SGD and kernel SGD target the population dual, avoiding
  discretization bias that empirical Sinkhorn inherits.
- Sits inside the broader computational-OT toolkit surveyed in
  [[2019-peyre-computational-optimal-transport]].

## Related

- introduces [[2016-genevay-stochastic-ot]] — NeurIPS 2016 method paper for SAG / SGD / RKHS dual solvers
- extends [[2013-cuturi-sinkhorn-distances]] — stochastic dual ascent as an alternative to Sinkhorn scaling
- background-for [[2019-peyre-computational-optimal-transport]] — monograph context for semi-discrete and large-scale solvers
- applies [[monge-kantorovich-formulations]] — optimizes Kantorovich dual potentials
- contrasts [[entropic-regularization-sinkhorn]] — same \(\varepsilon\)-regularized geometry, different optimizer (online dual vs matrix scaling)
