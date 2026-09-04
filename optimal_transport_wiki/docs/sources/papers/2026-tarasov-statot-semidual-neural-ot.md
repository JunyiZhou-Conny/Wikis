---
title: "A Statistical Learning Perspective on Semi-dual Adversarial Neural Optimal Transport Solvers"
type: source
status: done
date: 2026-09-04
source_kind: paper
tier: A
venue: "ICLR 2026"
year: 2026
authors: ["Tarasov", "Mokrov", "Gazdieva", "Burnaev", "Korotin"]
approx_citations: 0
doi: "10.48550/arXiv.2502.01310"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/neural-ot
  - topic/wasserstein
  - method/neural-ot
---

# A Statistical Learning Perspective on Semi-dual Adversarial Neural Optimal Transport Solvers

Tarasov, Mokrov, Gazdieva, Burnaev & Korotin, *ICLR 2026*. First **statistical
learnability bounds** for the minimax semi-dual quadratic neural-OT solvers used as
continuous generative maps (StatOT).

## Summary

A large family of continuous OT solvers (NOT and relatives) trains a dual potential
\(\varphi\) and a primal map \(T\) jointly on the **semi-dual** quadratic objective, via a
Rockafellar interchange that turns \(\int \varphi^*\,dp\) into \(\max_T \mathcal{L}(\varphi,T)\).
Prior theory for those saddles only controlled duality gaps, not statistical rates of the
recovered map. This paper bounds the expected \(L^2(p)\) gap between the empirical saddle
map \(T^R\) and the true Monge map \(T^*\) by inner/outer **estimation** and
**approximation** errors, then shows the estimation terms are Rademacher complexities of
the network classes and the approximation terms can be driven to any \(\varepsilon>0\) by
choosing ICNN-style strongly convex potentials and ReLU maps. The resulting guarantee is
\(\mathbb{E}\|T^*-T^R\|_{L^2(p)}^2\le\varepsilon+O(N^{-1/2})+O(M^{-1/2})\). Gaussian-mixture
experiments on the Korotin et al. (2021) ground-truth-map benchmark recover a log-log
slope \(\lesssim -1/2\) in sample size.

## Key claims / results

- **Object of study.** Empirical minimax (eq. 8): \(\min_\theta\max_\omega \widehat{\mathcal{L}}(\varphi_\theta,T_\omega)\) from \(N\) source and \(M\) target samples; generalization error is \(\mathbb{E}_{X,Y}\|T^*-T_{\omega^*}\|_{L^2(p)}^2\).
- **Theorem 4.1 (decomposition).** If \(\mathcal{F}\) is a class of \(\beta\)-strongly convex potentials, then
  \(\mathbb{E}\|T^R-T^*\|_{L^2(p)}^2\le\frac{4}{\beta}\bigl(\mathcal{E}^E_{\mathrm{In}}+3\mathcal{E}^A_{\mathrm{In}}+\mathcal{E}^E_{\mathrm{Out}}+\mathcal{E}^A_{\mathrm{Out}}\bigr)\).
  The map gap is controlled by gaps of \(\mathcal{L}\), not by a direct analysis of \(T\).
- **Theorem 4.2.** Total estimation error \(\le 8\mathcal{R}_{p,N}(\mathcal{H})+8\mathcal{R}_{q,M}(\mathcal{F})\), where \(\mathcal{H}=\{x\mapsto\langle x,T(x)\rangle-\varphi(T(x))\}\).
- **Theorems 4.3 / 4.6.** Inner and outer approximation errors can be made \(<\varepsilon\) with Lipschitz \(\beta\)-strongly convex, totally bounded \(\mathcal{F}\) (ICNN + \(\beta\|\,\cdot\,\|^2\), Prop. 4.4) and a finite-width ReLU MLP class for \(T\) (Rem. 4.5).
- **Theorem 4.8 / Corollary 4.9.** Combining the above: for any \(\varepsilon>0\) there exist such network classes with
  \(\mathbb{E}\|T^*-T^R\|_{L^2(p)}^2\le\varepsilon+\frac{32}{\beta}(\mathcal{R}_{p,N}(\mathcal{H})+\mathcal{R}_{q,M}(\mathcal{F}))\), hence \(O(N^{-1/2})+O(M^{-1/2})\) rates.
- **Experiments.** On the Korotin et al. (2021b) GMM benchmark (\(D=2,4\); ICNN potential, ReLU MLP map), log error vs. \(\log(N,M)\) is roughly linear with slope \(\lesssim -0.5\); widening hidden layers of \(\varphi\) and \(T\) shrinks the approximation error toward zero when \(\varphi\) matches the benchmark ICNN.
- **Limitations (authors).** Quadratic cost only; \(\beta\)-strong convexity of \(\varphi^*\); no lower bounds; no architecture-selection guidance; optimization error of practical SGD saddles is outside the analysis.

## Methodology

- Start from Monge \(\mathbb{W}_2\) (cost \(\tfrac12\|x-y\|^2\), unique map \(T^*\)) and the Kantorovich semi-dual; for quadratic cost the \(c\)-transform reduces to a convex potential \(\varphi^*\) with \(T^*=\nabla\varphi^*\).
- Apply the interchange theorem to rewrite \(\int\varphi^*\,dp\) as \(\max_T\int[\langle x,T(x)\rangle-\varphi(T(x))]\,dp\), yielding the saddle \(\min_\varphi\max_T\mathcal{L}(\varphi,T)\) used by minimax neural OT.
- Replace \((p,q)\) by empirical measures and restrict \((\varphi,T)\) to neural classes; bound \(\|T^R-T^*\|_{L^2}\) via \(\beta\)-strong concavity of \(y\mapsto\langle x,y\rangle-\varphi(y)\) (duality-gap argument in the style of Makkuva et al. 2020, but \(T\) need not be a gradient).
- Control population-vs-empirical \(\mathcal{L}\) gaps by representativeness / Rademacher complexity; construct approximating ICNN and ReLU classes so approximation terms vanish.
- Illustrate rates on a synthetic GMM pair with a known ICNN ground-truth map; vary sample size (estimation) and hidden width (approximation) separately.

## Related

- extends [[2023-korotin-neural-optimal-transport]] — statistical rates for the minimax semi-dual / maximin neural-OT saddles that paper introduced as a solver
- applies [[neural-optimal-transport]] — learnability of parameterized dual potentials + primal maps from finite samples
- applies [[monge-kantorovich-formulations]] — quadratic semi-dual, \(c\)-transform, and recovery of the Monge map as \(\nabla\varphi^*\)
- background-for [[wasserstein-distance]] — analysis is for \(\mathbb{W}_2\) / quadratic cost only
- [[Sources MOC]]
- [[Optimal Transport MOC]]
