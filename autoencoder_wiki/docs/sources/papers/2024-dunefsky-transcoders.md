---
title: "Transcoders Find Interpretable LLM Feature Circuits"
type: source
status: done
date: 2026-08-02
source_kind: paper
tier: A
venue: "NeurIPS"
year: 2024
authors: ["Dunefsky", "Chlenski", "Nanda"]
approx_citations: 20
doi: "10.52202/079017-0768"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/sparse-autoencoder
  - method/autoencoder
---

# Transcoders Find Interpretable LLM Feature Circuits

Dunefsky, Chlenski, Nanda, *NeurIPS* 2024. Introduces **MLP transcoders** — wide, sparsely
activating replacements for dense MLP sublayers — so feature-level circuit analysis through MLPs
factorizes into **input-invariant** (weight) and **input-dependent** (activation) terms.

## Summary

SAE features help with polysemantic MLP neurons, but they are typically dense mixtures of many
neurons, so tracing pre-MLP → post-MLP feature effects either explodes into huge circuits or only
describes a single input. Transcoders approximate each MLP as a wider one-hidden-layer ReLU net
trained to match **MLP outputs** with an L1 sparsity penalty. That architecture makes pairwise
feature attributions (and OV-mediated paths through attention) split into a decoder·encoder
weight term (global) times an earlier feature activation (local). The paper shows transcoders
match or beat SAEs on sparsity / CE faithfulness / blind interpretability up to Pythia-1.4B, then
uses the circuit tools for blind feature reverse-engineering and a re-analysis of GPT-2-small's
"greater-than" circuit.

## Key claims / results

- **Input-invariant factorization:** attribution of transcoder feature \(i\) at layer \(l\) to
  feature \(i'\) at \(l'>l\) is
  \(z^{(l,i)}_{\mathrm{TC}}(x)\cdot(f^{(l,i)}_{\mathrm{dec}}\cdot f^{(l',i')}_{\mathrm{enc}})\) —
  SAEs cannot isolate an analogous input-invariant MLP map because \(\partial y/\partial z\) stays
  input-dependent through the real MLP nonlinearity.
- **Parity with SAEs:** on GPT-2-small, Pythia-410M, and Pythia-1.4B, transcoder Pareto frontiers
  for mean \(L_0\) vs CE loss when substituting the MLP equal or beat matched SAEs (gap widens on
  larger models in their sweeps); a 50+50 blind max-activating-example rating finds transcoder
  features ~as interpretable as SAE features.
- **Blind circuit reverse-engineering:** greedy path search + de-embeddings recover feature
  semantics (e.g. semicolon-in-parenthetical-citation) without reading prompt tokens — including
  restricted studies that forbid input-dependent MLP0 cues.
- **Greater-than circuit:** MLP10 transcoder features, driven via attention head 9.1 from
  two-digit-year MLP0 features, give a sparser description than MLP10 neurons on Hanna et al.'s
  mean probability-difference metric; a few high-variance year-range features (plus DLA /
  de-embedding alignment) approximate the behavior.
- **De-embeddings:** \(W_E^\top f_{\mathrm{enc}}\) ranks vocabulary tokens by direct contribution,
  yielding input-invariant feature labels (e.g. Polish-surname suffixes).

## Methodology

- **Architecture:** \(z=\mathrm{ReLU}(W_{\mathrm{enc}}x+b_{\mathrm{enc}})\),
  \(\mathrm{TC}(x)=W_{\mathrm{dec}}z+b_{\mathrm{dec}}\); loss
  \(\|\mathrm{MLP}(x)-\mathrm{TC}(x)\|_2^2+\lambda_1\|z\|_1\).
- **Circuits:** recursive greedy top-\(k\) paths using feature–feature attributions and
  attention-OV mediated scores (QK scores treated as fixed); merge paths into an attributed
  subgraph.
- **Eval:** OpenWebText (~3.2M tokens) for \(L_0\) and CE delta vs clean / mean-ablated MLP;
  blind interpretability on Pythia-410M layer 15; case studies on GPT-2-small (incl. greater-than
  prompts "The war lasted from 17YY to 17").
- **Models:** GPT-2-small, Pythia-410M, Pythia-1.4B; \(\lambda_1\) swept separately for SAEs vs
  transcoders.

## Related

- extends [[2023-bricken-towards-monosemanticity]] — keeps sparse overcomplete dictionary learning, but trains to **predict MLP outputs** (not reconstruct activations) so circuits through MLPs become weight-readable
- contrasts [[2006-hinton-deep-autoencoder]] — overcomplete sparse MLP *replacement* for interpretability vs compressive bottleneck AE for representation learning
- introduces [[mlp-transcoder]] — sparse wide MLP approximation enabling input-invariant feature circuits
- applies [[sparse-autoencoder-dictionary-learning]] — same ReLU+L1 weak dictionary machinery, different faithfulness target (MLP-out vs autoencode)
- applies [[monosemantic-features-vs-polysemantic-neurons]] — transcoder features as the circuit vocabulary through MLP sublayers
- [[Sources MOC]]
- [[Autoencoder MOC]]
