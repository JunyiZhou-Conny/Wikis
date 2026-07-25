---
title: "Sparse Feature Circuits: Discovering and Editing Interpretable Causal Graphs in Language Models"
type: source
status: done
date: 2026-07-25
source_kind: paper
tier: A
venue: "ICLR"
year: 2025
authors: ["Marks", "Rager", "Michaud", "Belinkov", "Bau", "Mueller"]
approx_citations: 400
doi: "10.48550/arXiv.2403.19647"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/sparse-autoencoder
  - method/autoencoder
---

# Sparse Feature Circuits: Discovering and Editing Interpretable Causal Graphs in Language Models

Marks, Rager, Michaud, Belinkov, Bau, Mueller, *ICLR* 2025 (Oral). Shows how to turn
**SAE features** into **causally implicated circuits** — sparse, human-interpretable graphs that
explain LM behaviors and support editing (SHIFT) without disambiguating labels.

## Summary

Prior circuit work localizes behavior to polysemantic heads or neurons; SAE work recovers
monosemantic features but stops at the dictionary. This paper joins the two: treat SAE latents
(and reconstruction errors) as nodes in the LM computation graph, score them with approximate
indirect effects (attribution patching / integrated gradients), and keep edges above a threshold.
The resulting **sparse feature circuits** are more faithful and complete per node than neuron
circuits on subject–verb agreement, enable **SHIFT** (human-judged ablation of task-irrelevant
features to debias a classifier), and scale to thousands of unsupervised behavior clusters.

## Key claims / results

- **Feature circuits beat neuron circuits on faithfulness/completeness:** on Pythia-70M /
  Gemma-2-2B subject–verb agreement, ~100 / ~500 feature nodes explain most task performance,
  vs ~1500 / ~50000 neurons for half; ablating a few circuit nodes (even leaving SAE errors)
  collapses the task.
- **SAE errors are first-class nodes:** residual/MLP/attn reconstruction residuals stay in the
  graph so unexplained variance is not silently ignored.
- **SHIFT debiasing without balanced labels:** on Bias-in-Bios (gender perfectly predictive of
  profession in training), ablating human-judged irrelevant SAE features nearly removes gender
  dependence; optional retrain on the *same ambiguous* data restores profession accuracy —
  random feature ablation and neuron-based SHIFT fail.
- **Unsupervised scale:** cluster Pile next-token behaviors (Michaud-style), then auto-discover
  a feature circuit per cluster — thousands of circuits at feature-circuits.xyz, including
  succession/induction-style mechanisms without hand-curated tasks.
- **Case study interpretability:** agreement-across-RC circuits show noun-number detectors,
  PP/RC boundary features, and verb-form discriminators (plus Gemma NP number trackers) as
  readable causal pathways.

## Methodology

- **SAEs:** Bricken-style ReLU+L1 SAEs at every Pythia-70M sublayer (attn, MLP, residual,
  embeddings; width 64×); Gemma Scope JumpReLU SAEs on Gemma-2-2B (width 8×).
- **Attribution:** view features \(f_i\) and errors \(\epsilon\) as graph nodes; score nodes/edges
  by approximate IE (attribution patching; integrated gradients where AtP underestimates early
  layers); threshold \(T_N\), \(T_E\); aggregate by template position or sum-over-tokens.
- **Eval:** human interpretability ratings; faithfulness \(m(C)-m(\emptyset)\) / \(m(M)-m(\emptyset)\)
  and completeness via complement; held-out agreement pairs; SHIFT on Bias-in-Bios ambiguous vs
  balanced sets with Neuronpedia-aided feature labeling.
- **Unsupervised pipeline:** embed \((x_i,y_i)\) contexts (gradients / SAE signals), cluster, run
  zero-ablation circuit discovery with \(m=-\log P(y_i|x_i)\).

## Related

- extends [[2023-bricken-towards-monosemanticity]] — moves from SAE dictionary learning for monosemantic features to *causal graphs* over those features (plus SAE errors)
- extends [[2006-hinton-deep-autoencoder]] — reconstructive AE skeleton retained inside SAEs, then wired into IE-scored circuits rather than used as a compressive bottleneck
- introduces [[sparse-feature-circuits]] — SAE latents as circuit nodes with approximate indirect-effect discovery and SHIFT editing
- applies [[sparse-autoencoder-dictionary-learning]] — Bricken-style and Gemma Scope dictionaries as the fine-grained units of analysis
- applies [[monosemantic-features-vs-polysemantic-neurons]] — feature circuits vs neuron circuits as the unit-of-analysis bake-off on agreement and SHIFT
- [[Sources MOC]]
- [[Autoencoder MOC]]
