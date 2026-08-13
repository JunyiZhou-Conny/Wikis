---
title: "GENOT: Entropic (Gromov) Wasserstein Flow Matching with Applications to Single-Cell Genomics"
type: source
status: done
date: 2026-08-13
source_kind: paper
tier: A
venue: "NeurIPS 2024"
year: 2024
authors: ["Klein", "Uscidda", "Theis", "Cuturi"]
approx_citations: 30
doi: "10.52202/079017-3301"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - field/biology
  - topic/neural-ot
  - topic/gromov-wasserstein
  - topic/unbalanced-ot
  - method/neural-ot
  - method/flow-matching
  - method/gromov-wasserstein
---

# GENOT: Entropic (Gromov) Wasserstein Flow Matching with Applications to Single-Cell Genomics

Klein, Uscidda, Theis & Cuturi, *NeurIPS 2024*. A unified **neural entropic OT** solver that
learns **conditional** stochastic plans via flow matching — covering linear, Gromov–Wasserstein,
fused, and unbalanced settings for single-cell genomics.

## Summary

Discrete OT is standard for single-cell trajectory inference, perturbation response, and
cross-modality alignment, but does not scale, extrapolate, or preserve privacy on atlas-sized
data. Existing neural OT solvers mostly recover **deterministic Monge maps** under
squared-Euclidean cost in a shared space — missing stochasticity, flexible costs, mass variation,
and maps across incomparable spaces. **GENOT** (Generative Entropic Neural Optimal Transport)
estimates a discrete (fused / unbalanced) entropic coupling on mini-batches, then trains a
**conditional flow-matching** vector field \(v_{t,\theta}(\cdot\mid x)\) that pushes noise to each
conditional \(\pi_\varepsilon^\star(\cdot\mid x)\). The same algorithm switches among linear
(GENOT-L), quadratic/GW (GENOT-Q), fused (GENOT-F), and unbalanced (U-GENOT) modes by swapping
the discrete solver and optionally regressing neural re-weightings \(\eta_\theta,\xi_\theta\).

## Key claims / results

- **Conditional FM preserves arbitrary couplings:** unlike OT-CFM / bridge matching (which target
  straight or \(\ell_2^2\) Schrödinger bridges), GENOT learns each conditional independently, so
  mini-batch linear *or* quadratic EOT plans for *any* evaluable cost are recovered in the flow.
- **U-GENOT re-balances unbalanced EOT:** an unbalanced coupling solves a balanced EOT between
  re-weighted marginals \(\tilde\mu=\eta\cdot\mu\), \(\tilde\nu=\xi\cdot\nu\); discrete marginal
  weights consistently estimate \(\eta,\xi\) (Prop. 3.1–3.2).
- **First neural fused GW solver:** GENOT-F / U-GENOT-F parameterize entropic (unbalanced) FGW
  couplings, sampling structural modalities and shared features jointly.
- On the Gushchin et al. continuous EOT benchmark, GENOT-L outperforms specialized linear EOT
  baselines while remaining cost-/balance-/geometry-flexible.
- Single-cell: geodesic manifold costs improve pancreas trajectory fidelity vs \(\ell_2^2\);
  conditional samples yield biologically calibrated uncertainty; U-GENOT-L improves drug-response
  accuracy under cell-type imbalance; GENOT-Q/F beat discrete GW+regression on ATAC→RNA
  translation (FOSCTTM + Sinkhorn divergence), with fused features stabilizing GW non-uniqueness.

## Methodology

1. Draw mini-batches from \(\mu,\nu\); run a discrete Sinkhorn / GW / FGW / unbalanced solver to
   get \(P_{\varepsilon,\tau}\).
2. Sample pairs \((X_i,Y_j)\sim P_{\varepsilon,\tau}\) and noise \(Z\sim\rho=\mathcal N(0,I)\);
   train conditional FM loss
   \(\mathbb E\|v_{t,\theta}([Z,Y]_t\mid X)-(Y-Z)\|^2\).
3. For U-GENOT, add MSE regression of \(\eta_\theta,\xi_\theta\) onto rescaled discrete marginal
   weights.
4. At inference, push noise through \(\phi_1(\cdot\mid x)\) to sample \(\pi_\theta(\cdot\mid x)\),
   or take the conditional mean for a deterministic map; optional instantaneous change-of-variables
   for conditional densities.

## Related

- extends [[neural-optimal-transport]] — conditional FM parameterization of entropic plans (any cost; linear/GW/fused)
- applies [[gromov-wasserstein-distance]] — first flexible neural solver for (fused / unbalanced) entropic GW
- applies [[balanced-vs-unbalanced-ot]] — U-GENOT re-balances UOT via learned mass re-weightings
- applies [[entropic-regularization-sinkhorn]] — discrete Sinkhorn / GW–Sinkhorn couplings as FM training targets
- extends [[2023-bunne-cellot-neural-ot]] — stochastic entropic plans + GW/fused/unbalanced vs CellOT's balanced ICNN Monge maps on single-cell perturbations
- extends [[2018-alvarez-melis-gromov-wasserstein-alignment]] — lifts discrete GW alignment to a neural out-of-sample entropic plan
- benchmarks [[2023-korotin-neural-optimal-transport]] — sibling neural plan learner; GENOT targets EOT conditionals via FM rather than weak-OT maximin maps
- extends [[2019-yang-scalable-unbalanced-ot-gans]] — unbalanced neural transport with explicit re-weightings in both linear and quadratic regimes
- applies [[2023-lipman-flow-matching]] — conditional FM backbone (grey until PR merges)
- contrasts [[2024-tong-ot-cfm-minibatch]] — OT-CFM bridges source→target under minibatch OT; GENOT maps noise→EOT conditionals for arbitrary costs/GW (grey until PR merges)
- [[Sources MOC]]
- [[Optimal Transport MOC]]
