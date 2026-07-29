---
title: Matryoshka sparse autoencoder
type: concept
status: done
date: 2026-07-29
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2025-bussmann-matryoshka-saes]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# Matryoshka sparse autoencoder

A **Matryoshka SAE** trains one sparse autoencoder with a sum of reconstruction losses over
**nested dictionary prefixes**: the first \(m_1\) latents must reconstruct alone, then the first
\(m_2\), and so on up to full width. Early latents are pressured to stay general; later latents
specialize without absorbing the parent.

## Why it matters / where it shows up

Classic SAEs ([[2023-bricken-towards-monosemanticity]]) unlock monosemantic features, but flat
sparsity + large width yields **feature splitting / absorption** — high-level concepts fragment
or develop holes. Matryoshka SAEs ([[2025-bussmann-matryoshka-saes]]) treat that as an objective
bug: nested prefixes keep multi-level features in one dictionary so practitioners need not sweep
many widths just to retain coarse concepts.

## Details

- **Nested prefixes \(M\):** fixed (e.g. 2k→65k) or randomly sampled per batch; each prefix has
  its own MSE term on the shared encoder/decoder.
- **Typical stack:** BatchTopK (or ReLU) sparsity on top of the Matryoshka reconstruction sum;
  AuxK-style dead-latent helpers optional.
- **Trade-off:** slightly worse raw reconstruction / FVU than plain BatchTopK; often comparable
  LM CE when spliced back; large wins on absorption, SCR/TPP, and width scaling.
- **Not a new nonlinearity:** the contribution is the **multi-scale reconstruction constraint**,
  not a new encoder gate (contrast JumpReLU / Gated SAE).

## Related

- introduces [[2025-bussmann-matryoshka-saes]] — ICML 2025 paper that defines and evaluates Matryoshka SAEs
- background-for [[2023-bricken-towards-monosemanticity]] — L1-ReLU SAE success that Matryoshka builds on and repairs at scale
- applies [[sparse-autoencoder-dictionary-learning]] — same overcomplete sparse dictionary substrate with nested-prefix regularization
- applies [[monosemantic-features-vs-polysemantic-neurons]] — keeps parent-level monosemantic features usable alongside fine specialists
