---
title: "Interpolating between Optimal Transport and MMD using Sinkhorn Divergences"
type: source
status: done
date: 2026-08-02
source_kind: paper
tier: A
venue: "AISTATS 2019"
year: 2019
authors: ["Feydy", "Séjourné", "Vialard", "Amari", "Trouvé", "Peyré"]
approx_citations: 700
doi: "10.48550/arXiv.1810.08278"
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

# Interpolating between Optimal Transport and MMD using Sinkhorn Divergences

Feydy, Séjourné, Vialard, Amari, Trouvé & Peyré, *AISTATS 2019*. Canonical theory paper for
**Sinkhorn divergences** as positive, convex, weak\*-metrizing losses that interpolate OT and
MMD. Tier A as the method-defining geometric analysis of debiased entropic OT (OpenAlex ~144
undercounts; ~700 approx Scholar).

## Summary

Plain entropic OT (\(\mathrm{OT}_\varepsilon\)) is a biased discrepancy: it need not vanish at
\(\alpha=\beta\), so model fitting can converge to the wrong target. This paper studies the
**debiased Sinkhorn divergence**
\(S_\varepsilon(\alpha,\beta)=\mathrm{OT}_\varepsilon(\alpha,\beta)-\tfrac12\mathrm{OT}_\varepsilon(\alpha,\alpha)-\tfrac12\mathrm{OT}_\varepsilon(\beta,\beta)\)
and proves it is a symmetric, positive definite, smooth, separately convex loss that **metrizes
convergence in law**. As \(\varepsilon\to 0\) it recovers OT geometry; as \(\varepsilon\to\infty\)
it behaves like an MMD / energy distance for the Gibbs kernel \(k_\varepsilon=\exp(-C/\varepsilon)\).
A GPU Sinkhorn scheme makes gradients practical at ~\(10^6\) samples.

## Key claims / results

- **Theorem 1:** under a Lipschitz cost inducing a positive universal kernel \(k_\varepsilon\),
  \(S_\varepsilon\) is symmetric, positive definite, smooth, convex in each argument, and
  metrizes weak\* convergence (\(S_\varepsilon(\alpha,\beta)=0\Leftrightarrow\alpha=\beta\);
  \(\alpha_n\rightharpoonup\alpha\Leftrightarrow S_\varepsilon(\alpha_n,\alpha)\to 0\)).
- Holds for compact metric spaces and for bounded-support measures on \(\mathbb{R}^D\) with
  costs \(\|x-y\|\) or \(\|x-y\|^2\) (Laplacian / Gaussian kernels).
- Debiasing removes the entropic bias of \(\mathrm{OT}_\varepsilon\): the unique minimizer of
  \(\alpha\mapsto S_\varepsilon(\alpha,\beta)\) is the target \(\beta\).
- Relies on a new **Sinkhorn entropy** (weak\* continuous) and its Bregman divergence.
- Large-scale numerics: Sinkhorn dual potentials + KeOps-style kernel ops yield GPU gradients
  for million-sample batches; empirical interpolation between OT and MMD regimes.

## Methodology

- Start from entropic OT
  \(\mathrm{OT}_\varepsilon(\alpha,\beta)=\min_{\pi_1=\alpha,\pi_2=\beta}\int C\,d\pi+\varepsilon\,\mathrm{KL}(\pi|\alpha\otimes\beta)\).
- Debias via the three-term Sinkhorn divergence \(S_\varepsilon\); analyze through the dual
  soft-max formulation and the Sinkhorn-entropy Bregman divergence.
- Compute with Sinkhorn–Knopp on \(K=\exp(-C/\varepsilon)\); autodiff the dual potentials for
  measure-fitting gradients.

## Related

- introduces [[sinkhorn-divergence]] — positivity, convexity, and weak\* metrization of the debiased entropic loss
- extends [[2013-cuturi-sinkhorn-distances]] — replaces biased Sinkhorn distances by a definite OT↔MMD interpolant
- applies [[entropic-regularization-sinkhorn]] — Sinkhorn scaling is the computational engine for \(S_\varepsilon\)
- background-for [[wasserstein-distance]] — recovers OT / Wasserstein geometry as \(\varepsilon\to 0\)
- background-for [[2019-sejourne-unbalanced-sinkhorn-divergences]] — Séjourné et al. lift this debiasing to unbalanced OT
- extends [[2018-genevay-sinkhorn-divergences]] — supplies the geometric theory for the Sinkhorn loss used in generative modeling *(grey until Genevay PR merges)*
- applies [[2019-peyre-computational-optimal-transport]] — sits in the entropic-OT toolkit that monograph surveys
- [[Sources MOC]]
- [[Optimal Transport MOC]]
