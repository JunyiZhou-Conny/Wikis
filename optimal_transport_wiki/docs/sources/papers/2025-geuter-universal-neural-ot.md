---
title: "Universal Neural Optimal Transport"
type: source
status: done
date: 2026-08-19
source_kind: paper
tier: A
venue: "ICML 2025"
year: 2025
authors: ["Geuter", "Kornhardt", "Tomasson", "Laschos"]
approx_citations: 8
doi: "10.48550/arXiv.2212.00133"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/neural-ot
  - topic/wasserstein
  - method/neural-ot
  - method/sinkhorn
---

# Universal Neural Optimal Transport

Geuter, Kornhardt, Tomasson & Laschos, *ICML 2025*. **UNOT** — a Fourier Neural Operator that
amortizes entropic OT: one network predicts dual potentials (hence plans and costs) for discrete
measures of *variable resolution*, given a fixed cost. Tier A (ICML); early-cite (~8 Semantic
Scholar; OpenAlex undercounts the arXiv-first record).

## Summary

Most neural OT solvers ([[2023-korotin-neural-optimal-transport]], [[2023-bunne-cellot-neural-ot]])
fit a map or plan for *one* pair of continuous measures. UNOT instead learns a
**discretization-invariant operator** \(S_\phi(\mu,\nu)=g\) that, for a fixed ground cost,
predicts a dual potential of the *entropic* Kantorovich problem between discrete measures of
varying grid size. A residual generator \(G_\theta\) synthesizes training pairs; \(S_\phi\) is
trained against a few warm-started Sinkhorn steps (a **bootstrapping** loss that upper-bounds
error to the true potential). At inference the predicted \(g\) either yields the Gibbs plan
directly or **warm-starts Sinkhorn**, cutting iterations vs the all-ones / Gaussian
initializations. The paper is the method paper for **amortized discrete OT**, complementary to
per-instance neural maps.

## Key claims / results

- **Operator, not instance solver:** FNOs (SFNO on \(S^2\)) map measure pairs to dual potentials
  independently of grid size; informal Prop. 2 says discrete potentials converge uniformly to the
  continuous ones as resolution \(\to\infty\), which justifies the neural-operator architecture.
- **Universal generator + bootstrap loss:** Thm. 3 / Cor. 4 — a Lipschitz residual generator has
  positive density on all nonnegative discrete measures of fixed dimension. Prop. 5 — \(L^2\)
  error to a \(k\)-step Sinkhorn refine of the prediction bounds \(L^2\) error to a true dual
  potential (Hilbert projective metric).
- **Cross-dataset, variable-resolution distances:** models trained only on synthetic generator
  pairs (grids \(10\times10\)–\(64\times64\), \(\varepsilon=0.01\), \(k=5\)) predict \(\mathrm{OT}_\varepsilon\)
  on MNIST / CIFAR / LFW / QuickDraw bears and cross-dataset pairs to a few percent relative
  error, including spherical geodesic cost.
- **Sinkhorn initialization SOTA:** to \(1\%\) relative OT-error under \(\|x-y\|^2\), UNOT needs
  \(\sim 3\)–\(7\) Sinkhorn iterations vs \(16\)–\(80\) (ones) and \(10\)–\(52\) (Gaussian /
  Thornton–Cuturi); JAX wall-clock speedup up to **\(7.4\times\)** (CIFAR), mean \(\sim 3.6\times\)
  on \(28\times28\) and \(\sim 4.4\times\) on \(64\times64\). Beats Meta OT (Amos et al. 2023) on
  every OOD set and nearly matches it on MNIST *without* seeing MNIST.
- **Wasserstein geometry without geodesic training:** Sinkhorn-divergence barycenters (Feydy
  gradients of predicted duals) and McCann interpolations from UNOT plans / barycenters are
  closer to ground truth than GeONet, which *was* trained on MNIST geodesics. Also runs a
  Wasserstein-on-Wasserstein particle flow (distributions over images).
- **Limitations (authors):** poor extrapolation to resolutions well above the training range;
  one model per cost (does not transfer across costs); grid-supported measures.

## Methodology

- Predict one dual \(g=\varepsilon\log v\); recover \(u=\mu\oslash Kv\) and
  \(\Pi=\mathrm{diag}(u)K\mathrm{diag}(v)\), \(K=\exp(-C/\varepsilon)\). Use \(v^0=\exp(g/\varepsilon)\)
  to initialize Sinkhorn.
- Adversarial objective \(\max_\theta\min_\phi\mathbb{E}_z\| \tau_k(G_\theta(z),S_\phi(G_\theta(z)))-S_\phi(G_\theta(z))\|_2^2\):
  generator maximizes bootstrap error, predictor minimizes it. Targets \(\tau_k\) are \(k=5\)
  Sinkhorn steps, zero-sum-shifted for dual non-uniqueness; no backprop through \(\tau_k\).
- \(S_\phi\): FNO \(\sim 26\)M params (AdamW); \(G_\theta\): 5-layer MLP \(\sim 272\)k (Adam) with
  skip, ReLU, \(\delta>0\) floor, random bilinear downsample. \(\sim 200\)M synthetic pairs, \(\sim 35\)h
  on one H100. Separate models for \(\|x-y\|^2\), \(\|x-y\|\) on \([0,1]^2\), and
  \(\arccos\langle x,y\rangle\) on \(S^2\).

## Related

- introduces [[amortized-ot]] — discretization-invariant FNO that predicts entropic duals across measure pairs
- applies [[neural-optimal-transport]] — neural solver, but amortizes *many* discrete OT problems rather than one continuous map
- applies [[entropic-regularization-sinkhorn]] — bootstrap targets and inference warm-start are Sinkhorn scalings
- applies [[wasserstein-distance]] — predicts \(\mathrm{OT}_\varepsilon\) / Sinkhorn-divergence geometry (barycenters, McCann paths)
- applies [[monge-kantorovich-formulations]] — learns the entropic Kantorovich dual; Gibbs kernel recovers the plan
- extends [[2013-cuturi-sinkhorn-distances]] — amortizes Cuturi's scaling algorithm (predict \(g\), then 1–few Sinkhorn steps)
- contrasts [[2023-korotin-neural-optimal-transport]] — sibling neural OT; Korotin fits a stochastic map for one continuous pair, UNOT a universal discrete dual operator
- contrasts [[2023-bunne-cellot-neural-ot]] — CellOT learns one ICNN Monge map per perturbation; UNOT reuses one FNO across datasets and resolutions
- [[Sources MOC]]
- [[Optimal Transport MOC]]
