---
title: "Estimation of Stochastic Optimal Transport Maps"
type: source
status: done
date: 2026-08-25
source_kind: paper
tier: A
venue: "NeurIPS 2025"
year: 2025
authors: ["Nietert", "Goldfeld"]
approx_citations: 1
doi: "10.52202/085713-0982"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/math
  - domain/literature
  - topic/neural-ot
  - topic/wasserstein
  - method/entropic-ot
---

# Estimation of Stochastic Optimal Transport Maps

Nietert & Goldfeld, *NeurIPS 2025*. Statistical theory for **estimating possibly stochastic OT
maps** when Brenier's theorem does not apply — the finite-sample counterpart to neural solvers
that already learn stochastic plans.

## Summary

Existing map-estimation theory measures \(L^p(\mu)\) distance to a unique Brenier map \(T^\star\),
so it needs quadratic cost, an absolutely continuous source, and extra density/smoothness
assumptions that real applications (manifold source vs. higher-dimensional target; branching
single-cell trajectories) routinely violate. This paper treats Kantorovich solutions as **Markov
kernels** \(\kappa(dy|x)\) and scores any kernel — deterministic or stochastic — by a
**transportation error** \(\mathcal{E}_p(\kappa;\mu,\nu)\): the \(W_p\) cost overhead above the
optimum (optimality gap) plus the \(W_p\) gap of the pushforward from \(\nu\) (feasibility gap).
\(\mathcal{E}_p=0\) iff \(\kappa\) solves the \(W_p(\mu,\nu)\) problem. Under this metric they
give computationally efficient estimators with near-optimal rates, Hölder-kernel refinements via
Wasserstein DRO, and robust bounds under mixed TV+\(W_p\) contamination.

## Key claims / results

- \(\mathcal{E}_p\) does **not** require existence or uniqueness of a Monge map. When a map
  \(T^\star\) does exist, \(\mathcal{E}_p(T;\mu,\nu)\le 2\|T-T^\star\|_{L^p(\mu)}\); the reverse
  comparison can fail arbitrarily (a kernel that splits mass correctly can have large \(L^p\)
  error and tiny \(\mathcal{E}_p\)). For \(p=1\), \(\mathcal{E}_1\) is equivalent (up to
  constants) to Uscidda & Cuturi's Monge-gap objective.
- **Entropic kernel** (empirical EOT coupling, \(\tau\sim n^{-1/(2d\vee 4)}\log n\)): on
  \([0,1]^d\), \(\mathbb{E}[\mathcal{E}_p]=\tilde O(n^{-1/(2pd\vee 4p)})\).
- **Rounding estimator** (quantize the source, solve a near-optimal discrete \(W_p\) problem via
  a single low-accuracy EOT call, lift back): for 1-sub-Gaussian \(\mu,\nu\) (or \(\mu\) with
  only a bounded \(2p\)-th moment under a nonuniform partition),
  \(\mathbb{E}[\mathcal{E}_p]=\tilde O_{p,d}(n^{-1/(d+2p)})\) in time \(O(n^{2+o_d(1)})\). A
  matching-style lower bound of \(\Omega(n^{-1/(d\vee 2p)})\) (point-mass source \(\Rightarrow\)
  \(W_p\) estimation of \(\nu\)) shows the rate is near-optimal; in \(d=1\) they close the gap
  to \(n^{-1/2}\).
- If an optimal kernel is \(W_p\)-Hölder (\(\alpha=1\), Lipschitz), a WDRO estimator reduces
  kernel risk to estimating \(\mu,\nu\) in \(W_p\), giving the minimax rate
  \(O(n^{-1/(d\vee 2p)})\); wavelets recover the faster density-smoothness rates.
- **Robustness:** against TV budget \(\varepsilon\) and \(W_p\) budget \(\rho\), a convolutional
  estimator achieves
  \(\sqrt{d}\,\varepsilon^{1/p}+\sqrt{d}\,\rho^{1/(p+1)}+O_{p,d}(n^{-1/(d+2p)})\). A
  \(\Omega(d^{1/4}\rho^{1/2})\) lower bound shows \(\mathcal{E}_p\) estimation does **not**
  reduce losslessly to robust \(W_p\) estimation.
- Experiments (oscillatory two-slab kernel; discontinuous orthant shift; \(d\in\{3,5,10\}\)):
  \(L^1\) to \(T^\star\) stays large while \(\mathcal{E}_1\) of both a nearest-neighbor map and
  the rounding kernel decays; they recommend \(\mathcal{E}_p\) as an **evaluation** metric and
  the Monge gap as the stabler **training** objective (feasibility gradients of \(\mathcal{E}_p\)
  pull toward the identity).

## Methodology

- Rewrite \(W_p\) over Markov kernels \(\kappa\in\mathcal{K}(\mathcal{X},\mathcal{Y})\) rather
  than couplings; define
  \(\mathcal{E}_p(\kappa;\mu,\nu)=[(\int\|x-y\|^p\,d\kappa_x(y)\,d\mu(x))^{1/p}-W_p(\mu,\nu)]_++W_p(\kappa_\sharp\mu,\nu)\).
- Prove TV / \(W_p\) stability lemmas for \(\mathcal{E}_p\) (perturbations of \(\mu,\nu\);
  composition of kernels). These are the workhorse for every rate.
- Estimators: (i) empirical entropic kernel from dual potentials; (ii) rounding \(r_\mathcal{P}\)
  onto a cubic (or expanding) partition, then a \(\delta\)-optimal kernel on the quantized
  source; (iii) WDRO \(\arg\min_\kappa\sup_{W_p(\mu',\hat\mu)\le\rho}\mathcal{E}_p(\kappa;\mu',\hat\nu)\)
  for Hölder kernels; (iv) Gaussian-convolution kernel for the robust model.
- Synthetic discrete experiments via POT; no large-scale image or single-cell benchmark.

## Related

- applies [[monge-kantorovich-formulations]] — scores Kantorovich kernels when a Monge map may not exist
- background-for [[wasserstein-distance]] — \(\mathcal{E}_p\) is \(W_p\) optimality gap plus \(W_p\) feasibility
- applies [[entropic-regularization-sinkhorn]] — EOT is the computational primitive for the entropic and rounding estimators
- extends [[neural-optimal-transport]] — finite-sample theory for the stochastic maps those solvers learn
- extends [[2023-korotin-neural-optimal-transport]] — theory for the stochastic / weak-OT plans NOT parameterizes; they flag NOT's spurious saddles and give rates instead
- background-for [[2023-bunne-cellot-neural-ot]] — CellOT-style perturbation maps are a motivating case where branching forces stochasticity
- [[Sources MOC]]
- [[Optimal Transport MOC]]
