---
title: "Importance Corrected Neural JKO Sampling"
type: source
status: done
date: 2026-08-11
source_kind: paper
tier: A
venue: "ICML 2025"
year: 2025
authors: ["Hertrich", "Gruhlke"]
approx_citations: 8
doi: "10.48550/arXiv.2407.20444"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/wasserstein
  - topic/neural-ot
  - method/neural-ot
---

# Importance Corrected Neural JKO Sampling

Hertrich & Gruhlke, *ICML 2025*. **Neural JKO IC** — CNF-based JKO steps interleaved with
importance-weighted rejection–resampling to sample multimodal unnormalized densities. Tier A
(ICML); early-cite (~8 Semantic Scholar; OpenAlex undercounts arXiv-first ICML record).

## Summary

Sampling from an unnormalized density \(q=g/Z_g\) via reverse-KL Wasserstein gradient flows often
stalls or mis-weights modes when \(\nu\) is multimodal. This paper trains each **JKO proximal
step** with an OT-regularized continuous normalizing flow (CNF), proves the concatenated velocity
fields converge strongly to the WGF velocity as the step size \(\tau\to 0\), and inserts
**importance-based rejection–resampling** steps that correct mode weights while propagating an
explicit density. The resulting **neural JKO IC** sampler produces iid samples, evaluates the
generated density (and \(\log Z\)), and beats MALA / HMC / DDS / CRAFT / uncorrected neural JKO on
energy distance and \(\log Z\) across multimodal and high-dimensional targets (up to \(d=1600\)
LGCP).

## Key claims / results

- **Neural JKO as CNF proximal steps:** each Wasserstein proximal map
  \(\mu_{k+1}=\mathrm{prox}_{\tau\mathcal{F}}(\mu_k)\) for \(\mathcal{F}=\mathrm{KL}(\cdot\|\nu)\)
  is realized by a neural ODE with Benamou–Brenier kinetic regularization; the training loss
  jointly tracks reverse KL, log-det (trace) dynamics, and \(\|v\|^2\).
- **Velocity-field convergence:** under Ambrosio-style assumptions on \(\mathcal{F}\), the
  piecewise-geodesic velocity fields \(v_\tau\) of the discrete JKO scheme converge strongly in
  \(L^2\) to the continuum WGF velocity as \(\tau\to 0\) (Thm. 3.3).
- **Importance rejection with density access:** a one-step importance rejection with acceptance
  \(\alpha(x)=\min\{1,g(x)/(c\,f(x))\}\) yields an explicit updated density and
  \(\mathrm{KL}(\tilde\mu,\nu)\le\mathrm{KL}(\mu,\nu)\) (Thm. 4.2); \(c\) is chosen so a fixed
  fraction \(r\approx0.2\) of samples are resampled.
- **Empirics:** on Mustache, shifted 8-mode / peaky GMMs, Funnel, GMM-\(d\) for \(d\in\{10,\ldots,200\}\),
  and \(40\times40\) LGCP (\(d=1600\)), neural JKO IC attains near-sampling-error energy distances
  on multimodal targets and the best \(\log Z\) among density-aware baselines; ablations show
  uncorrected neural JKO alone mis-assigns mode mass.

## Methodology

- Alternating schedule (Alg. 2): \(n_1\) pure JKO–CNF phases, then \(n_2\) blocks of one JKO step +
  three importance rejection–resampling steps; step sizes grow exponentially \(\tau_{k+1}=4\tau_k\).
- CNF velocity nets are small MLPs; density via change-of-variables along the ODE (Hutchinson
  trace for \(d>5\)); rejected points are redrawn from the current generative model (proposal =
  model, not a fixed Gaussian).
- Metrics: energy distance vs ground-truth samples; importance-weighted \(\log Z\) when densities
  are available; mode-weight MSE on GMMs. Baselines: MALA, HMC, DDS, CRAFT, uncorrected neural JKO.

## Related

- applies [[wasserstein-gradient-flow]] — neural JKO / WGF sampler with importance corrections (grey until JKO PR #54 merges)
- applies [[neural-optimal-transport]] — CNF / neural-ODE realization of Wasserstein proximal (OT-regularized) steps
- applies [[wasserstein-distance]] — each JKO step uses the dynamic \(W_2\) / Benamou–Brenier kinetic energy
- applies [[monge-kantorovich-formulations]] — piecewise geodesic OT maps between successive JKO marginals
- extends [[2023-korotin-neural-optimal-transport]] — sibling neural OT generator; Hertrich targets iterative WGF sampling from unnormalized densities rather than a single strong/weak plan
- benchmarks [[2019-yang-scalable-unbalanced-ot-gans]] — sibling neural transport-map learner; neural JKO IC chains balanced proximal steps + rejection instead of a single unbalanced GAN map
- extends [[1998-jordan-variational-fokker-planck]] — computational multi-step JKO with CNFs + importance correction (grey until PR #54 merges)
- benchmarks [[2024-choi-scalable-jko-unbalanced]] — sibling neural JKO generator; Choi scales image WGF via source-fixed UOT, Hertrich corrects multimodal sampling via importance rejection (grey until PR #56 merges)
- [[Sources MOC]]
- [[Optimal Transport MOC]]
