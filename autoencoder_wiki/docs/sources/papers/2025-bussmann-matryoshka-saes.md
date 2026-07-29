---
title: "Learning Multi-Level Features with Matryoshka Sparse Autoencoders"
type: source
status: done
date: 2026-07-29
source_kind: paper
tier: A
venue: "ICML"
year: 2025
authors: ["Bussmann", "Nabeshima", "Karvonen", "Nanda"]
approx_citations: 127
doi: "10.48550/arXiv.2503.17547"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/sparse-autoencoder
  - method/autoencoder
---

# Learning Multi-Level Features with Matryoshka Sparse Autoencoders

Bussmann, Nabeshima, Karvonen & Nanda, *ICML* 2025 (PMLR 267:6077–6101; arXiv Mar 2025).
Introduces **Matryoshka SAEs** — nested dictionary prefixes trained to reconstruct independently —
so large sparse autoencoders keep high-level features instead of absorbing them into specialists.

## Summary

Standard SAE training pairs reconstruction with a flat sparsity objective. As dictionary width
grows, that objective pushes **feature splitting**, **feature absorption** (general latents with
systematic holes where specialists fire), and **feature composition**. Matryoshka SAEs borrow
Matryoshka Representation Learning: one shared encoder/decoder, but the loss sums reconstruction
over a sequence of nested prefixes \(M = m_1 < \cdots < m_n\), so early latents must reconstruct
without later ones. On a hierarchical toy model, TinyStories, and Gemma-2-2B residual SAEs
(BatchTopK + fixed prefixes), Matryoshka cuts absorption/splitting, improves concept isolation
metrics, and scales more cleanly with width — at a mild reconstruction cost.

## Key claims / results

- **Nested prefixes enforce hierarchy:** early latents learn general concepts; later latents
  specialize without absorbing the parent — unlike vanilla SAEs of the same width.
- **Toy + TinyStories evidence:** Matryoshka recovers parent/child ground-truth directions; a
  “female tokens” latent keeps coverage when specialized name latents appear, whereas a larger
  vanilla SAE develops absorption holes.
- **Gemma-2-2B (layer 12 residual, \(D=65{,}536\), prefixes
  \(\{2\mathrm{k},6\mathrm{k},14\mathrm{k},30\mathrm{k},65\mathrm{k}\}\)):** at \(L_0=40\),
  absorption rate drops from ~0.49 (BatchTopK) to ~0.05; first-letter concepts need ~1 latent vs
  ~3 under BatchTopK.
- **Downstream > proxy:** slightly worse variance explained, but comparable CE when spliced back
  into the LM; strong gains on SCR / TPP and better sparse probing at lower sparsities; lower
  max decoder cosine similarity (less composition).
- **Scales with width:** across 4k / 16k / 65k, Matryoshka metrics improve or hold while other
  architectures often degrade — arguing against “train many widths and pick.”

## Methodology

- **Architecture:** shared encoder + decoder; activation is BatchTopK for LM experiments (ReLU
  for the toy); inference uses a calibrated global threshold approximating batch sparsity \(K\).
- **Loss:** \(\sum_{m\in M}\|x - \hat{x}_{0:m}\|_2^2\) (+ Gao-style AuxK when used); fixed-prefix
  \(M\) slightly beats random-prefix sampling on Gemma evals.
- **Training:** Adam \(3\times10^{-4}\), batch 2048, ~500M Pile tokens on Gemma-2-2B residual
  stream layer 12; \(L_0\in\{20,40,80,160,320\}\); ~50% longer train with five nested prefixes.
- **Eval:** SAEBench-style suite — variance explained, CE when reconstructing into the LM,
  absorption/splitting (first-letter probes), sparse probing (35 binary tasks), SCR, TPP,
  decoder similarity, autointerp (gpt-4o-mini).

## Related

- extends [[2023-bricken-towards-monosemanticity]] — same SAE-for-monosemanticity agenda, but adds nested multi-scale reconstruction so feature splitting/absorption do not erase high-level latents as width grows
- extends [[2006-hinton-deep-autoencoder]] — keeps reconstructive AE training, but replaces a single bottleneck code with an overcomplete sparse dictionary constrained at multiple nested widths
- introduces [[matryoshka-sae]] — nested dictionary prefixes as a training-time hierarchy for sparse autoencoders
- applies [[sparse-autoencoder-dictionary-learning]] — overcomplete sparse dictionary learning on frozen LM activations, with an extra multi-prefix reconstruction regularizer
- applies [[monosemantic-features-vs-polysemantic-neurons]] — targets reliable general (parent) features rather than only fine-grained monosemantic specialists
- [[Sources MOC]]
- [[Autoencoder MOC]]
