---
title: Feature absorption in sparse autoencoders
type: concept
status: done
date: 2026-08-08
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2025-chanin-feature-absorption]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# Feature absorption in sparse autoencoders

**Feature absorption** is when a general SAE latent that *looks* monosemantic fails to fire on
some positives, because a more specific (often token-aligned) latent has merged in the parent
direction and fires instead — buying sparsity under hierarchical co-occurrence.

## Why it matters / where it shows up

Bricken et al. ([[2023-bricken-towards-monosemanticity]]) already noted **feature splitting** as
width grows (coarse → fine families). Absorption ([[2025-chanin-feature-absorption]]) is the
failure mode: the parent latent develops **holes**, so dashboard interpretability and
single-latent classifiers overstate coverage. That bites sparse feature circuits and any use of
SAE latents as monitors. Later fixes (e.g. Matryoshka nested prefixes) target this metric
directly.

## Details

- **Hierarchy:** child ⇒ parent (e.g. token “short” ⇒ “starts with S”). Sparsity prefers one
  active latent over two → absorb parent into child, disable parent on those tokens.
- **Signature:** high-precision / incomplete-recall “main” latent + absorbing latent with small
  probe alignment but large activation × ablation on the hole tokens.
- **Not all splits:** uppercase vs lowercase letter latents can be benign splits; absorption is
  specifically the gerrymandered false-negative pattern.
- **Mitigations (open):** nested multi-prefix reconstruction, structured/group sparsity,
  Meta-SAEs / attribution dictionary learning — none assumed solved here.

## Related

- introduces [[2025-chanin-feature-absorption]] — NeurIPS 2025 Oral that defines, proves, and measures absorption
- background-for [[2023-bricken-towards-monosemanticity]] — feature splitting / width-as-resolution is the parent phenomenon absorption pathologizes
- applies [[sparse-autoencoder-dictionary-learning]] — absorption is an incentive failure of sparse dictionary objectives
- applies [[monosemantic-features-vs-polysemantic-neurons]] — absorption breaks the “one latent ≈ one concept” reading even when max-acts look clean
- background-for [[2025-bussmann-matryoshka-saes]] — Matryoshka SAEs report large drops in this paper’s absorption rate (open PR, grey until merged)
