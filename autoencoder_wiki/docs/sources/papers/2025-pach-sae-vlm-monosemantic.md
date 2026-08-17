---
title: "Sparse Autoencoders Learn Monosemantic Features in Vision-Language Models"
type: source
status: done
date: 2026-08-17
source_kind: paper
tier: A
venue: "NeurIPS"
year: 2025
authors: ["Pach", "Karthik", "Bouniot", "Belongie", "Akata"]
approx_citations: 5
doi: "10.52202/085713-3202"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - method/sparse-autoencoder
  - method/autoencoder
---

# Sparse Autoencoders Learn Monosemantic Features in Vision-Language Models

Pach, Karthik, Bouniot, Belongie & Akata, *NeurIPS* 2025 (arXiv:2504.02821). Extends
**sparse autoencoders** from language-model interpretability to **vision–language models**
(CLIP), with a vision **Monosemanticity Score (MS)** and CLIP-SAE steering of multimodal LLMs
(LLaVA) without touching the language model.

## Summary

SAEs are now a standard tool for unpacking polysemantic LLM activations into monosemantic
features. This paper asks the same question for VLMs: do SAEs trained on CLIP residual / CLS
activations yield clearer visual concepts than the raw neuron basis, and can those features
steer downstream multimodal generation? They define an activation-weighted pairwise image
similarity score (MS), show BatchTopK and Matryoshka BatchTopK SAEs raise monosemanticity
(even at expansion factor 1×), align Matryoshka hierarchy with iNaturalist taxonomy, and clamp
single vision-encoder SAE latents to steer LLaVA outputs toward discovered concepts.

## Key claims / results

- **MS tracks visual monosemanticity:** high-MS SAE neurons fire on near-duplicate concepts
  (e.g. koala close-ups); low-MS neurons fire across unrelated scenes — validated qualitatively
  and with a large human study aligning MS to perception.
- **SAEs beat the raw CLIP basis:** across layers \{11,17,22,23,last\} and expansion
  \(\varepsilon\in\{1,\ldots,64\}\), best-neuron MS rises and worst-neuron MS falls vs “No SAE”;
  ~90% of SAE units beat original neurons even at \(\varepsilon=1\), so sparsity (not only
  width) drives disentanglement.
- **Wider + sparser helps, with a reconstruction trade-off:** higher \(\varepsilon\) and lower
  TopK \(K\) improve MS; default \(K=20\) keeps FVE ~66.8% vs ~31% at \(K=1\).
- **Matryoshka SAEs improve separation and hierarchy:** nested prefixes beat flat BatchTopK on
  MS at matched width; nested group levels correlate with iNaturalist taxonomy LCA depth and
  with higher average/max MS at finer levels.
- **Vision-encoder SAE steering transfers to MLLMs:** clamping one CLIP SAE neuron (layer 22
  tokens, \(\varepsilon=64\)) steers LLaVA-1.5-7b answers/poems/titles toward the concept
  (pencil, rainbow, …) on white or ImageNet images — ~22% relative gain on CLIP
  image–word similarity between the steered word and the neuron’s top images vs unsteered.

## Methodology

- **Subject model:** frozen CLIP ViT-L/14-336; SAEs on CLS residual after layers 11/17/22/23 or
  the final projection; steering SAEs trained on 2 random token embeddings/image after layer 22.
- **Architectures:** BatchTopK (\(K=20\) default) and Matryoshka BatchTopK with nested groups
  \(\mathcal{M}\approx\{0.0625,0.1875,0.4375,1\}\omega\); expansion \(\varepsilon\) up to 64×;
  Adam, \(10^5\) steps, batch 4096, lr \(\propto 1/\sqrt{\omega}\).
- **Data:** ImageNet train activations for SAE fit; ImageNet val + iNaturalist 2021 for MS /
  hierarchy; MS uses CLIP ViT-B/32 cosine similarities with min–max-normalized activations as
  pairwise weights.
- **Steering:** inject \((\phi,\psi)\) after LLaVA’s CLIP vision encoder; set chosen latent to
  intervention \(\alpha\), decode, project to LLM tokens — LLM weights untouched.
- **Metrics:** MS best/worst and full curves; FVE / \(L_0\); taxonomy LCA depth; CLIP similarity
  of one-word answers to top-activating images (steered vs not).

## Related

- extends [[2023-bricken-towards-monosemanticity]] — same SAE-for-monosemanticity agenda, moved from LM MLP activations to CLIP vision representations with a vision-native MS metric and MLLM steering
- applies [[2025-bussmann-matryoshka-saes]] — uses Matryoshka BatchTopK as a primary SAE variant and shows nested prefixes improve MS and match iNaturalist hierarchy (grey until that PR merges)
- introduces [[vision-sae-monosemanticity-score]] — activation-weighted pairwise image similarity as a neuron-level monosemanticity metric for vision SAEs
- applies [[sparse-autoencoder-dictionary-learning]] — overcomplete sparse dictionary learning on frozen VLM activations (BatchTopK / Matryoshka), not bottleneck compression
- applies [[monosemantic-features-vs-polysemantic-neurons]] — quantifies and improves the monosemantic/polysemantic gap in CLIP neurons vs SAE latents
- [[Sources MOC]]
- [[Autoencoder MOC]]
