---
title: Switch SAE expert routing
type: concept
status: done
date: 2026-08-10
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2025-mudide-switch-sae]]"
  - "[[2023-bricken-towards-monosemanticity]]"
  - "[[2025-gao-scaling-evaluating-saes]]"
---

# Switch SAE expert routing

A **Switch SAE** is a sparse autoencoder that replaces one dense TopK dictionary with many
smaller **expert** TopK SAEs plus a **Switch router** that sends each activation to a single
expert — conditional computation for dictionary learning.

## Why it matters / where it shows up

Wide SAEs are memory- and FLOP-bound on the dense encoder even when the TopK code is sparse
([[2025-gao-scaling-evaluating-saes]]). Routing to one expert keeps per-token compute roughly
fixed while total feature count scales with the number of experts ([[2025-mudide-switch-sae]]).
That is the natural next architectural knob after Bricken-style L1 SAEs and Gao-style TopK, when
the goal is covering more of a frontier model’s feature inventory under a fixed training budget.

## Details

- **Router:** softmax over \(N\) experts; hard argmax route at inference/training forward, with
  router probability multiplying the expert output so gradients reach the router.
- **Experts:** each is a TopK SAE (often without its own pre-bias); global \(b_{\mathrm{pre}}\)
  shared. Load-balancing aux loss keeps expert utilization roughly uniform.
- **Matching regimes:** *FLOP-matched* (experts as wide as the dense baseline → more total
  features, same FLOPs) vs *width-matched* (fixed total features → ~\(N\times\) fewer FLOPs).
- **Cost of routing:** features that co-occur across clusters must be **duplicated** across
  experts, so width-matched Switch SAEs lose some reconstruction vs dense TopK; interpretability
  stays comparable when FLOP-matched.
- **Best site so far:** residual streams; MLP/attention sites are weaker in the Mudide et al.
  appendix.

## Related

- introduces [[2025-mudide-switch-sae]] — ICLR 2025 paper that defines Switch SAEs and the FLOP-/width-matched comparisons
- extends [[2025-gao-scaling-evaluating-saes]] — TopK experts + Gao’s dense-encoder bottleneck are the substrate (open PR, grey until merged)
- extends [[2023-bricken-towards-monosemanticity]] — same monosemantic dictionary-learning goal; capacity is now routed rather than dense
- applies [[sparse-autoencoder-dictionary-learning]] — MoE is an efficiency layer on top of overcomplete sparse AEs
- applies [[monosemantic-features-vs-polysemantic-neurons]] — routing is only useful if expert features stay as interpretable as dense SAE features
