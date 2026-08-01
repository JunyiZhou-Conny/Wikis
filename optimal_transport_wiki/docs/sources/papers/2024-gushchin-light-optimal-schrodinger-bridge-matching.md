---
title: "Light and Optimal Schrödinger Bridge Matching"
type: source
status: done
date: 2026-08-01
source_kind: paper
tier: A
venue: "ICML 2024"
year: 2024
authors: ["Gushchin", "Kholkin", "Burnaev", "Korotin"]
approx_citations: 48
doi: "10.48550/arXiv.2402.03207"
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

# Light and Optimal Schrödinger Bridge Matching

Gushchin, Kholkin, Burnaev & Korotin, *ICML 2024*. **Optimal Schrödinger bridge matching** —
one bridge-matching projection onto the set of SBs recovers the Schrödinger Bridge for *any*
input plan, implemented as the LightSB-M GMM solver.

## Summary

Matching-based SB solvers either approximate the EOT plan heuristically (minibatch OT / OT-CFM)
or iterate Markovian ↔ reciprocal projections (DSBM / IMF), accumulating neural approximation
error. This paper defines an **optimal projection** \(\mathrm{proj}_{\mathcal{S}}\) onto the set
of Schrödinger Bridges and proves that projecting *any* reciprocal process \(T_\pi\)
(\(\pi\in\Pi(p_0,p_1)\)) yields the true SB between \(p_0\) and \(p_1\) in a **single** step.
The KL objective reduces to a bridge-matching regression of the SB drift against Brownian-bridge
targets, and is equivalent to the LightSB / energy-guided EOT KL objective. Instantiating the
adjusted Schrödinger potential as a **Gaussian mixture** (LightSB parameterization) gives
**LightSB-M**: closed-form drifts, CPU-minute training, and plan-independent recovery of the SB.

## Key claims / results

- Theorem 3.1: \(\mathrm{proj}_{\mathcal{S}}(T_\pi)=T^*\) for every \(\pi\in\Pi(p_0,p_1)\) — one
  optimal projection replaces iterative IMF / biased minibatch OT.
- Theorem 3.2: \(\mathrm{KL}(T_\pi\|S_v)\) equals (up to \(\pi\)-only constant) the MSE between
  SB drift \(g_v\) and Brownian-bridge Doob targets \((x_1-x_t)/(1-t)\).
- Theorem 3.3: that bridge-matching loss is equivalent to the LightSB / EgNOT objective
  \(\mathcal{L}_0(v)\), so LightSB-M inherits LightSB's approximation / generalization theory.
- Vs DSBM: projects onto processes that are *already* both Markov and reciprocal (SBs), so no
  alternating projections and no terminal-marginal drift from per-iteration neural error.
- Vs OT-CFM / \(\mathrm{SF}^2\)M-Sink: guarantees hold for **arbitrary** \(\pi\) (independent,
  minibatch, or GT), not only the unknown EOT plan.
- EOT/SB mixture benchmark: LightSB-M (ID / MB / GT) matches LightSB-level
  \(\mathrm{cB}\mathbb{W}_2^2\)-UVP and dominates DSBM / \(\mathrm{SF}^2\)M-Sink, especially at
  large \(\varepsilon\); ID≈MB≈GT empirically confirms plan-independence.
- MSCI single-cell (PCA 50/100/1000): best bridge-matching energy distance with ~1–3 min on
  4 CPU cores (vs GPU minutes for DSBM / \(\mathrm{SF}^2\)M).
- ALAE FFHQ \(1024\times1024\) latent unpaired adult↔child / man↔woman: ID and MB converge to
  nearly the same translation; qualitatively on par with DSBM, less biased than minibatch-OT CFM.
- Limitation: GMM capacity suits moderate-dimensional / latent SB (same as LightSB); not a
  pixel-space generative model.

## Methodology

- Sample pairs from any accessible plan \(\pi\) (independent or minibatch discrete OT); draw
  \(t\sim U[0,1]\) and \(x_t\sim W^\varepsilon|_{x_0,x_1}\).
- Parameterize adjusted Schrödinger potential \(v_\theta\) as a Gaussian mixture; closed-form
  drift \(g_\theta\) via LightSB Prop. 3.3.
- Minimize bridge-matching MSE \(\|g_\theta(x_t,t)-(x_1-x_t)/(1-t)\|^2\) by SGD (Alg. 1).
- Inference: Euler–Maruyama on \(g_\theta\), or sample endpoint from closed-form
  \(\pi_v(\cdot|x_0)\) then refine the Brownian bridge (simulation-free path sampling).

## Related

- introduces [[neural-optimal-transport]] — single-step optimal bridge matching + LightSB-M GMM solver for continuous SB / EOT
- extends [[entropic-regularization-sinkhorn]] — continuous dynamic EOT / SB where Sinkhorn is discrete/static
- applies [[monge-kantorovich-formulations]] — recovers the entropic Kantorovich plan and its dynamic SB lift
- background-for [[wasserstein-distance]] — quadratic-cost EOT; \(\mathrm{cB}\mathbb{W}_2^2\)-UVP as the plan metric
- introduces [[schrodinger-bridge]] — optimal projection onto SBs as a one-step alternative to IMF (grey until Shi PR merges)
- extends [[2024-korotin-light-schrodinger-bridge]] — same GMM potential; LightSB-M learns via bridge matching vs LightSB's direct KL (grey until PR #43 merges)
- extends [[2024-mokrov-energy-guided-entropic-ot]] — proves bridge-matching OP ≡ EgNOT / LightSB \(\mathcal{L}_0\) (grey until PR #38 merges)
- extends [[2023-shi-diffusion-schrodinger-bridge-matching]] — one \(\mathrm{proj}_{\mathcal{S}}\) vs iterative Markovian/reciprocal IMF (grey until PR #9 merges)
- benchmarks [[2023-korotin-neural-optimal-transport]] — sibling Skoltech neural-OT line; LightSB-M targets entropic/SB paths vs NOT's strong/weak (non-entropic) plans
- [[Sources MOC]]
- [[Optimal Transport MOC]]
