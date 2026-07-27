---
title: SAE proxy metrics vs downstream evaluation
type: concept
status: done
date: 2026-07-27
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2025-karvonen-saebench]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# SAE proxy metrics vs downstream evaluation

**SAE proxy metrics** (chiefly reconstruction fidelity at a fixed sparsity / \(L_0\)) are the
default training and paper-comparison signals for sparse autoencoders. **Downstream evaluation**
asks whether those gains actually improve concept detection, human/LLM interpretability, or
feature disentanglement on tasks practitioners care about — and the two often **disagree**.

## Why it matters / where it shows up

Early SAE success stories optimized MSE + L1 (or TopK) and then spot-checked interpretability
([[2023-bricken-towards-monosemanticity]]). Once many architectures crowded the same
sparsity–fidelity frontier, that single curve stopped deciding winners. SAEBench
([[2025-karvonen-saebench]]) makes the mismatch explicit: Matryoshka SAEs can look slightly worse
on proxies yet win absorption / SCR / sparse-probing style metrics, and several architectures
**inverse-scale** on disentanglement as width grows even while loss-recovered improves.

## Details

- **Proxy family:** \(L_0\) (or L1), MSE / variance explained, loss-recovered when substituting
  SAE reconstructions into the LM forward pass.
- **Downstream family (SAEBench axes):** concept detection (sparse probing, feature absorption),
  autointerp scores, unlearning, SCR/TPP isolation–completeness, RAVEL attribute interventions.
- **Failure modes proxies miss:** feature absorption (“B except A” gerrymandering), over-splitting
  that hurts fixed-budget ablation metrics, high-frequency uninterpretable latents.
- **Practical rule:** sweep sparsity, match baselines, and report Pareto fronts on the *target*
  capability — not only the training proxies.

## Related

- introduces [[2025-karvonen-saebench]] — eight-metric suite + >200 SAE bake-off that documents proxy/downstream disagreement
- background-for [[2023-bricken-towards-monosemanticity]] — original L1-ReLU SAE success that later papers treat as the ReLU baseline
- applies [[sparse-autoencoder-dictionary-learning]] — what is being scored is still an overcomplete sparse dictionary
- applies [[monosemantic-features-vs-polysemantic-neurons]] — downstream metrics operationalize “are latents monosemantic / isolatable?”
