---
title: Attribution graph (feature circuit tracing)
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

# Attribution graph (feature circuit tracing)

An **attribution graph** is a prompt-local directed graph whose nodes are sparse dictionary
**features** (plus token embeddings, reconstruction-error nodes, and output logits) and whose
edges are **linear causal effects** in a replacement model — a compact sketch of the steps that
produce a particular token.

## Why it matters / where it shows up

Monosemantic features ([[2023-bricken-towards-monosemanticity]]) answer "what units?"; attribution
graphs answer "how do they interact on this prompt?" Anthropic's circuit-tracing stack
([[2025-ameisen-circuit-tracing]]) builds them by substituting cross-layer transcoders for MLPs,
freezing attention/LayerNorm nonlinearities, and reading stop-gradient Jacobians — then pruning
to the logit-influential subgraph.

## Details

- **Nodes:** active features at (layer, position), prompt embeddings, per-(layer, position) MLP
  reconstruction errors, and top logits.
- **Edges:** \(A_{s\to t}=a_s w_{s\to t}\) with \(w\) the virtual linear weight through residual +
  frozen attention OV paths (QK / attention-*pattern* circuits omitted).
- **Pruning:** keep nodes/edges with high indirect influence on the target logits so hundreds of
  actives collapse to a readable supernode diagram.
- **Status:** hypothesis generator — validate with feature ablations/steers; replacement-model
  mechanisms can diverge from the underlying net as perturbations compound.

## Related

- introduces [[2025-ameisen-circuit-tracing]] — CLT replacement model, pruning, faithfulness checks, 18L case studies
- background-for [[2023-bricken-towards-monosemanticity]] — SAE features as the earlier "building blocks" that circuit tracing aims to wire together
- applies [[cross-layer-transcoder]] — CLT features are the preferred intermediate nodes in the Anthropic stack
- applies [[sparse-autoencoder-dictionary-learning]] — sparse dictionary atoms become graph nodes
- applies [[monosemantic-features-vs-polysemantic-neurons]] — graphs are readable only insofar as nodes are monosemantic
