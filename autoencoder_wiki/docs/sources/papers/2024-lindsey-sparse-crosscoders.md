---
title: "Sparse Crosscoders for Cross-Layer Features and Model Diffing"
type: source
status: done
date: 2026-07-31
source_kind: paper
tier: A
venue: "Transformer Circuits Thread (Anthropic)"
year: 2024
authors: ["Lindsey", "Templeton", "Marcus", "Conerly", "Batson", "Olah"]
approx_citations: 55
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

# Sparse Crosscoders for Cross-Layer Features and Model Diffing

Lindsey, Templeton, Marcus, Conerly, Batson & Olah (Anthropic), *Transformer Circuits Thread*,
Oct 2024. Introduces **sparse crosscoders** — dictionary learners that read and write **multiple
layers (or models)** at once — so features can be shared across depth and used for **model
diffing**.

## Summary

Single-layer sparse autoencoders miss two structure problems: features that live in
**cross-layer superposition**, and the same residual feature reappearing as duplicates at every
layer. Crosscoders generalize SAEs (and transcoders): feature activations sum encoder
contributions from several activation sites, and each site gets its own decoder reconstruction
plus an L1 penalty weighted by the sum of per-site decoder norms. That yields shared
cross-layer features, causal variants for circuit simplification, and — when sites are two
models — a trimodal split into base-only, shared, and finetune-only features on Claude 3 Sonnet.

## Key claims / results

- **Cross-layer features beat per-layer SAEs on dictionary efficiency:** for a fixed total feature
  count, a global acausal crosscoder on all residual layers of an 18-layer model gets lower
  eval loss than separate per-layer SAEs; on whole-model (MSE, L0) it is dramatically less
  redundant. Training FLOPS efficiency still favors per-layer SAEs (~2× at large budgets).
- **Decoder geometry:** most features peak in one layer and decay; directions are stabler than
  chance but still **drift** across layers, so identity is about co-activation, not a fixed
  direction (contrast Yun et al.–style shared dictionaries).
- **Pre/post-MLP crosscoders** (encode only pre-MLP; decode pre + MLP write) show a clear
  trimodal decoder-norm split: pre-only, shared, and newly computed post-only features.
- **Model diffing:** a 1M-feature crosscoder on middle-layer residuals of Claude 3 Sonnet vs its
  base model separates ~4–5k exclusive features per model from shared ones; exclusive examples
  include refusal / dangerous-request, code-review, and self-question features on the finetune,
  plus roleplay / smartphone-assistant features on the base. Many exclusives remain hard to
  interpret.
- **Scale×layer NMF:** jointly crosscoding three model sizes × ten layers suggests early/late
  structure is shared across scale, while **middle-layer** representations diverge as models grow.

## Methodology

- **Core loss:** reconstruct each site \(a^l\) from shared ReLU features
  \(f=\mathrm{ReLU}(\sum_l W^l_{\mathrm{enc}}a^l+b_{\mathrm{enc}})\); sparsity is
  \(\sum_i f_i\sum_l\|W^l_{\mathrm{dec},i}\|\) (L1-of-norms) so losses compare to summed
  per-layer SAEs and surface site-specific features (L2-of-norms tends to force everything shared).
- **Variants:** acausal global; locally masked “convolutional”; weakly causal (encode layer \(i\),
  decode \(i\) and later); strictly causal cross-layer transcoders on MLP outputs; pre/post-MLP
  masked crosscoders; cross-**model** sites for diffing.
- **Experiments:** FLOPS/feature sweeps vs per-layer SAEs on an 18-layer LM; qualitative
  decoder-norm and cosine-drift plots; Sonnet finetune diff (1M features); NMF on
  (layer, scale) decoder-norm vectors across three model sizes.
- Authors mark the note as a **research update** (lab-meeting rigor), not a full paper — still
  the canonical Anthropic introduction of the method.

## Related

- extends [[2023-bricken-towards-monosemanticity]] — same sparse dictionary agenda, but joint encode/decode across layers or models instead of one MLP site
- extends [[2006-hinton-deep-autoencoder]] — reconstructive AE skeleton retained; overcomplete multi-site sparse code replaces a compressive bottleneck
- introduces [[sparse-crosscoder]] — multi-site sparse dictionary for cross-layer features and model diffing
- applies [[sparse-autoencoder-dictionary-learning]] — SAE loss generalized with per-site encoders/decoders and L1-of-norms sparsity
- applies [[monosemantic-features-vs-polysemantic-neurons]] — seeks shared monosemantic features across depth / finetunes, not neuron-aligned units
- [[Sources MOC]]
- [[Autoencoder MOC]]
