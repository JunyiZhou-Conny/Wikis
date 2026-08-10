---
title: "Efficient Dictionary Learning with Switch Sparse Autoencoders"
type: source
status: done
date: 2026-08-10
source_kind: paper
tier: A
venue: "ICLR"
year: 2025
authors: ["Mudide", "Engels", "Michaud", "Tegmark", "Schroeder de Witt"]
approx_citations: 25
doi: "10.48550/arXiv.2410.08201"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/sparse-autoencoder
  - method/autoencoder
---

# Efficient Dictionary Learning with Switch Sparse Autoencoders

Mudide, Engels, Michaud, Tegmark & Schroeder de Witt, *ICLR* 2025 (Poster; arXiv
2410.08201). Introduces **Switch SAEs** — TopK expert SAEs behind a Switch router — so
dictionary width can grow without paying a dense encoder FLOP/memory tax on every activation.

## Summary

Scaling SAEs to the feature inventory of frontier LMs is bottlenecked by the **dense encoder
forward pass** and by storing full latent pre-activations, even after TopK sparsity kernels
(Gao et al.). Switch SAEs borrow the Switch MoE layer: a lightweight router sends each
activation to **one** smaller expert TopK SAE. FLOP-matched Switch SAEs Pareto-dominate dense
TopK / Gated / ReLU SAEs on reconstruction vs sparsity; width-matched ones trade some MSE for
up to ~128× fewer FLOPs per token while staying competitive with ReLU. Features remain about
as auto-interpretable as TopK’s, at the cost of some **cross-expert duplication**.

## Key claims / results

- **Compute-efficient scaling:** at fixed training FLOPs (and fixed \(k=32\)), Switch SAEs with
  8–64 experts reach lower MSE than dense TopK; often ~1 OOM less compute for the same MSE.
- **FLOP-matched Pareto win:** with \(N\in\{2,4,8\}\) experts each as wide as the dense baseline
  (24 576 features), Switch SAEs dominate TopK, Gated, and ReLU on MSE and fraction-of-loss
  recovered across \(L_0 \in [8,128]\).
- **Width-matched trade-off:** same total features, \(N\in\{16,\ldots,128\}\) → ~\(N\times\) fewer
  FLOPs/activation; underperforms TopK but usually beats ReLU/Gated, especially at low \(L_0\).
- **Duplication explains capacity loss:** ~5–10% of decoder vectors have nearest-neighbor cosine
  \(>0.9\) once experts are used (0% for dense TopK); between-expert nearest-neighbor sims show
  moderate specialization, not identical clones.
- **Interpretability holds:** Juang-style detection auto-interp on FLOP-matched Switch features
  matches TopK; width-matched runs skew toward more frequent/duplicated features (higher TPR,
  lower TNR).
- **Site caveat:** works well on residual streams (GPT-2, Gemma-2 2B); weaker on MLP / attention
  outputs in the appendix suite.

## Methodology

- **Subject / data:** GPT-2 small residual stream at layer 8 (\(d=768\)); OpenWebText; 100K steps,
  batch 8192 (~820M tokens). Appendix: other GPT-2 layers/sites + Gemma-2 2B residual.
- **Architecture:** \(N\) bias-free TopK expert SAEs
  \(E_i(x)=W^{\mathrm{dec}}_i\,\mathrm{TopK}(W^{\mathrm{enc}}_i x)\); router
  \(p(x)=\mathrm{softmax}(W_{\mathrm{router}}(x-b_{\mathrm{router}}))\) picks
  \(i^\*=\arg\max_i p_i(x)\); output
  \(\hat x = p_{i^\*}(x)\,E_{i^\*}(x)(x-b_{\mathrm{pre}})+b_{\mathrm{pre}}\) so the router stays
  differentiable.
- **Loss:** reconstruction MSE + load-balancing aux
  \(\mathcal{L}_{\mathrm{aux}}=N\sum_i f_i P_i\) (Fedus-style), scaled as
  \(\mathcal{L}=\mathcal{L}_{\mathrm{recon}}+\alpha\,d\,\mathcal{L}_{\mathrm{aux}}\) with
  \(\alpha\approx 3\).
- **Baselines / eval:** ReLU (L1), Gated, TopK; metrics = MSE, \(L_0\), FLR under SAE patch-in,
  decoder nearest-neighbor duplication, t-SNE geometry, automated detection interpretability.

## Related

- extends [[2023-bricken-towards-monosemanticity]] — keeps SAE-for-monosemanticity, but replaces a single dense dictionary with MoE-routed expert SAEs for compute-limited scaling
- extends [[2025-gao-scaling-evaluating-saes]] — builds directly on TopK + Gao’s encoder/memory bottleneck diagnosis (open PR, grey until merged)
- benchmarks [[2024-rajamanoharan-gated-saes]] — FLOP-/width-matched Pareto comparisons include Gated SAEs as a dense baseline (open PR, grey until merged)
- introduces [[switch-sae-expert-routing]] — conditional computation over TopK expert SAEs via a Switch router
- applies [[sparse-autoencoder-dictionary-learning]] — still overcomplete sparse dictionary learning on frozen LM activations
- applies [[monosemantic-features-vs-polysemantic-neurons]] — checks that MoE routing does not destroy feature interpretability relative to dense TopK
- [[Sources MOC]]
- [[Autoencoder MOC]]
