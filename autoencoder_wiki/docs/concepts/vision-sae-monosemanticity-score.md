---
title: Vision SAE monosemanticity score (MS)
type: concept
status: done
date: 2026-08-17
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2025-pach-sae-vlm-monosemantic]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# Vision SAE monosemanticity score (MS)

A **Monosemanticity Score (MS)** for vision measures how semantically coherent the images that
fire a neuron are: pairwise embedding similarities weighted by that neuron’s (normalized)
activations. High MS ≈ one visual concept; low MS ≈ polysemantic mixture.

## Why it matters / where it shows up

Language SAE work often leans on hand ratings, autointerp, and causal steering
([[2023-bricken-towards-monosemanticity]]). Individual images already carry rich semantics, so
[[2025-pach-sae-vlm-monosemantic]] turn “do top activating examples look alike?” into a scalable
scalar for every CLIP / SAE unit — enabling width/sparsity sweeps, Matryoshka hierarchy checks,
and human-alignment studies without per-neuron labeling.

## Details

- **Construction:** embed a diverse image set with encoder \(E\); form cosine similarity matrix
  \(S\); for neuron \(k\), min–max normalize activations \(\tilde{a}^k\); set pairwise relevance
  \(r_{nm}=\tilde{a}^k_n\tilde{a}^k_m\); \(\mathrm{MS}^k\) is the relevance-weighted mean of
  off-diagonal \(s_{nm}\).
- **Use:** compare SAE latents vs raw layer neurons; rank units for inspection; relate Matryoshka
  nesting level to taxonomy depth (e.g. iNaturalist LCA).
- **Limits:** MS uses a frozen vision encoder’s geometry (circular if \(E\) is the same model
  family); high MS does not guarantee precise MLLM steering effects.

## Related

- introduces [[2025-pach-sae-vlm-monosemantic]] — defines MS for VLM SAEs and validates it against human judgments and steering
- background-for [[2023-bricken-towards-monosemanticity]] — monosemantic-vs-polysemantic evaluation agenda that MS operationalizes for images
- applies [[monosemantic-features-vs-polysemantic-neurons]] — quantitative proxy for the same distinction in vision activations
- applies [[sparse-autoencoder-dictionary-learning]] — scores the dictionary atoms SAEs learn on VLM layers
