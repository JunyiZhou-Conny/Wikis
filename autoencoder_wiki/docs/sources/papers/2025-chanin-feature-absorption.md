---
title: "A is for Absorption: Studying Feature Splitting and Absorption in Sparse Autoencoders"
type: source
status: done
date: 2026-08-08
source_kind: paper
tier: A
venue: "NeurIPS"
year: 2025
authors: ["Chanin", "Wilken-Smith", "Dulka", "Bhatnagar", "Golechha", "Bloom"]
approx_citations: 80
doi: "10.52202/085713-2755"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/sparse-autoencoder
  - method/autoencoder
---

# A is for Absorption: Studying Feature Splitting and Absorption in Sparse Autoencoders

Chanin, Wilken-Smith, Dulka, Bhatnagar, Golechha & Bloom, *NeurIPS* 2025 (**Oral**; arXiv
2409.14507). Coins **feature absorption** — a sparsity-driven failure where a seemingly
monosemantic SAE latent has systematic holes, and more specific latents “steal” the parent
direction.

## Summary

Sparse autoencoders are meant to recover human-interpretable latents from LLM activations, but
when true features form a **hierarchy** (child ⇒ parent), L1/L0 sparsity rewards merging the
parent direction into the child latent and *not* firing the parent on those tokens. The authors
prove this lowers loss in a toy hierarchical setup, then measure absorption on first-letter
spelling probes across Gemma Scope, Llama 3.2 1B, and Qwen2 0.5B SAEs (L1 and TopK). Absorption
appears in every suite tested; wider / sparser dictionaries make it worse. That undercuts treating
high-precision “mainline” latents as reliable classifiers for circuits or safety monitors.

## Key claims / results

- **Absorption ≠ benign splitting:** unlike uppercase/lowercase letter splits (still interpretable),
  absorption creates **false negatives** — e.g. Gemma Scope latent 6510 (“starts with S”) fires on
  most S-tokens but not `_short`, while token-aligned latent 1085 carries the S-probe direction
  and dominates ablation on `_short`.
- **Cause is hierarchical co-occurrence + sparsity:** toy SAE with four orthogonal features recovers
  them when independent; when feature 1 fires only with feature 0, latent 0 learns
  \(f_0 \land \neg f_1\) and latent 1 absorbs \(f_0+f_1\). Analytic δ-absorption proof: perfect
  reconstruction preserved while sparsity loss falls in δ.
- **Absorption rate metric:** find k feature-split latents via k-sparse probing; among probe
  true-positives the main latents miss, require a single ablating latent with probe cosine > 0.025
  and clear ablation margin. Rate rises with width and sparsity on Gemma Scope 16k/65k.
- **Architecture-agnostic:** absorption also shows up in authors’ L1 and TopK SAEs on Llama 3.2 1B
  and Qwen2 0.5B (layers 0–8).
- **Practical implication:** SAE latents can look monosemantic on dashboards yet be unreliable
  classifiers; sparse feature circuits may need more latents than expected.

## Methodology

- **Task:** ICL first-letter spelling on single alphabetic tokens; residual activations at the
  target token; LR probes vs top SAE encoder-cosine (or k=1 sparse probe) latents; ablation metric
  = correct-letter logit minus mean incorrect-letter logit (with SAE error term restored).
- **Models / SAEs:** Gemma-2-2B + full Gemma Scope residual JumpReLU suites (16k & 65k); custom
  L1/TopK SAEs on Llama 3.2 1B and Qwen2 0.5B.
- **Diagnostics:** precision/recall/F1 vs L0 and layer; k-sparse probing for splits (ΔF1 threshold
  τ=0.03); integrated-gradients-style ablation to certify absorbing latents; Neuronpedia
  dashboards for case studies.
- **Theory:** orthogonal unit-norm toy features; SAELens training; closed-form δ-absorption family
  showing sparsity decreases in absorption strength.

## Related

- extends [[2023-bricken-towards-monosemanticity]] — same SAE-for-monosemanticity agenda; reframes Bricken-style **feature splitting** into a pathological **absorption** variant with systematic recall holes
- background-for [[2025-bussmann-matryoshka-saes]] — Matryoshka nested-prefix training is an explicit fix for the absorption/splitting rates this paper measures (open PR, grey until merged)
- applies [[2024-lieberum-gemma-scope]] — primary empirical substrate is the Gemma Scope residual JumpReLU suite (open PR, grey until merged)
- introduces [[feature-absorption]] — hierarchical sparsity incentive that gerrymanders parent latents
- applies [[sparse-autoencoder-dictionary-learning]] — overcomplete sparse AE on frozen residual activations is the object of study
- applies [[monosemantic-features-vs-polysemantic-neurons]] — shows “looks monosemantic on max-acts” is not enough when absorption creates silent false negatives
- [[Sources MOC]]
- [[Autoencoder MOC]]
