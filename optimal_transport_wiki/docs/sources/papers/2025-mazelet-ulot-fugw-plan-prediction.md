---
title: "Unsupervised Learning for Optimal Transport plan prediction between unbalanced graphs"
type: source
status: done
date: 2026-08-23
source_kind: paper
tier: A
venue: "NeurIPS 2025"
year: 2025
authors: ["Mazelet", "Flamary", "Thirion"]
approx_citations: 3
doi: "10.52202/085713-3146"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/gromov-wasserstein
  - topic/unbalanced-ot
  - topic/neural-ot
  - method/neural-ot
  - method/gromov-wasserstein
---

# Unsupervised Learning for Optimal Transport plan prediction between unbalanced graphs

Mazelet, Flamary & Thirion, *NeurIPS 2025*. **ULOT** amortizes **fused unbalanced Gromov–Wasserstein
(FUGW)** plans between graphs: one GNN + cross-attention network, conditioned on the FUGW
hyperparameters, trained by the FUGW loss itself.

## Summary

Quadratic graph OT (GW / FGW / FUGW) is a non-convex QAP-style problem. Classical block-coordinate
solvers linearize at each step and pay \(O(n_1 n_2^2 + n_1^2 n_2)\) per iteration, which is
painful when many pairs must be solved or when \((\alpha,\rho)\) need validation. ULOT learns a
single network \(P_\theta^{\rho,\alpha}(G_1,G_2)\) that **predicts** a FUGW coupling in
\(O(n_1 n_2)\) time. Training is unsupervised amortized optimization: sample graph pairs and
hyperparameters, minimize expected FUGW loss — no precomputed plans. On SBM graphs and
parcellated IBC fMRI surfaces (\(\sim 1000\) nodes), predicted plans match solver loss (Pearson
\(0.99\) vs IBPP) up to two orders of magnitude faster, warm-start classical solvers, and stay
differentiable in both the graphs and \((\alpha,\rho)\).

## Key claims / results

- FUGW combines a Wasserstein feature term \((1-\alpha)\), a GW geometry term \(\alpha\), and
  KL penalties \(\rho\) on the plan's marginals (Thual et al. 2022); ULOT predicts \(P\) for
  any \((\alpha,\rho)\) in one forward pass.
- Architecture: \(N\) layers of per-graph GCN (**self**) plus cosine-attention cross-graph
  updates; \(\rho\) is concatenated raw, \(\alpha\) is Fourier-encoded. Final layer predicts
  per-node mass scales \(v_k=\sigma(\cdot)\) and assembles
  \(P=\tfrac12(n_1^{-1}S_1\mathrm{diag}(v_1)+n_2^{-1}\mathrm{diag}(v_2)S_2)\).
- Hyperparameter sampling at train time: \(\rho\sim\mathrm{LogUnif}[10^{-7},1]\),
  \(\alpha\sim\mathrm{Beta}(0.5,0.5)\). Continuity in \(\alpha\) avoids the class-permutation
  local min that a cold solver hits at \(\alpha=1\) on noisy SBMs.
- IBC (Ward-parcellated 1000-node brains): ULOT loss tracks IBPP (Pearson \(0.99\)); up to
  \(\sim 100\times\) faster than MM / IBPP / L-BFGS-B and \(\sim 10\times\) faster than
  entropic Sinkhorn-FUGW at lower error. ULOT warm-start cuts IBPP iterations.
- Differentiable plans enable (i) gradient descent on \((\alpha,\rho)\) for label-propagation
  accuracy, (ii) graph morphing by backprop through \(L^{\alpha,\rho}(G,G^\star,P_\theta)\),
  (iii) using total plan mass \(m(P)\in[0,1]\) as an \(O(n^2)\) graph similarity.
- Limits: residual plan error vs a fully converged solver; GPU memory caps experiments at
  \(n\le 10^4\) (cross-attention); training still evaluates the cubic FUGW loss each epoch.

## Methodology

- Graphs \(G_k=(F_k,D_k,\omega_k)\) with node features, connectivity / shortest-path \(D_k\),
  and uniform weights. FUGW loss as in Thual et al.; compared inner solvers MM, IBPP,
  L-BFGS-B, and Sinkhorn-on-linearized-FUGW (POT).
- SBM: 50k training pairs, 30–60 nodes, three cluster types \((1,2)\), \((2,3)\), \((1,2,3)\);
  3-D one-hot features + Gaussian noise. IBC: 12 subjects, Ward parcellation to 1000 nodes,
  10 random-task augmentations / subject, 14.4k pairs, 60/20/20 split.
- Adam; \(N=5\) (SBM) / \(3\) (IBC) embedding layers; attention temperature \(a\in\{3,5\}\).
  Code: https://github.com/smazelet/ULOT.

## Related

- applies [[gromov-wasserstein-distance]] — FUGW's quadratic term is relational GW on graph geometries
- applies [[balanced-vs-unbalanced-ot]] — KL marginal penalties plus predicted node scales \(v_k\)
- applies [[neural-optimal-transport]] — one network predicts couplings for new graph pairs
- applies [[amortized-ot]] — unsupervised amortized FUGW plans (grey until the UNOT note lands)
- extends [[2018-alvarez-melis-gromov-wasserstein-alignment]] — from iterative GW alignment to amortized FUGW plans on labeled / unbalanced graphs
- extends [[2018-chizat-unbalanced-ot-formulations]] — uses KL-relaxed marginals inside FUGW
- contrasts [[2023-korotin-neural-optimal-transport]] — per-pair maximin maps vs one amortized FUGW predictor
- [[Sources MOC]]
- [[Optimal Transport MOC]]
