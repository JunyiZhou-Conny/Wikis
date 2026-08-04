---
title: "Adversarial Schrödinger Bridge Matching"
type: source
status: done
date: 2026-08-04
source_kind: paper
tier: A
venue: "NeurIPS 2024"
year: 2024
authors: ["Gushchin", "Selikhanovych", "Kholkin", "Burnaev", "Korotin"]
approx_citations: 20
doi: "10.48550/arXiv.2405.14449"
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

# Adversarial Schrödinger Bridge Matching

Gushchin, Selikhanovych, Kholkin, Burnaev & Korotin, *NeurIPS 2024*. **Discrete-time IMF (D-IMF)**
for Schrödinger bridges, implemented adversarially via DD-GAN — few-step inference vs hundred-step
continuous IMF / DSBM. Tier A (NeurIPS); OpenAlex/Crossref undercount cites (~0) — ~20 approx early
citations for a 2024 poster in the Skoltech SB line.

## Summary

Continuous **Iterative Markovian Fitting (IMF)** solves the Schrödinger Bridge (dynamic entropic OT)
by alternating Markovian and reciprocal projections, but inference needs many SDE solver steps.
This paper develops an analogous theory in **discrete time**: a process that is both discrete-Markov
and discrete-reciprocal is the finite-dimensional projection of the SB (Thm. 3.1), and **Discrete-time
IMF (D-IMF)** converges to that SB by alternating discrete projections (Thm. 3.6). Practically,
**ASBM** learns the discrete Markovian projection with a DD-GAN-style adversarial generator over a
handful of transition kernels, so unpaired translation runs in **NFE ≈ 4** instead of ~100.

## Key claims / results

- Thm. 3.1: any discrete process that is both reciprocal (Brownian-bridge mixture) and Markovian,
  with the prescribed endpoint marginals, is the time-grid projection of the continuous SB; its
  endpoint coupling solves static EOT / SB.
- Thm. 3.6: D-IMF (alternate discrete \(\mathrm{proj}_{\mathcal{M}}\) / \(\mathrm{proj}_{\mathcal{R}}\))
  converges in KL to that SB projection — not merely a discretization of continuous IMF.
- Closed-form Gaussian D-IMF updates in any dimension (Thms. 3.7–3.8); empirically exponential KL
  decay, with speed saturating at small \(N\) (e.g. \(N\approx 5\)) and slowing as \(\varepsilon\) grows.
- ASBM: discrete Markovian projection via time-conditioned GAN (DD-GAN backbone with Brownian-bridge
  posteriors); alternate forward/backward projections; init from independent or minibatch-OT coupling.
- CelebA male→female \(128\times 128\): ASBM FID \(16.08\) / \(17.44\) at \(\varepsilon\in\{1,10\}\) with
  **NFE=4** vs DSBM FID \(37.8\) / \(89.19\) with **NFE=100** (same outer-iteration budget).
- Colored-MNIST and SB-benchmark appendices: ASBM matches or beats DSBM at far lower NFE.
- Limitations: inherits adversarial-training pathologies (mitigated by DD-GAN practices); theory
  proves KL convergence without an explicit rate (empirically exponential).

## Methodology

- Fix intermediate times \(0=t_0<\cdots<t_{N+1}=1\); discrete reciprocal class = mixtures of discrete
  Brownian bridges; discrete Markov class = products of one-step kernels.
- Reciprocal projection: keep endpoint coupling, resample intermediates from the Brownian bridge.
- Markovian projection: learn \(\{q_\theta(x_{t_n}|x_{t_{n-1}})\}\) by adversarial matching (non-saturating
  GAN); sample \(x_0\sim p_0\) then chain kernels (NFE \(=N+1\)).
- Outer loop \(K\): forward Markov → reciprocal → reverse Markov → reciprocal (ASBM Alg. 1).
- Image setup: \(N=3\) (\(t=\tfrac14,\tfrac12,\tfrac34\)), \(K=5\), U-Net generator / ResNet discriminator.

## Related

- introduces [[neural-optimal-transport]] — adversarial discrete-Markov SB solver (ASBM / D-IMF)
- extends [[entropic-regularization-sinkhorn]] — continuous/discrete dynamic EOT where Sinkhorn is static
- applies [[monge-kantorovich-formulations]] — recovers the entropic Kantorovich coupling as the SB endpoint plan
- background-for [[wasserstein-distance]] — quadratic-cost EOT; \(\varepsilon\) trades fidelity vs diversity
- introduces [[schrodinger-bridge]] — discrete-time IMF fixed-point characterization of the SB (grey until Shi PR merges)
- extends [[2023-shi-diffusion-schrodinger-bridge-matching]] — D-IMF / ASBM vs continuous IMF / DSBM (grey until PR #9 merges)
- extends [[2024-gushchin-light-optimal-schrodinger-bridge-matching]] — few-step adversarial IMF vs one-step LightSB-M matching (grey until PR #47 merges)
- benchmarks [[2023-korotin-neural-optimal-transport]] — sibling Skoltech neural-OT line; ASBM targets entropic SB paths vs NOT's strong/weak (non-entropic) plans
- [[Sources MOC]]
- [[Optimal Transport MOC]]
