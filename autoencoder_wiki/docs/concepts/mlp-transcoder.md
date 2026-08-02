---
title: MLP transcoder (sparse MLP replacement)
type: concept
status: done
date: 2026-08-02
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2024-dunefsky-transcoders]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# MLP transcoder (sparse MLP replacement)

An **MLP transcoder** is a wide, one-hidden-layer ReLU network trained to match a transformer's
**MLP sublayer output** under an L1 sparsity penalty — a sparse *replacement* for the dense MLP,
not an autoencoder of its activations.

## Why it matters / where it shows up

SAEs ([[2023-bricken-towards-monosemanticity]]) decompose activations into interpretable features
but leave the MLP's neuron-wise nonlinear map opaque, so feature→feature effects stay
input-local. Transcoders ([[2024-dunefsky-transcoders]]) approximate that map with sparse features
whose decoder·encoder products are **input-invariant**, enabling weight-based circuits through
MLPs (plus OV-mediated attention paths) and tools like vocabulary de-embeddings.

## Details

- **Objective:** \(\|\mathrm{MLP}(x)-\mathrm{TC}(x)\|_2^2 + \lambda\|z\|_1\) with
  \(z=\mathrm{ReLU}(W_{\mathrm{enc}}x+b_{\mathrm{enc}})\).
- **vs SAE:** same sparse-coding skeleton; faithfulness is to **MLP-out**, not to reconstructing
  the input activation.
- **Circuit payoff:** attributions factor as (earlier activation) × (decoder · later encoder);
  de-embedding \(W_E^\top f_{\mathrm{enc}}\) labels features without prompts.
- **Limits:** still an approximation (CE gap like SAEs); usual analyses freeze attention QK
  scores and only read OV.

## Related

- introduces [[2024-dunefsky-transcoders]] — NeurIPS 2024 method, SAE comparisons, blind + greater-than case studies
- contrasts [[2023-bricken-towards-monosemanticity]] — MLP-output transcoder vs activation-reconstructing SAE dictionary
- applies [[sparse-autoencoder-dictionary-learning]] — overcomplete ReLU+L1 dictionary as the shared substrate
- applies [[monosemantic-features-vs-polysemantic-neurons]] — sparse features replace polysemantic MLP neurons as circuit units
