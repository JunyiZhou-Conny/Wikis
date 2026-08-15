---
title: "Identifying Functionally Important Features with End-to-End Sparse Dictionary Learning"
type: source
status: done
date: 2026-08-15
source_kind: paper
tier: A
venue: "NeurIPS"
year: 2024
authors: ["Braun", "Taylor", "Goldowsky-Dill", "Sharkey"]
approx_citations: 40
doi: "10.52202/079017-3408"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/sparse-autoencoder
  - method/autoencoder
---

# Identifying Functionally Important Features with End-to-End Sparse Dictionary Learning

Braun, Taylor, Goldowsky-Dill & Sharkey (Apollo Research / MATS), *NeurIPS* 2024
(arXiv 2405.12241). Trains **end-to-end (e2e) SAEs** so dictionary features are selected for
**functional importance** (matching model output distributions) rather than local activation MSE.

## Summary

Standard SAEs minimize reconstruction MSE of a single layer's activations plus an L1 sparsity
penalty. That objective can spend dictionary capacity on dataset structure that barely affects
downstream behavior — residual error often still mediates causal effects. This paper replaces
(or augments) local MSE with a **KL divergence between original logits and logits after splicing
SAE reconstructions into the frozen model**, optionally plus MSE at **downstream** layers
(SAE<sub>e2e+ds</sub>). On GPT-2 Small and TinyStories-1M residual streams, e2e SAEs Pareto-dominate
local SAEs on CE-loss increase vs L0 and vs alive dictionary size, without hurting automated
interpretability scores.

## Key claims / results

- **Functional importance as training target:** a feature is "functionally important" if it helps
  explain the network's behavior on the training distribution; optimizing KL(+ optional
  downstream MSE) prioritizes those directions over pure activation fidelity.
- **Pareto improvement:** for matched CE-loss increase, SAE<sub>e2e</sub> / SAE<sub>e2e+ds</sub>
  need **>2× fewer active features per token (L0)** than SAE<sub>local</sub>, and fewer alive
  dictionary elements over the dataset (e.g. layer-6 matched CE≈0.14: local L0≈69 / 26k alive vs
  e2e L0≈28 / 22k vs e2e+ds L0≈37 / 15k).
- **Pathway faithfulness:** pure SAE<sub>e2e</sub> can match outputs while taking a different
  downstream activation path (high later-layer MSE); SAE<sub>e2e+ds</sub> keeps downstream
  reconstructions close to local SAEs while retaining most of the efficiency gain.
- **Geometry:** e2e dictionaries are more orthogonal / less split than local SAEs; SAE<sub>e2e</sub>
  features are **seed-unstable**, while SAE<sub>e2e+ds</sub> and local features are seed-stable
  and partially aligned with each other.
- **Interpretability preserved:** automated interpretability scores (GPT-4 explain / GPT-3.5
  predict) are ≥ local SAEs for e2e+ds at matched L0 or matched CE; qualitative Neuronpedia
  dashboards released for selected GPT-2 Small runs.

## Methodology

- **Architecture:** ReLU encoder + unit-norm decoder dictionary on residual-stream activations
  (GPT-2 Small layers 2/6/10; TinyStories-1M mid-network); dictionary width fixed at 60× residual
  dim (46 080 for GPT-2 Small d=768); L1 sparsity coefficient λ swept for Pareto curves.
- **Losses:** (i) SAE<sub>local</sub> — MSE(input, reconstruction) + L1; (ii) SAE<sub>e2e</sub> —
  KL(ŷ‖y) after replacing a<sup>(l)</sup> with SAE output and freezing the LM + L1;
  (iii) SAE<sub>e2e+ds</sub> — same KL + L1 + β-weighted sum of MSE at all layers after insertion.
- **Data / scale:** ~400k OpenWebText sequences (ctx 1024) for GPT-2 Small; metrics CE-loss
  increase, L0, alive features (≥1 fire in 500k tokens), downstream MSE, auto-interp on ~200
  features per SAE.
- **Controls:** learning-rate selection for Pareto optimality; extra local-SAE compute (larger
  dict / more tokens) does not close the gap; code + WandB + Neuronpedia + HF weights released
  (`ApolloResearch/e2e_sae`).

## Related

- extends [[2023-bricken-towards-monosemanticity]] — keeps overcomplete sparse dictionary learning, but swaps local MSE for end-to-end KL so capacity tracks *network* performance rather than activation fidelity alone
- benchmarks [[2025-gao-scaling-evaluating-saes]] — complementary SAE-quality agenda (TopK scaling / CE proxies); e2e makes the CE/KL proxy the *training* objective (open PR, grey until merged)
- applies [[2025-marks-sparse-feature-circuits]] — motivation cites residual-error-mediated circuits; e2e aims to shrink that unexplained residual by training for output faithfulness (open PR, grey until merged)
- introduces [[end-to-end-sae]] — KL(+downstream MSE) training that selects functionally important SAE features
- applies [[sparse-autoencoder-dictionary-learning]] — same weak dictionary-learning SAE skeleton; changes the reconstruction target from local activations to model behavior
- applies [[monosemantic-features-vs-polysemantic-neurons]] — asks which monosemantic candidates actually matter for computation, not only for reconstructing activations
- [[Sources MOC]]
- [[Autoencoder MOC]]
