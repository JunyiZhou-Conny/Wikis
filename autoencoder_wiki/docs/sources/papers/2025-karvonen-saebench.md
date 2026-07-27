---
title: "SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability"
type: source
status: done
date: 2026-07-27
source_kind: paper
tier: A
venue: "ICML"
year: 2025
authors: ["Karvonen", "Rager", "Lin", "Tigges", "Bloom", "Chanin", "Lau", "Farrell", "McDougall", "Ayonrinde", "Till", "Wearden", "Conmy", "Marks", "Nanda"]
approx_citations: 74
doi: "10.48550/arXiv.2503.09532"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/sparse-autoencoder
  - method/autoencoder
---

# SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability

Karvonen, Rager, Lin, Tigges, Bloom, Chanin, Lau, Farrell, McDougall, Ayonrinde, Till,
Wearden, Conmy, Marks & Nanda, *ICML* 2025 (PMLR 267:29223–29264; arXiv Mar 2025). The
canonical **multi-metric SAE evaluation suite** — shows that sparsity–fidelity proxy gains do
**not** reliably predict downstream interpretability or disentanglement.

## Summary

Sparse autoencoders have become the default dictionary-learning tool for LM interpretability, and
a wave of architectural variants (TopK, BatchTopK, Gated, JumpReLU, Matryoshka, …) all compete
primarily on the unsupervised **sparsity–reconstruction** frontier. SAEBench argues that frontier
is necessary but insufficient: without ground-truth feature labels, progress should be scored on
what practitioners actually care about — concept detection, interpretability, reconstruction
fidelity, and feature disentanglement. The paper ships eight metrics, evaluates **>200** open
SAEs across seven architectures × widths × sparsities on Gemma-2-2B and Pythia-160M, and
releases interactive results on Neuronpedia.

## Key claims / results

- **Proxy ≠ practical:** rankings on the sparsity–fidelity curve often disagree with rankings on
  absorption, SCR, sparse probing, RAVEL, and TPP.
- **Matryoshka stands out:** Matryoshka BatchTopK slightly underperforms TopK/BatchTopK on proxy
  metrics yet **wins** several concept-detection / disentanglement metrics in the usual
  \(L_0\in[40,200]\) regime, and is the only architecture that **improves** disentanglement as
  dictionary width scales 4k→65k (others show inverse scaling, attributed to feature splitting /
  absorption).
- **ReLU baseline lags:** classic L1-ReLU is beaten on 5/8 metrics (loss recovered, absorption,
  SCR, RAVEL, TPP), matching prior architecture papers.
- **Task-dependent sparsity:** no single \(L_0\) is optimal — lower \(L_0\) helps human/auto
  interpretability; higher \(L_0\) helps reconstruction, RAVEL, TPP, and reduces absorption;
  moderate \(L_0\in[50,150]\) is a reasonable compromise.
- **Training plateaus early:** many metrics reach most of their score by ~50M of 500M training
  tokens, with slower gains thereafter.
- **Open suite:** ≥200 SAEs (4k/16k/65k × many sparsities; also Gemma Scope widths in appendix)
  plus a one-script reproducible eval harness.

## Methodology

- **Four capability axes / eight metrics:** concept detection (Sparse Probing, Feature
  Absorption), interpretability (LLM autointerp judge), reconstruction (Loss Recovered +
  \(L_0\)), feature disentanglement (Unlearning, SCR, TPP, RAVEL).
- **Novel / adapted metrics:** SCR and TPP use **zero-ablation** completeness/isolation tests
  (stronger than steering); Absorption extended for partial / multi-latent absorption; Unlearning
  steers bio forget-set latents while checking MMLU retain.
- **Subjects:** residual stream, Gemma-2-2B layer 12 and Pythia-160M layer 8; widths 4k/16k/65k;
  \(L_0\) swept far beyond the usual 20–200 band (up to ~1000) to expose sparsity trade-offs.
- **Architectures compared:** ReLU, TopK, BatchTopK, Gated, JumpReLU, P-Annealing, Matryoshka
  BatchTopK (trained with `dictionary_learning`).
- **Practitioner guidance:** always compare across a sparsity sweep with matched baselines;
  report Pareto fronts on *target* metrics, not only MSE vs \(L_0\).

## Related

- extends [[2023-bricken-towards-monosemanticity]] — moves from “SAEs yield monosemantic features” to a standardized multi-metric bake-off across SAE recipes
- extends [[2006-hinton-deep-autoencoder]] — keeps reconstructive AE evaluation, but treats reconstruction fidelity as only one of four capability axes
- introduces [[sae-proxy-vs-downstream-evaluation]] — unsupervised sparsity–fidelity gains need not predict interpretability / disentanglement
- applies [[sparse-autoencoder-dictionary-learning]] — evaluates overcomplete sparse dictionaries as the shared SAE substrate
- applies [[monosemantic-features-vs-polysemantic-neurons]] — concept detection and autointerp score whether latents behave as monosemantic units
- benchmarks [[2023-bricken-towards-monosemanticity]] — ReLU L1 SAE is the shared baseline architecture in the suite
- [[Sources MOC]]
- [[Autoencoder MOC]]
