---
title: Dense SAE latents as residual features
type: concept
status: done
date: 2026-08-12
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2025-sun-dense-sae-latents]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# Dense SAE latents as residual features

**Dense SAE latents** are dictionary units that activate on a large fraction of tokens (often
≳10–50%). Rather than dismissing them as sparsity failures, treat them as candidates for
*always-on* residual-stream signals the model actually uses — often in antipodal pairs that
reconstruct a single line.

## Why it matters / where it shows up

Classic SAE interpretability ([[2023-bricken-towards-monosemanticity]]) optimizes for sparse,
monosemantic features and tends to ignore high-density units. Sun et al.
([[2025-sun-dense-sae-latents]]) show those units track intrinsic residual subspaces (ablating
them stops new dense latents from appearing) and support a taxonomy — position, context binding,
entropy / \(W_U\) nullspace, alphabet, POS, PCA — that shifts across layers. For circuit work,
throwing away dense latents can discard mechanistic structure the model keeps everywhere.

## Details

- **Density vs semantics:** high fire-rate makes max-act dashboards uninformative; geometry and
  causal interventions (steering, entropy ablation) are the right probes.
- **Antipodal pairs:** two ReLU latents ≈ ± direction; signed activations (AbsoluteTopK) collapse
  the pair into one unit.
- **Not the same as absorption:** absorption ([[feature-absorption]], open PR) is a *sparse*
  hierarchy failure (parent holes); dense latents are about signals that are *supposed* to be
  nearly always present.
- **Practical read:** report dense fraction and dense taxonomy alongside L0 / MSE; do not filter
  solely by activation frequency when auditing residual SAEs (e.g. Gemma Scope).

## Related

- introduces [[2025-sun-dense-sae-latents]] — NeurIPS 2025 paper that defines the ablation test, antipodality score, and dense taxonomy
- background-for [[2023-bricken-towards-monosemanticity]] — SAE dictionary learning set the sparse-feature goal this concept revises
- applies [[sparse-autoencoder-dictionary-learning]] — denseness is a property of the learned overcomplete sparse code
- applies [[monosemantic-features-vs-polysemantic-neurons]] — dense ≠ polysemantic junk; some dense directions are coherent mechanistic features
- applies [[2024-lieberum-gemma-scope]] — Gemma Scope residual suites are the main empirical home of the taxonomy (open PR, grey until merged)
