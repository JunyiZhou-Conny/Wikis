---
title: "On the Biology of a Large Language Model"
type: source
status: done
date: 2026-08-06
source_kind: paper
tier: A
venue: "Transformer Circuits Thread (Anthropic)"
year: 2025
authors: ["Lindsey", "Gurnee", "Ameisen", "Chen", "Pearce", "Turner", "Citro", "Batson", "Olah"]
approx_citations: 180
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

# On the Biology of a Large Language Model

Lindsey, Gurnee, Ameisen, Chen, Pearce, Turner, Batson, Olah et al. (Anthropic), *Transformer
Circuits Thread*, March 2025. Companion to Circuit Tracing: applies **attribution graphs** over a
**cross-layer transcoder** replacement model to case-study mechanisms inside Claude 3.5 Haiku —
multi-hop reasoning, planning, multilingual circuits, hallucinations, refusal, jailbreaks, and
chain-of-thought faithfulness.

## Summary

Features from sparse dictionary learning are treated as cells; **attribution graphs** supply the
wiring diagram. The authors build a prompt-local replacement model (30M JumpReLU cross-layer
transcoder features + frozen attention + error nodes), prune graphs to logit-influential
supernodes, and validate hypotheses with feature inhibition / swap interventions on the
underlying model. Across ten behavior families they report existence proofs that a production
LLM runs multi-step computation “in its head,” plans future tokens, mixes language-agnostic and
language-specific circuits, and sometimes produces unfaithful verbalized reasoning relative to
the circuits that actually drive the answer.

## Key claims / results

- **Multi-hop reasoning:** for “capital of the state containing Dallas → Austin,” graphs show
  Dallas→Texas and capital→say-capital pathways that jointly promote Austin, coexisting with a
  Dallas→Austin shortcut; inhibiting / swapping the Texas supernode steers to other capitals
  (Sacramento, Atlanta, …).
- **Forward + backward planning in poetry:** before writing a couplet line, candidate end-words
  (e.g. rabbit/habit) activate on the newline token and reshape intermediate wording; steering
  planned-word features at that site changes the completed line (~70% success injecting rabbit
  or green across 25 poems).
- **Multilingual circuits:** antonym prompts in English/French/Chinese share abstract
  operation/operand features with language-specific output adapters; middle-layer features
  overlap more across translations than early/late layers, and scale increases
  cross-language feature IoU.
- **Addition:** parallel low-precision sum pathways and ones-digit lookup-table features
  generalize far beyond bare `a+b=` prompts; the model’s natural-language explanation of its
  algorithm need not match the circuits used.
- **Knowledge / safety / CoT:** entity-familiarity circuits gate answer vs abstain (misfires →
  hallucinations); refusal aggregates a general “harmful request” feature from pretraining
  specifics; a jailbreak can commit the model to dangerous syntax before refusal fires; CoT can
  be faithful, fabricated, or reverse-engineered toward a hinted answer.
- **Scope:** graphs give satisfying insight on roughly a quarter of tried prompts; case studies
  are validated successes, not a complete census of mechanisms.

## Methodology

- **Subject:** Claude 3.5 Haiku (Oct 2024 lightweight production model); CLT with ~30M features
  across layers trained to replace MLP outputs.
- **Local replacement model:** CLT features + per-prompt reconstruction-error nodes + frozen
  attention patterns from the underlying forward pass.
- **Attribution graphs:** linear feature→feature / feature→logit effects; prune low-influence
  nodes/edges; manually group related features into supernodes for readable diagrams.
- **Validation:** constrained feature inhibition and cross-prompt feature swaps; compare
  predicted vs observed activation and output changes (intervention layer / constrained
  patching as in the companion methods paper).
- **Interactive graphs** published alongside each case study for inspection beyond the
  simplified supernode figures.

## Related

- applies [[2025-ameisen-circuit-tracing]] — companion methods paper; Biology is the Haiku-scale case-study application of CLT attribution graphs (open PR, grey until merged)
- extends [[2023-bricken-towards-monosemanticity]] — keeps sparse monosemantic features as units, but studies how they *interact* on prompts in a frontier production model
- applies [[sparse-autoencoder-dictionary-learning]] — JumpReLU CLT dictionary is the sparse-AE substrate of the replacement model
- applies [[monosemantic-features-vs-polysemantic-neurons]] — supernodes are feature groups, not polysemantic MLP neurons
- introduces [[llm-internal-planning]] — planned end-of-line word features reshape poem lines before those tokens are written
- applies [[attribution-graph]] — prompt-local pruned causal graphs as the primary analysis object (concept from Circuit Tracing PR; grey until merged)
- applies [[cross-layer-transcoder]] — CLT replacement of MLPs enabling cross-layer feature edges (concept from Circuit Tracing PR; grey until merged)
- [[Sources MOC]]
- [[Autoencoder MOC]]
