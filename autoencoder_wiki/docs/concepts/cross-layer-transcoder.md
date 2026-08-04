---
title: Cross-layer transcoder (CLT)
type: concept
status: done
date: 2026-08-04
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2025-ameisen-circuit-tracing]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# Cross-layer transcoder (CLT)

A **cross-layer transcoder (CLT)** is a sparse dictionary that **reads the residual stream at one
layer** and **writes to all subsequent MLP outputs**, jointly trained across depth so MLP
computation can be replaced by sparsely active, cross-layer features.

## Why it matters / where it shows up

Per-layer SAEs ([[2023-bricken-towards-monosemanticity]]) reconstruct activations; per-layer
transcoders approximate one MLP at a time. CLTs ([[2025-ameisen-circuit-tracing]]) let a single
feature bridge many MLP layers, which shortens attribution-graph paths and raises how much of the
graph is explained by features rather than reconstruction-error nodes — at the cost of a heavier
up-front training job and some mechanistic mismatch vs the original layer-by-layer MLP stack.

## Details

- **Forward:** \(a^\ell=\mathrm{JumpReLU}(W_{\mathrm{enc}}^\ell x^\ell)\),
  \(\hat y^\ell=\sum_{\ell'\le\ell}W_{\mathrm{dec}}^{\ell'\to\ell}a^{\ell'}\).
- **Loss:** sum of MLP-output MSEs across layers + sparsity penalty (tanh of
  decoder-norm × activation).
- **Replacement model:** overwrite each MLP output with the sum of CLT writes to that layer;
  for attribution, freeze attention patterns / LayerNorm scales and add error nodes so the
  prompt-local pass matches the underlying model.
- **Payoff vs per-layer:** fewer, shorter feature paths (amplification chains collapse); better
  graph completeness/replacement scores at matched total feature count.

## Related

- introduces [[2025-ameisen-circuit-tracing]] — CLT architecture, scaling, and use inside attribution graphs
- contrasts [[2023-bricken-towards-monosemanticity]] — cross-layer MLP-*output* replacement vs single-site activation reconstruction SAE
- background-for [[attribution-graph]] — CLT features are the default node vocabulary for Anthropic attribution graphs
- applies [[sparse-autoencoder-dictionary-learning]] — overcomplete sparse coding with JumpReLU + explicit sparsity
- extends [[2024-dunefsky-transcoders]] — generalizes per-layer MLP transcoders to cross-layer writes; open PR, grey until merged
