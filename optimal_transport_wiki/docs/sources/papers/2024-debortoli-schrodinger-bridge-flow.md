---
title: "Schrödinger Bridge Flow for Unpaired Data Translation"
type: source
status: done
date: 2026-08-08
source_kind: paper
tier: A
venue: "NeurIPS 2024"
year: 2024
authors: ["De Bortoli", "Korshunova", "Mnih", "Doucet"]
approx_citations: 25
doi: "10.48550/arXiv.2409.09347"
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

# Schrödinger Bridge Flow for Unpaired Data Translation

De Bortoli, Korshunova, Mnih & Doucet (Google DeepMind), *NeurIPS 2024* (spotlight).
**Online / α-IMF** for Schrödinger bridges — α-DSBM finetunes a single bridge-matching network
without caching samples or alternating full DSBM outer loops. Tier A (NeurIPS spotlight + DeepMind);
OpenAlex/Crossref undercount cites (~0–3) — ~25 approx early citations for a late-2024 spotlight.

## Summary

Unpaired translation wants a coupling close to (entropic) OT, but high-d Sinkhorn and minibatch-OT
are costly or biased, while iterative SB solvers (IMF / DSBM) retrain full DDM-style models and
cache trajectories between outer steps. This paper defines a **Schrödinger Bridge Flow** on path
measures whose only stationary point is the SB, then discretises it as **α-IMF**: a convex
combination of the current reciprocal measure with a Markov–reciprocal projection step. For
\(\alpha=1\) one recovers classical IMF; for \(\alpha\in(0,1)\) the update is an **online** gradient
step on the bridge-matching loss (**α-DSBM**). Bidirectional training (optionally one network
conditioned on direction) avoids error accumulation; EMNIST↔MNIST and AFHQ Wild↔Cat show
competitive FID / alignment vs iterative DSBM with fewer hyperparameters.

## Key claims / results

- SB Flow ODE \(\partial_s\hat{\mathbb{P}}^{s}=\mathrm{proj}_{\mathcal{R}}(\mathrm{proj}_{\mathcal{M}}(\hat{\mathbb{P}}^{s}))-\hat{\mathbb{P}}^{s}\)
  has the SB as its unique fixed point; Euler discretisation yields α-IMF
  \(\hat{\mathbb{P}}^{n+1}=(1-\alpha)\hat{\mathbb{P}}^{n}+\alpha\,\mathrm{proj}_{\mathcal{R}}(\mathrm{proj}_{\mathcal{M}}(\hat{\mathbb{P}}^{n}))\).
- Thm. 3.1: for every \(\alpha\in(0,1]\), α-IMF converges to the SB (mild assumptions); \(\alpha=1\) is IMF.
- Prop. 3.2: non-parametric functional gradient steps on the bridge-matching loss realise α-IMF;
  parametric α-DSBM replaces full \(\arg\min\) Markovian projections by one SGD step (stop-grad on
  the sampling model).
- Bidirectional α-DSBM (fwd/bwd drifts; optionally a single \(s\)-conditioned net) matches the same
  α-IMF sequence and, in a Gaussian analysis, does not accumulate approximation error the way
  unidirectional online updates do.
- EMNIST→MNIST (\(\varepsilon=1\)): online finetuning FID \(\approx 4.3\)–\(4.4\) vs iterative DSBM
  \(5.25\pm0.15\) and prior DSBM* \(10.59\); AFHQ-64 Wild→Cat competitive FID/LPIPS; AFHQ-256
  qualitative Cat↔Wild transfers.
- Limitations: still **not sampling-free** (finetuning samples from the current model); \(\varepsilon\)
  trades visual quality vs alignment; FID on MNIST / small AFHQ test sets is a weak metric.

## Methodology

- Reference \(\mathbb{Q}\): scaled Brownian motion; reciprocal class \(\mathcal{R}(\mathbb{Q})\) = Brownian-bridge
  mixtures; Markov projection = bridge-matching regression for the Doob drift.
- Pretrain bidirectional bridge matching on independent coupling \(\pi_0\otimes\pi_1\); finetune by
  sampling endpoint pairs from the current fwd/bwd SDEs, resampling bridges via
  \(\mathrm{Interp}_{t}\), and taking Adam steps on the half-batch fwd/bwd MSE losses (Alg. 1).
- EMA on parameters; at test time sample with EMA drifts. Direction conditioning reuses time-embedding
  machinery so one U-Net / MLP serves both orientations.

## Related

- introduces [[neural-optimal-transport]] — online α-DSBM neural SB solver (DeepMind spotlight)
- extends [[entropic-regularization-sinkhorn]] — dynamic EOT / SB path measures beyond static Sinkhorn
- applies [[monge-kantorovich-formulations]] — recovers the entropic Kantorovich coupling as the SB endpoint plan
- background-for [[wasserstein-distance]] — quadratic-cost EOT; \(\varepsilon\to 0\) approaches dynamic OT
- introduces [[schrodinger-bridge]] — SB Flow / α-IMF fixed-point characterisation (grey until Shi PR merges)
- extends [[2023-shi-diffusion-schrodinger-bridge-matching]] — online α-DSBM vs cached iterative IMF / DSBM (grey until PR #9 merges)
- benchmarks [[2023-korotin-neural-optimal-transport]] — sibling neural transport line; α-DSBM targets dynamic EOT paths vs NOT's strong/weak (non-entropic) plans
- [[Sources MOC]]
- [[Optimal Transport MOC]]
