---
title: Unsupervised disentanglement impossibility (without inductive bias)
type: concept
status: done
date: 2026-08-16
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/disentanglement
distilled_from:
  - "[[2019-locatello-disentanglement-challenging]]"
  - "[[2013-kingma-vae]]"
---

# Unsupervised disentanglement impossibility (without inductive bias)

For VAEs (and similar latent-variable models) with a **factorized prior**, unsupervised data alone cannot uniquely
identify a disentangled latent basis: infinitely many fully entangled reparameterizations of \(z\) induce the same
\(P(x)\). Any method that only sees samples from \(P(x)\) therefore needs **inductive biases** (architecture, data
structure, weak labels, temporal/group supervision, …) to pick among equivalent generative stories.

## Why it matters / where it shows up

This is the theoretical ceiling behind β-/Factor-/TC-/DIP-VAE style objectives built on [[2013-kingma-vae]]: the
ELBO + factorized aggregate posterior can encourage independence properties, but cannot by itself certify that the
learned code matches “true” factors. Empirically, [[2019-locatello-disentanglement-challenging]] shows seeds and
hparams dominate method choice and that unsupervised model selection fails — the practical face of the same gap.

## Details

- **Indistinguishability:** if \(p(z)=\prod_i p(z_i)\), there exist bijections \(f\) with everywhere-nonzero Jacobian
  (complete entanglement) that preserve the marginal, so \(P(x)\) is shared by entangled and disentangled stories.
- **Not a ban on disentanglement research:** it bans *purely unsupervised uniqueness*. Promising escapes named in
  Locatello et al.: interactions, grouping / weak supervision, temporal structure (cf. nonlinear ICA identifiability).
- **Distinct from passive dims:** [[passive-latent-dimensions]] is about unused axes collapsing to the prior; this
  concept is about **non-identifiability of the active factor basis** even when learning succeeds on likelihood.

## Related

- introduces [[2019-locatello-disentanglement-challenging]] — theorem + 12k-model evidence that unsupervised selection fails
- background-for [[2013-kingma-vae]] — the amortized ELBO / factorized-prior setup the impossibility targets
- contrasts [[passive-latent-dimensions]] — collapsed unused axes vs non-unique active factorizations
- contrasts [[monosemantic-features-vs-polysemantic-neurons]] — supervised/factor metrics vs post-hoc SAE features
