---
title: "Light Schrödinger Bridge"
type: source
status: done
date: 2026-07-30
source_kind: paper
tier: A
venue: "ICLR 2024"
year: 2024
authors: ["Korotin", "Gushchin", "Burnaev"]
approx_citations: 34
doi: "10.48550/arXiv.2310.01174"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/neural-ot
  - topic/wasserstein
  - method/neural-ot
  - method/entropic-ot
---

# Light Schrödinger Bridge

Korotin, Gushchin & Burnaev, *ICLR 2024*. A **lightweight, simulation-free** continuous
Schrödinger Bridge / entropic-OT solver — the Sinkhorn-like baseline for moderate-dimensional
SB that avoids heavy neural maximin / IPF training.

## Summary

Most continuous SB solvers (DiffSB, ENOT, DSBM, energy-guided EOT) train large neural nets with
minimax or iterative fitting and often simulate full trajectories or run MCMC. LightSB instead
parameterizes the **adjusted Schrödinger potential** as an unnormalized **Gaussian mixture**,
so the entropic plan's conditionals and normalizers are closed-form. Minimizing
\(\mathrm{KL}(\pi^*\|\pi_\theta)\) collapses to a simple non-minimax objective estimable from
unpaired samples of \(p_0,p_1\) — no process simulation at train time. The learned plan lifts to
an SB process with closed-form drift (Brownian bridge between endpoints). The authors prove
Gaussian mixtures universally approximate SBs on compact supports and give parametric-rate
generalization bounds, then show minutes-on-CPU recovery on EOT benchmarks, single-cell MSCI,
and ALAE-latent FFHQ attribute translation.

## Key claims / results

- Proposition 3.1: for plan parameterization \(\pi_\theta(x_1|x_0)\propto\exp(\langle x_0,x_1\rangle/\varepsilon)\,v_\theta(x_1)\),
  \(\mathrm{KL}(\pi^*\|\pi_\theta)=L(\theta)-L^*\) with
  \(L(\theta)=\mathbb{E}_{p_0}[\log c_\theta]-\mathbb{E}_{p_1}[\log v_\theta]\) — Monte-Carlo
  feasible without knowing \(\pi^*\).
- Proposition 3.2: Gaussian-mixture \(v_\theta=\sum_k\alpha_k\mathcal{N}(\cdot|r_k,\varepsilon S_k)\)
  yields closed-form mixture conditionals \(\pi_\theta(\cdot|x_0)\) and normalizer \(c_\theta(x_0)\).
- Proposition 3.3: inserting Brownian bridges into \(\pi_\theta\) gives SB process \(T_\theta\) with
  closed-form drift \(g_\theta\); \(\mathrm{KL}(T^*\|T_\theta)=\mathrm{KL}(\pi^*\|\pi_\theta)\).
- Theorem 3.4: mixtures with scalar covariances universally approximate SBs when \(p_0,p_1\) are
  compactly supported (first UA result of this kind for SBs).
- Theorem A.1: statistical error of the empirical risk minimizer decays at the usual parametric
  rate in sample sizes \(N,M\).
- Table 1: uniquely combines non-minimax, non-iterative, simulation-free train, closed-form drift
  *and* conditional density, simulation-free inference, UA, and small-\(\varepsilon\) stability.
- EOT/SB benchmark (Gushchin et al. 2023b): best \(\mathrm{cBW}_2^2\)-UVP vs prior solvers across
  dims / \(\varepsilon\) (inductive bias matches the benchmark's GMM potentials).
- MSCI single-cell (PCA dims 50/100/1000): energy distance competitive with Sinkhorn / Langevin
  EOT / ENOT / IPF, but ~1–2 min on 4 CPU cores vs GPU minutes.
- ALAE FFHQ \(1024\times1024\) latent (\(D=512\)): unpaired male↔female / child↔adult translation
  in <1 minute on CPU.
- Limitation: GMM capacity suits moderate-dimensional / latent SB; not meant as a pixel-space
  generative model (analogous to classical GMMs vs image synthesis).

## Methodology

- Parameterize adjusted Schrödinger potential \(v_\theta\) as a diagonal (or scalar) Gaussian
  mixture; optimize empirical \(L(\theta)\) by minibatch SGD / Adam.
- Train: unpaired samples \(\{x_0^n\}\sim p_0\), \(\{x_1^m\}\sim p_1\); no SDE unrolling, no MCMC.
- Inference (static): sample \(x_1\sim\pi_\theta(\cdot|x_0)\) from the closed-form GMM conditional.
- Inference (dynamic): either Euler–Maruyama with closed-form \(g_\theta\), or sample endpoint then
  refine the Brownian bridge (arbitrarily fine, no drift needed).
- Cost / prior: Wiener prior with volatility \(\varepsilon\) ≡ quadratic-cost EOT with entropy
  \(\varepsilon\).

## Related

- introduces [[neural-optimal-transport]] — lightweight GMM baseline for continuous SB / EOT plans
- extends [[entropic-regularization-sinkhorn]] — continuous/sample-based EOT where Sinkhorn needs discrete supports
- applies [[monge-kantorovich-formulations]] — recovers the entropic Kantorovich plan (and SB drift) from Schrödinger potentials
- background-for [[wasserstein-distance]] — quadratic-cost EOT / small-\(\varepsilon\) near-deterministic \(W_2\) maps
- introduces [[schrodinger-bridge]] — closed-form GMM potentials as a simple continuous SB solver (grey until Shi PR merges)
- extends [[2023-korotin-neural-optimal-transport]] — same Skoltech neural-OT line; LightSB targets entropic/SB via GMM potentials vs maximin strong/weak (non-entropic) plans
- extends [[2023-gushchin-entropic-neural-ot]] — light non-minimax GMM baseline vs ENOT's neural SB saddle / drift SDE (grey until PR #34 merges)
- extends [[2024-mokrov-energy-guided-entropic-ot]] — same KL / energy view of EOT; GMM closed-form \(c_\theta\) removes MCMC (grey until PR #38 merges)
- benchmarks [[2013-cuturi-sinkhorn-distances]] — discrete EOT baseline on MSCI; LightSB is the continuous out-of-sample analogue
- [[Sources MOC]]
- [[Optimal Transport MOC]]
