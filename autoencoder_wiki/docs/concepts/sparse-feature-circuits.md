---
title: Sparse feature circuits
type: concept
status: done
date: 2026-07-25
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2025-marks-sparse-feature-circuits]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# Sparse feature circuits

A **sparse feature circuit** is a causally implicated subgraph whose nodes are
**SAE features** (and usually SAE reconstruction errors), not polysemantic neurons or attention
heads — discovered by scoring approximate indirect effects on a behavior metric.

## Why it matters / where it shows up

SAEs give interpretable dictionary atoms ([[2023-bricken-towards-monosemanticity]]); classical
circuits explain behavior but on hard-to-read units. Sparse feature circuits
([[2025-marks-sparse-feature-circuits]]) combine both: fine-grained, human-labelable nodes that
still support faithfulness/completeness checks and downstream edits (SHIFT).

## Details

- **Nodes:** SAE feature activations \(f_i\) at (token, layer, site), plus error residuals
  \(\epsilon\) so unexplained variance stays visible.
- **Discovery:** approximate IE via attribution patching or integrated gradients on clean/patch
  (or zero-ablation) pairs; keep nodes/edges above thresholds; aggregate across templates or
  positions.
- **Why not neurons:** crowd ratings and faithfulness curves favor features; SHIFT needs units a
  human can judge as task-irrelevant.
- **Downstream:** inspect agreement mechanisms; ablate spurious features without balanced labels;
  unsupervised cluster→circuit pipelines at corpus scale.

## Related

- introduces [[2025-marks-sparse-feature-circuits]] — ICLR 2025 Oral method + SHIFT + unsupervised circuit scale-up
- background-for [[2023-bricken-towards-monosemanticity]] — SAE monosemantic features that become the circuit vocabulary
- applies [[sparse-autoencoder-dictionary-learning]] — dictionaries supply the node set
- applies [[monosemantic-features-vs-polysemantic-neurons]] — circuits inherit the “features over neurons” bet
