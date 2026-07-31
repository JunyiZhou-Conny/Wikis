---
title: Sparse crosscoder (cross-layer / cross-model dictionary)
type: concept
status: done
date: 2026-07-31
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2024-lindsey-sparse-crosscoders]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# Sparse crosscoder (cross-layer / cross-model dictionary)

A **sparse crosscoder** is a sparse autoencoder whose encoder **sums** contributions from
several activation sites and whose decoders **reconstruct each site**, so one dictionary of
features is shared across layers — or across models.

## Why it matters / where it shows up

Per-layer SAEs ([[2023-bricken-towards-monosemanticity]]) treat each residual/MLP site alone,
so persistent residual features duplicate and cross-layer superposition is invisible. Crosscoders
([[2024-lindsey-sparse-crosscoders]]) bake multi-site identity into training: the same latent can
peak, drift, or specialize across depth, and relative decoder norms can flag base-vs-finetune
diffs.

## Details

- **Family:** SAEs and transcoders are special cases (one site encode+decode, or encode \(L\) /
  decode \(L{+}1\)). Crosscoders allow arbitrary site sets with optional causal masks.
- **Sparsity weighting:** L1 penalty × sum of per-site decoder norms (L1-of-norms) keeps loss
  comparable to summed SAE losses and preserves exclusive features; L2-of-norms favors fully
  shared features.
- **Uses:** track features through the residual stream; simplify circuits by skipping identity
  hops; **model diffing** via shared vs exclusive latents.
- **Caveat:** more abstract than the literal model — causal graphs from crosscoders may not match
  the true computation even when reconstructions match.

## Related

- introduces [[2024-lindsey-sparse-crosscoders]] — Anthropic Transformer Circuits note defining the method
- extends [[2023-bricken-towards-monosemanticity]] — multi-site generalization of single-layer SAE dictionary learning
- applies [[sparse-autoencoder-dictionary-learning]] — same weak dictionary-learning objective, multi-site I/O
- applies [[monosemantic-features-vs-polysemantic-neurons]] — shared features as the analysis unit across layers/models
