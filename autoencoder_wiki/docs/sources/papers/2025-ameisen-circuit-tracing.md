---
title: "Circuit Tracing: Revealing Computational Graphs in Language Models"
type: source
status: done
date: 2026-08-04
source_kind: paper
tier: A
venue: "Transformer Circuits Thread (Anthropic)"
year: 2025
authors: ["Ameisen", "Lindsey", "Pearce", "Gurnee", "Turner", "Chen", "Citro", "Olah", "Batson"]
approx_citations: 150
doi: ""
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/sparse-autoencoder
  - method/autoencoder
---

# Circuit Tracing: Revealing Computational Graphs in Language Models

Ameisen, Lindsey, Pearce, Gurnee, Turner, Batson, Olah et al. (Anthropic), *Transformer Circuits
Thread*, March 2025. Canonical **attribution-graph / circuit-tracing** method: replace MLPs with
**cross-layer transcoders (CLTs)**, then read prompt-local **attribution graphs** of feature→feature
and feature→logit effects in a linearized replacement model.

## Summary

Sparse dictionary learning (SAEs, transcoders, crosscoders) yields interpretable features, but
circuits over those features need a principled way to attribute causal influence on a given prompt.
This methods paper builds an interpretable **replacement model** by substituting jointly trained
**cross-layer transcoders** for MLP blocks — each feature reads one residual layer and writes to all
subsequent MLP outputs — then freezes attention patterns and LayerNorm scales, adds per-prompt
reconstruction-error nodes, and computes a directed **attribution graph** whose edges are linear
effects (via stop-gradient Jacobians). Interactive pruning and perturbation checks turn dense graphs
into sparse, validated mechanism sketches; a companion paper applies the same tools to Claude 3.5
Haiku.

## Key claims / results

- **CLT replacement:** jointly trained JumpReLU CLTs (features read layer \(\ell\), decode to MLP
  outs \(\ell\ldots L\)) can substitute for MLPs; a large 18L CLT matches the underlying model's
  next-token argmax on ~50% of filtered pretraining-style prompts, outperforming cost-matched
  per-layer transcoder and thresholded-neuron baselines.
- **Local replacement model:** freezing attention / normalization denominators and adding
  MLP−CLT error nodes makes the prompt-local computation match the underlying model exactly in
  activations and logits, with feature preactivations equal to the sum of incoming attribution
  edges (up to the activation threshold).
- **Attribution graphs:** nodes are prompt embeddings, active CLT features, error residuals, and
  top logits; edges \(A_{s\to t}=a_s w_{s\to t}\) are direct linear effects through residual +
  frozen attention OV paths (not QK). Default pruning cuts nodes ~10× while losing ~20%
  completeness.
- **CLT vs per-layer graphs:** cross-layer features shorten average embedding→logit path length
  (~2.3 vs ~3.7 on a capital-analogy prompt at 10M features) and raise graph replacement score
  (~0.61 vs ~0.37), collapsing multi-layer amplification chains into fewer features.
- **Validation:** graph logit-influence predicts ablation effects better than direct attribution or
  activation magnitude; feature→feature influence correlates with ablation effects (Spearman
  ~0.72). Perturbation directions match the underlying model reasonably one layer out (~0.8 cosine)
  but diverge as errors compound — graphs are hypothesis generators, not oracles.
- **Case studies (18L + Haiku preview):** acronym completion, factual recall (e.g. Michael Jordan →
  basketball), and addition via global weights; companion "Biology" paper covers multi-hop
  reasoning, planning, multilingual circuits, hallucinations, refusal, jailbreaks, and CoT
  faithfulness on Claude 3.5 Haiku.

## Methodology

- **CLT:** \(a^\ell=\mathrm{JumpReLU}(W_{\mathrm{enc}}^\ell x^\ell)\);
  \(\hat y^\ell=\sum_{\ell'\le\ell} W_{\mathrm{dec}}^{\ell'\to\ell}a^{\ell'}\); train
  \(\sum_\ell\|\hat y^\ell-y^\ell\|^2\) plus a tanh-scaled decoder-norm sparsity penalty on
  activations. Dictionary sizes from ~300K to 10M (18L) / 30M (Haiku) features.
- **Graphs:** edge weights from stop-gradient Jacobians through residual/OV paths connecting
  source decoder vectors to target encoders; prune by logit influence (Neumann-series indirect
  influence on unsigned normalized adjacency).
- **Interface / labels:** interactive supernode grouping; feature labels from max-activating
  examples, logit effects, and graph context (human labels preferred over auto-interp alone).
- **Faithfulness checks:** ablate/steer features in the underlying model and compare to graph
  predictions; also compare local-replacement vs underlying perturbation responses.

## Related

- extends [[2023-bricken-towards-monosemanticity]] — keeps sparse overcomplete features as the unit of analysis, but wires them into prompt-local **attribution graphs** via a CLT replacement model
- contrasts [[2006-hinton-deep-autoencoder]] — interpretability replacement of MLP computation (overcomplete sparse CLT) vs compressive bottleneck representation learning
- introduces [[attribution-graph]] — pruned linear causal graphs over CLT features, embeddings, errors, and logits
- introduces [[cross-layer-transcoder]] — jointly trained transcoder features that write to all subsequent MLP layers
- applies [[sparse-autoencoder-dictionary-learning]] — JumpReLU + sparsity dictionary learning as the CLT substrate
- applies [[monosemantic-features-vs-polysemantic-neurons]] — circuit nodes are sparse features, not polysemantic MLP neurons
- extends [[2024-dunefsky-transcoders]] — lifts per-layer MLP transcoders to cross-layer CLTs and full attribution-graph tooling; open PR, grey until merged
- extends [[2024-lindsey-sparse-crosscoders]] — related multi-layer sparse dictionary family; CLTs specialize the write-side for MLP-out replacement; open PR, grey until merged
- benchmarks [[2025-marks-sparse-feature-circuits]] — sibling SAE-feature circuit graphs (ICLR 2025); this work uses CLT replacement + Anthropic-scale tooling instead; open PR, grey until merged
- [[Sources MOC]]
- [[Autoencoder MOC]]
