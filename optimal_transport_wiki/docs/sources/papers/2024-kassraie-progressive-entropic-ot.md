---
title: "Progressive Entropic Optimal Transport Solvers"
type: source
status: done
date: 2026-09-02
source_kind: paper
tier: A
venue: "NeurIPS 2024"
year: 2024
authors: ["Kassraie", "Pooladian", "Klein", "Thornton", "Niles-Weed", "Cuturi"]
approx_citations: 13
doi: "10.52202/079017-0618"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/wasserstein
  - method/sinkhorn
  - method/entropic-ot
---

# Progressive Entropic Optimal Transport Solvers

Kassraie, Pooladian, Klein, Thornton, Niles-Weed & Cuturi, *NeurIPS 2024*. **ProgOT**: a
family of entropic OT solvers that uses Sinkhorn as a *subroutine* along a McCann-type path,
estimating both Kantorovich couplings and out-of-sample Monge maps without a neural net.

## Summary

Entropic OT (EOT) is the default large-scale solver for both the Kantorovich coupling and the
Monge map (via the entropic map \(T_\varepsilon = \mathrm{Id} - \nabla h^* \circ \nabla \hat f_\varepsilon\)).
Its practical bottleneck is \(\varepsilon\): too large yields biased maps and blurry couplings; too small
is slow and unstable. ProgOT *divides* the displacement into \(K\) easier matching problems along
an estimated McCann interpolant, *conquering* each with Sinkhorn under scheduled
\((\varepsilon_k, \alpha_k, \tau_k)\). Later steps can correct earlier bias, so the solver is less sensitive
to the initial \(\varepsilon\). The composed progressive map is statistically consistent for \(W_2\);
empirically it is a faster, sturdier alternative to vanilla Sinkhorn and outperforms ICNN / Monge-gap
neural map estimators on sci-Plex single-cell data. Shipped in OTT-JAX.

## Key claims / results

- **Self-correcting EOT.** Composing entropic maps along a McCann-type path recovers both a
  coupling (last-step Sinkhorn plan between the pushed source and the target) and a map
  \(T^{(K)}_{\mathrm{Prog}} = E^{(K)} \circ S^{(K-1)} \circ \cdots \circ S^{(0)}\) that generalizes to test points.
- **Consistency (Thm. 3).** Under compactness, bounded densities, and a well-conditioned Brenier
  map, with \(\varepsilon_k \asymp n^{-1/(2d)}\) and \(\alpha_k \asymp n^{-1/d}\),
  \(\mathbb{E}\|T^{(K)}_{\mathrm{Prog}} - T_0\|_{L^2(\mu)}^2 \lesssim_{\log n,\,K} n^{-1/d}\). The rate is
  slower than the one-shot entropic map of Pooladian & Niles-Weed (2021), but \(K \ll n\) in practice.
- **Stability (Prop. 4).** Entropic maps from nearby sources to a fixed target satisfy
  \(\|T_\varepsilon - T'_\varepsilon\|_{L^2(\mu)}^2 \le 3R^2 \varepsilon^{-1} W_2^2(\mu,\mu')\).
- **Map estimation (sci-Plex, Table 1).** Ranked 1st vs EOT, debiased EOT, Monge-gap nets, and
  ICNNs on Sinkhorn-divergence alignment of control → drug-treated cells (\(d_{\mathrm{PCA}} \in \{16,64,256\}\);
  e.g. Belinostat \(d=256\): ProgOT \(20.8\pm 0.2\) vs EOT \(22.8\), ICNN \(42\)). Same ranking on
  Korotin GMM maps (\(d=128,256\)).
- **Couplings (4i protein imaging).** At matched marginal feasibility \(\tau=10^{-3}\), ProgOT
  returns couplings of comparable (often better) cost and entropy using a fraction of total
  Sinkhorn iterations vs a \(\varepsilon\)-grid of vanilla Sinkhorn.
- **Scale.** Identity-assignment deblurring of CIFAR-10 (\(n \approx 5\cdot 10^4\)) on 8×A100 via
  sharded OTT-JAX; storing \(C\) or \(P\) would be ~30 GB.
- **Limitation.** The proven rate is not faster than one-shot EOT; \(\alpha_k\) schedule has little
  empirical effect (they default to constant speed); \(\varepsilon\)-scheduler (Alg. 4) is tuned for
  *maps*, not couplings.

## Methodology

- Start from \(\hat\mu^{(0)}=\hat\mu\). At step \(k\), run Sinkhorn between \((\hat\mu^{(k)}_\varepsilon,\hat\nu)\)
  with \(\varepsilon_k\), form the entropic map \(E^{(k)}\), take a McCann-type step
  \(S^{(k)}=(1-\alpha_k)\mathrm{Id}+\alpha_k E^{(k)}\), and set \(\hat\mu^{(k+1)}_\varepsilon = S^{(k)}\#\hat\mu^{(k)}_\varepsilon\).
  Last \(\alpha_K=1\). Duals are warm-started by shrinking the previous potentials.
- \(\varepsilon\)-scheduler: \(\varepsilon_0\) from the mean source–target cost (OTT-JAX default);
  \(\varepsilon_K\) chosen so the last map on the *target* is closest to identity on a hold-out;
  interpolate in interpolation-time \(t_k\). Threshold \(\tau_k\) is loosened early and tightened
  at the end so the returned coupling meets a prescribed marginal residual.
- Default map runs: \(K=16\), constant-speed \(\alpha_k\), squared-Euclidean cost; coupling runs
  use \(K\in\{2,4,8\}\) with per-step \(\varepsilon_k\) at a fraction of the current mean cost.

## Related

- extends [[2013-cuturi-sinkhorn-distances]] — Sinkhorn is the inner solver; ProgOT schedules it along a path instead of one-shot EOT
- extends [[2019-peyre-computational-optimal-transport]] — computational EOT, now with a dynamic/McCann discretization of the static problem
- applies [[entropic-regularization-sinkhorn]] — progressive, scheduled use of entropic maps and Sinkhorn duals
- applies [[monge-kantorovich-formulations]] — same solver returns a Kantorovich coupling *and* a composed Monge-map estimator
- contrasts [[neural-optimal-transport]] — non-neural map estimator that beats ICNN / Monge-gap nets on sci-Plex
- benchmarks [[2023-bunne-cellot-neural-ot]] — 4i perturbation data from CellOT; ICNN dual maps are a baseline ProgOT outperforms
- [[Sources MOC]]
- [[Optimal Transport MOC]]
