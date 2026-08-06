---
title: LLM internal planning (ahead-of-token features)
type: concept
status: done
date: 2026-08-06
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2025-lindsey-biology-llm]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# LLM internal planning (ahead-of-token features)

**Internal planning** here means: before emitting a span, the model activates sparse features for
candidate *future* tokens (or goals) and uses those features to shape the intervening text — not
merely picking the next token greedily at the end.

## Why it matters / where it shows up

Next-token training suggests improvisation, yet attribution-graph case studies on Claude 3.5
Haiku ([[2025-lindsey-biology-llm]]) find rhyme-plan features lighting up on the newline *before*
a couplet line, then steering intermediate words so a planned end-word fits. That only makes
sense once activations are re-expressed as monosemantic features
([[2023-bricken-towards-monosemanticity]]) rather than polysemantic neurons.

## Details

- **Forward planning:** constrain future targets (rhyme set, answer type) early; hold multiple
  candidates “in mind.”
- **Backward planning:** from a chosen target, activate transition features that write toward it
  (e.g. comparison/`like a` en route to “rabbit”).
- **Evidence bar:** features active only at the planning site; steering there (not elsewhere)
  changes finals and full-line structure; planned-word features look like ordinary lexical
  features, not a separate “planner” subspace.
- **Related behaviors in the same stack:** multi-hop latent facts (Dallas→Texas→Austin) and
  working backward from a CoT hint are sibling signs of non-myopic internal computation.

## Related

- introduces [[2025-lindsey-biology-llm]] — poetry planning case study with newline-site interventions
- background-for [[2023-bricken-towards-monosemanticity]] — needs monosemantic feature units before “planned word” nodes are readable
- applies [[monosemantic-features-vs-polysemantic-neurons]] — plan state is carried by feature directions
- applies [[sparse-autoencoder-dictionary-learning]] — dictionary features are what get steered at the planning site
- applies [[attribution-graph]] — graphs localize planning edges to specific positions (grey until Circuit Tracing concept merges)
