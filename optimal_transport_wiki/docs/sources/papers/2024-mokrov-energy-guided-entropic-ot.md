---
title: "Energy-guided Entropic Neural Optimal Transport"
type: source
status: done
date: 2026-07-27
source_kind: paper
tier: A
venue: "ICLR 2024"
year: 2024
authors: ["Mokrov", "Korotin", "Kolesov", "Gushchin", "Burnaev"]
approx_citations: 31
doi: "10.48550/arXiv.2304.06094"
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

# Energy-guided Entropic Neural Optimal Transport

Mokrov, Korotin, Kolesov, Gushchin & Burnaev, *ICLR 2024*. Bridges **energy-based models**
and continuous **entropic OT**: train a single dual potential so Langevin sampling recovers
EOT conditional plans — an EBM alternative to SB / dual-potential EOT solvers.

## Summary

Most continuous EOT solvers either maximize a KL-dual over two potentials (Seguy / Daniels) or
lift EOT to a **Schrödinger Bridge** with learnable drifts (DiffSB, ENOT). This paper starts from
the **conditional** entropic formulation
\(C_{\mathrm{EOT}}(x,\mu)=\int c\,d\mu-\varepsilon H(\mu)\) as a weak OT cost, then shows the weak
\(C\)-transform minimizer is an energy density
\(\mu_x^f(y)\propto\exp\big((f(y)-c(x,y))/\varepsilon\big)\). Maximizing the resulting weak dual
\(F^w(f)\) has the same gradient shape as standard EBM training, so one potential \(f_\theta\) plus
ULA yields conditional EOT plans. They prove KL plan-error bounds (duality gap ≡ conditional KL)
and finite-sample Rademacher guarantees, then demonstrate 2D / Gaussian EOT recovery and
StyleGAN-latent AFHQ \(512\times512\) unpaired I2I without a source encoder.

## Key claims / results

- Theorem 1: for fixed dual \(f\), the weak \(C_{\mathrm{EOT}}\)-transform has unique Gibbs
  minimizer \(\mu_x^f\) with energy \((c(x,\cdot)-f)/\varepsilon\); closed form
  \(f^{C}=-\varepsilon\log Z(f,x)\).
- Theorem 2: duality gap equals plan error —
  \(F^{w,*}-F^w(f)=\varepsilon\,\mathrm{KL}(\pi^*\|\pi^f)\).
- Theorem 3: \(\nabla_\theta L(\theta)\) matches the EBM contrastive gradient with fake samples
  from \(\mu_x^{f_\theta}\) (Langevin) and real samples from \(\mathbb{Q}\).
- Theorem 4: expected \(\mathrm{KL}(\pi^*\|\pi^{\hat f})\) bounded by estimation
  (Rademacher of \(\mathcal{F},\mathcal{F}^{C}\)) + approximation error of the dual class.
- Vs Daniels et al. (score-based dual): single potential, no \(\exp(1/\varepsilon)\) blow-up, works
  at small \(\varepsilon\) by tuning ULA; no separate score model of \(\mathbb{Q}\).
- Gaussian→Gaussian (\(D\le128\)): \(\mathrm{B}\mathcal{W}_2^2\)-UVP competitive with ENOT /
  DiffSB / FB-SDE baselines across \(\varepsilon\in\{0.1,1,10\}\).
- AFHQ Cat/Wild→Dog in StyleGAN2-ADA latent space (\(c=\tfrac12\|x-G(z)\|^2\)): FID 56.6 / 65.8,
  comparable to StarGANv2 / EGSDE; trains one MLP on latents, no data2latent encoder.
- Limitation: MCMC cost at train and test (same bottleneck as basic EBMs).

## Methodology

- Cast conditional EOT (4) as weak OT; optimize weak dual (15) over a neural potential \(f_\theta\).
- Algorithm 1: sample \(x\sim\mathbb{P}\), \(y\sim\mathbb{Q}\); run \(K\) ULA steps on
  \(y\mapsto(f_\theta(y)-c(x,y))/\varepsilon\) to get fake targets; ascend
  \(\widehat L=\mathbb{E}_{\mathbb{Q}}[f_\theta]-\mathbb{E}_{\mu_x^{f}}[f_\theta]\).
- Inference: Langevin from the learned conditional energy (optionally compose with a frozen
  generator \(G\) for pixel-space translation).
- Costs: quadratic \(\tfrac12\|x-y\|_2^2\) on toys; \(\tfrac12\|x-G(z)\|_2^2\) for StyleGAN I2I.

## Related

- introduces [[neural-optimal-transport]] — EBM weak-dual solver for continuous conditional EOT plans
- extends [[entropic-regularization-sinkhorn]] — continuous/sample-based conditional EOT where Sinkhorn needs discrete supports
- applies [[monge-kantorovich-formulations]] — weak Kantorovich dual of conditional entropic cost
- background-for [[wasserstein-distance]] — quadratic-cost EOT / small-\(\varepsilon\) near-deterministic \(W_2\) maps
- extends [[2023-korotin-neural-optimal-transport]] — same Skoltech weak-OT dual line; energy-guided EOT vs maximin strong/weak (non-entropic) plans
- extends [[2023-gushchin-entropic-neural-ot]] — alternative continuous EOT: EBM Langevin dual vs ENOT's SB saddle / drift SDE
- benchmarks [[2013-cuturi-sinkhorn-distances]] — discrete EOT conditional plans as 2D qualitative ground truth
- [[Sources MOC]]
- [[Optimal Transport MOC]]
