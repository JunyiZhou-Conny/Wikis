---
title: Bidirectional skip-connected inference (BIVA)
type: concept
status: done
date: 2026-08-29
tags:
  - concept
  - domain/ml
  - topic/vae
  - topic/autoencoder
  - method/hierarchical-vae
distilled_from:
  - "[[2019-maaloe-biva]]"
  - "[[2013-kingma-vae]]"
---

# Bidirectional skip-connected inference (BIVA)

A deep VAE stays usable when two things are true at once. The generative model
skip-connects every latent to all the ones above it, and the encoder's bottom-up
path is *stochastic*, so the top posterior has covariance without extra auxiliary
variables.

## Why it matters / where it shows up

The original VAE is one Gaussian code ([[2013-kingma-vae]]). Stack more stochastic
layers with a vanilla bottom-up q and the upper groups die
([[passive-latent-dimensions]]). Ladder VAE already gives each layer a data-dependent
top-down q that shares parameters with the decoder. That still collapses past about
seven layers. BIVA's claim is that the missing pieces are skip connections in *p*
and a stochastic bottom-up path in *q*. NVAE later keeps the bidirectional graph
and rebuilds the cells ([[hierarchical-vae-architecture]]).

## Details

- **Skip-connected p.** A deterministic top-down path d_i summarizes z_{>i}, so
  each conditional sees every latent above it, not only the neighbor. Ablation:
  LVAE 3.60 → LVAE+ 3.41 bits/dim on CIFAR-10 from this change alone.
- **BU / TD split.** z_i = (z^BU_i, z^TD_i). Infer BU first (stochastic, only
  looks down), then TD (reuses the generative net, looks up *and* down). L=15
  means 29 stochastic variables, not 15.
- **Covariance without auxiliaries.** q(z_L | x) no longer factorizes once the
  BU variables are marginalized. Same idea as an Auxiliary VAE, without adding
  a new a.
- **Not the same as extra depth.** An LVAE+ with 29 stochastic layers (3.45
  bits/dim, 120M params) loses to BIVA L=15 (3.12, 103M). The graph matters
  more than the layer count.
- **OOD uses the top of the stack.** The usual ELBO is dominated by the lowest
  latents (local pixels). L_{>k} encodes only z_{>k} and draws the rest from
  the prior, so the score reflects the high-level codes.

## Related

- introduces [[2019-maaloe-biva]] — BIVA: skip-connected p, stochastic BU path;
  CIFAR-10 3.08 bits/dim and the Figure 2 collapse plot
- extends [[2013-kingma-vae]] — same SGVB / reparameterized ELBO, many
  skip-connected groups instead of one
- extends [[2016-sonderby-ladder-vae]] — Ladder's top-down q plus skips and a
  stochastic BU path (grey until that PR merges)
- applies [[ladder-vae-top-down-inference]] — TD still shares θ with the
  generative model (grey until that PR merges)
- applies [[hierarchical-vae-architecture]] — NVAE keeps this graph and
  changes the cells (grey until that PR merges)
- applies [[passive-latent-dimensions]] — skip connections stop layer-level
  collapse; leftover channels can still go unused
- contrasts [[choosing-latent-dimension]] — overcomplete stack, not a swept
  small bottleneck
- contrasts [[vae-elbo-scrna-count-models]] — hierarchical image ELBO vs
  count-likelihood scRNA VAEs
