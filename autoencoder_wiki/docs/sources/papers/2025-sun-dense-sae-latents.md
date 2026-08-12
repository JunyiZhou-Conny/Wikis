---
title: "Dense SAE Latents Are Features, Not Bugs"
type: source
status: done
date: 2026-08-12
source_kind: paper
tier: A
venue: "NeurIPS"
year: 2025
authors: ["Sun", "Stolfo", "Engels", "Wu", "Rajamanoharan", "Sachan", "Tegmark"]
approx_citations: 20
doi: "10.52202/085713-4686"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/sparse-autoencoder
  - method/autoencoder
---

# Dense SAE Latents Are Features, Not Bugs

Sun, Stolfo, Engels, Wu, Rajamanoharan, Sachan & Tegmark, *NeurIPS* 2025 (arXiv
2506.15679). Shows that **high-density SAE latents** (activate on ≳10% of tokens) are not
training junk: they track intrinsic residual-stream subspaces with geometric structure and
interpretable functional roles.

## Summary

SAEs are meant to recover *sparse* monosemantic features, yet a large fraction of latents fire
densely and look hard to interpret from max-activating examples alone. Using Gemma Scope
JumpReLU SAEs (plus TopK ablations on Gemma 2 2B / GPT-2 / LLaMA), the authors show dense
latents (i) reappear from a specific residual subspace rather than optimizer artifacts, (ii) form
**antipodal pairs** that reconstruct a single line, and (iii) admit a taxonomy — position tracking,
context binding, \(W_U\) nullspace / entropy regulation, alphabet / letter-output, part-of-speech,
and first-PC reconstruction — that shifts from structural signals early to output-oriented signals
near the unembedding.

## Key claims / results

- **Intrinsic, not artifactual:** ablating the dense-latent subspace before retraining nearly
  eliminates new dense latents; ablating a matched sparse subspace does not. Longer training
  does not wash them out; GPT-2 and LLaMA 3.2 replicate.
- **Antipodal geometry:** dense latents pair with near-opposite encoder/decoder vectors
  (antipodality score ≫ sparse latents). An AbsoluteTopK SAE (signed activations) removes the
  pairs — the dictionary was spending two ReLU units on one line.
- **Taxonomy of dense roles:** position (sentence / paragraph / context distance), context-binding
  “registers” that switch with topic and steer mid-layer completions in-context, nullspace latents
  aligned with the last singular vectors of \(W_U\) that modulate output entropy via RMSNorm,
  alphabet latents promoting shared initial letters, meaningful-word / POS latents, and PCA
  latents along the first residual principal component.
- **Layer trajectory:** dense count spikes just before unembedding; early layers favor structural
  (position) signals, middle layers semantic/context-binding, late layers output-oriented
  (alphabet, nullspace/entropy).
- **Implication:** high activation density is not a failure of the SAE objective when the *model*
  stores always-on mechanistic signals; interpretability should treat dense subspaces as features,
  not discard them as noise.

## Methodology

- **Primary SAEs:** Gemma Scope JumpReLU residual SAEs on Gemma 2 2B across layers; densities
  from Neuronpedia. Supplemental TopK SAEs trained on ~1B OpenWebText tokens for ablation /
  AbsoluteTopK geometry; densities on 100M C4 tokens. Density threshold: activate on >0.1 of
  tokens unless noted.
- **Subspace ablation (§3.1):** identify dense (vs matched sparse) decoder subspace at layer 25;
  zero-ablate it in activations; retrain SAEs at \(d_{\mathrm{sae}}\in\{16384,32768\}\); compare density
  histograms.
- **Antipodality score:** \(s_i=\max_{j\neq i}\mathrm{sim}(W^{\mathrm{enc}}_i,W^{\mathrm{enc}}_j)\cdot\mathrm{sim}(W^{\mathrm{dec}}_i,W^{\mathrm{dec}}_j)\);
  correlate with density; AbsoluteTopK control removes pairs.
- **Taxonomy tools:** Spearman ρ of residual projection onto decoder vs distance to period /
  newline / BOS; LLM-judged steering flips for context-binding pairs; \(\alpha_k\) fraction of
  encoder norm in last-\(k\) left singular vectors of \(W_U\) plus entropy ablation with/without
  frozen RMSNorm; letter-fraction of top promoted tokens; POS / PCA alignments.

## Related

- extends [[2023-bricken-towards-monosemanticity]] — same SAE-for-features agenda; reframes the leftover *dense* dictionary mass as meaningful residual signals rather than failed sparsity
- applies [[2024-lieberum-gemma-scope]] — primary empirical substrate is the Gemma Scope residual JumpReLU suite (open PR, grey until merged)
- benchmarks [[2024-rajamanoharan-jumprelu-saes]] — JumpReLU denseness is the phenomenon under study; AbsoluteTopK / TopK ablations probe the activation constraint (open PR, grey until merged)
- introduces [[dense-sae-latents]] — high-frequency SAE units as intrinsic, antipodal, functionally typed residual features
- applies [[sparse-autoencoder-dictionary-learning]] — overcomplete sparse AE on frozen residual activations is the object of study
- applies [[monosemantic-features-vs-polysemantic-neurons]] — challenges “only sparse latents count” by showing dense directions can be mechanistic features (position, entropy, context registers)
- [[Sources MOC]]
- [[Autoencoder MOC]]
