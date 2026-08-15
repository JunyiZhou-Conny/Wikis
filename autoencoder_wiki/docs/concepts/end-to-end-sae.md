---
title: End-to-end SAE / functional dictionary learning
type: concept
status: done
date: 2026-08-15
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2024-braun-e2e-sae]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# End-to-end SAE / functional dictionary learning

An **end-to-end (e2e) SAE** is a sparse autoencoder trained so that splicing its reconstruction
into a *frozen* model preserves the model's **output distribution** (KL on logits), optionally
plus MSE at **downstream** layers — not (only) MSE at the SAE's own layer. The goal is
**functionally important** features: directions that explain behavior, not just activation
covariance.

## Why it matters / where it shows up

Local SAEs ([[2023-bricken-towards-monosemanticity]], [[sparse-autoencoder-dictionary-learning]])
can spend width on fine dataset structure (feature splitting toward per-datapoint atoms) while
leaving causal residual error unexplained. Braun et al. ([[2024-braun-e2e-sae]]) show that
training against KL(+downstream MSE) yields Pareto gains on CE-loss increase vs L0 / alive
dictionary size. Use e2e when the metric of interest is "how much of the *algorithm* does this
dictionary explain," and prefer e2e+ds when you also need activations to stay on the original
computational path.

## Details

- **SAE<sub>e2e</sub>:** replace a<sup>(l)</sup> → SAE(a<sup>(l)</sup>), minimize KL(ŷ‖y) + L1;
  model weights frozen.
- **SAE<sub>e2e+ds</sub>:** same + MSE to original activations at layers > l, to discourage
  alternate pathways that still match logits.
- **Tradeoff:** pure e2e is most efficient but seed-unstable and path-divergent; e2e+ds sits
  between local and e2e on geometry and faithfulness.
- **Not the same as training the LM:** codebook / sparse-bottleneck methods that update model
  weights are a different setup; e2e SAEs interpret a fixed network.

## Related

- introduces [[2024-braun-e2e-sae]] — NeurIPS 2024 paper that defines e2e / e2e+ds losses and the GPT-2 Small Pareto results
- extends [[2023-bricken-towards-monosemanticity]] — monosemantic dictionary learning with a behavior-level training target
- applies [[sparse-autoencoder-dictionary-learning]] — still overcomplete sparse AE dictionary learning; changes the fidelity objective
- applies [[monosemantic-features-vs-polysemantic-neurons]] — filters candidate features by causal/output importance, not activation MSE alone
