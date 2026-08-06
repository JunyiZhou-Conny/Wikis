---
title: "Scalable Wasserstein Gradient Flow for Generative Modeling through Unbalanced Optimal Transport"
type: source
status: done
date: 2026-08-06
source_kind: paper
tier: A
venue: "ICML 2024"
year: 2024
authors: ["Choi", "Choi", "Kang"]
approx_citations: 5
doi: "10.48550/arXiv.2402.05443"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/wasserstein
  - topic/unbalanced-ot
  - topic/neural-ot
  - method/neural-ot
  - method/unbalanced-ot
---

# Scalable Wasserstein Gradient Flow for Generative Modeling through Unbalanced Optimal Transport

Choi, Choi & Kang, *ICML 2024*. **Semi-dual JKO (S-JKO)** — a scalable neural Wasserstein
gradient-flow generator that rewrites each JKO step as source-fixed unbalanced OT, cutting
training complexity from \(O(K^2)\) to \(O(K)\). Tier A (ICML); early-cite (~5; OpenAlex /
Crossref undercount arXiv-first ICML record).

## Summary

Prior JKO-based generative models train a transport map at every discrete Wasserstein proximal
step and must roll out the full trajectory \(T_{k-1}\circ\cdots\circ T_0\) to sample the \(k\)-th
marginal — quadratic cost in the number of JKO steps \(K\), which blocks high-resolution image
modeling. This paper proves each JKO step with \(f\)-divergence energy is equivalent to a
**source-fixed unbalanced OT** problem, derives the corresponding **semi-dual** maximin objective,
and **reparametrizes** maps so each phase \(T_k\) pushes the prior \(\mu\) to \(\mu_{k+1}\) in one
forward pass. The resulting S-JKO adversarial scheme reaches FID **2.62** on CIFAR-10 and
**5.46** on CelebA-HQ-256 — near SOTA and far above prior JKO flows (~23–29 FID on CIFAR-10).

## Key claims / results

- **Equivalence:** the JKO step
  \(\mu_{k+1}=\arg\min_\rho\tfrac{1}{2h}W_2^2(\mu_k,\rho)+D_f(\rho|\nu)\) is a source-fixed UOT
  problem (hard source marginal \(\pi_0=\mu_k\), soft target penalty \(D_f(\pi_1|\nu)\)) with cost
  \(c_h(x,y)=\tfrac{1}{2h}\|x-y\|_2^2\).
- **Semi-dual S-JKO:** parametrize a potential \(v_\phi\) and map \(T_\theta\); each phase solves a
  Source-fixed-UOTM-style adversarial objective; \(K=1\) recovers Source-fixed UOTM.
- **Reparametrization:** train cumulative maps \(T_k=\Delta T_k\circ T_{k-1}\) so sampling \(\mu_k\)
  needs one network eval (not a \(k\)-fold composition), yielding \(O(K)\) training; warm-start
  \(T_k\leftarrow T_{k-1}\) across phases.
- **Scalability:** first JKO generative model with competitive CelebA-HQ \(256\times256\) results;
  Large backbone FID \(2.62\pm0.04\) (CIFAR-10) / \(5.46\) (CelebA-HQ, JSD functional) vs prior
  JKO-Flow / JKO-iFlow FIDs \(\geq20\).
- **Ablations:** stable across step size \(h\), phase count \(K\in\{10,\ldots,200\}\), and KL vs
  Jensen–Shannon energies; multi-phase JKO reduces the distribution error of single-phase
  Source-fixed UOTM on synthetic mixtures.

## Methodology

- Energy \(\mathcal{F}(\rho)=D_f(\rho|\nu)\) (KL or JSD); discrete JKO with step \(h\).
- Expand \(W_2^2\) into a coupling, identify source-fixed UOT, then pass to the semi-dual
  \(\sup_v\int v^c\,d\mu_k+\int f^\circ(v)\,d\nu\) with \(c\)-transform realized by a map network.
- Algorithm 1: for each phase \(k=0\ldots K\), alternate discriminator updates on
  \(\mathcal{L}_v=v_\phi(T_\theta(x))-f^\circ(v_\phi(y))\) and map updates on
  \(\mathcal{L}_T=c(T_{\mathrm{old}}(x),T_\theta(x))-v_\phi(T_\theta(x))\); set
  \(T_{\mathrm{old}}\leftarrow T_\theta\) after each phase.
- Image experiments use NCSN++-scale backbones; NFE \(=1\) at inference (single pushforward).

## Related

- applies [[wasserstein-gradient-flow]] — scalable neural JKO / WGF generator (grey until JKO PR #54 merges)
- applies [[balanced-vs-unbalanced-ot]] — each JKO step = source-fixed unbalanced OT with soft target divergence
- applies [[neural-optimal-transport]] — adversarial semi-dual map + potential solver for proximal OT steps
- background-for [[wasserstein-distance]] — each proximal step uses the \(W_2\) geometry with cost \(c_h\)
- extends [[2018-chizat-unbalanced-ot-formulations]] — uses the UOT / \(f\)-divergence marginal penalty as the JKO dual
- extends [[2019-yang-scalable-unbalanced-ot-gans]] — sibling neural unbalanced map learner; S-JKO chains source-fixed UOT steps along a WGF path
- benchmarks [[2023-korotin-neural-optimal-transport]] — sibling neural OT generator; S-JKO targets multi-step WGF / JKO vs NOT's single strong/weak plan
- extends [[1998-jordan-variational-fokker-planck]] — computational multi-step JKO for generative modeling (grey until PR #54 merges)
- [[Sources MOC]]
- [[Optimal Transport MOC]]
