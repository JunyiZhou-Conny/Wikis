---
title: Latent denoising as a tokenizer training objective
type: concept
status: done
date: 2026-09-03
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - topic/vae
  - method/autoencoder
distilled_from:
  - "[[2026-yang-ldetok]]"
  - "[[2006-hinton-deep-autoencoder]]"
  - "[[2013-kingma-vae]]"
---

# Latent denoising as a tokenizer training objective

A **latent-denoising tokenizer** is an autoencoder whose *code* is deliberately corrupted
during training — interpolative Gaussian noise and/or random masking — while the decoder is
asked to reconstruct the original pixels. The point is not robustness for its own sake: the
corruption matches the denoising task that downstream diffusion and autoregressive generators
already solve, so the latent is trained to be easy for those models to denoise.

## Why it matters / where it shows up

Classic deep autoencoders reconstruct a clean input through a bottleneck
([[2006-hinton-deep-autoencoder]]). VAEs add a stochastic code and a KL-to-prior
([[2013-kingma-vae]]), but the decoder still sees a lightly noised posterior sample, not a
code that has been *overwritten*. Image tokenizers inherited that recipe (SD-VAE, MAR-VAE)
and then blamed remaining generation gaps on missing semantics — hence teacher distillation
(VA-VAE, MAETok, REPA). l-DeTok ([[2026-yang-ldetok]]) shows a cheaper alternative: make the
tokenizer's own objective look like generation. That transfer holds for both AR and non-AR
generators, and it does not require a DINOv2-scale teacher (useful in video / audio / 3D
where no such teacher exists).

It is the opposite of *replacing* the VAE with frozen SSL tokens
([[2026-zheng-representation-autoencoders]]) and of *leaving* the VAE frozen while aligning
the denoiser ([[2025-yu-repa]]). It is also not an SAE: the code stays dense and only lightly
KL-regularized ([[sparse-autoencoder-dictionary-learning]]).

## Details

- **Interpolative vs additive.** `z' = (1−τ)z + τ · γε` can erase `z` when `τ → 1`. Additive
  `z + τε` keeps a reconstruction shortcut. Stronger `γ` (around 3) and some mass on high
  `τ` help generation more than they help rFID.
- **Masking as a second deconstruction.** Random 70–90% patch drop, with a slight bias toward
  `m = 0` so inference (`m = 0`) is in-support. Optional once latent noising is on; more
  useful for AR than for SiT.
- **Where the gain lives.** Encoder codes, not decoder error-tolerance: denoising-finetuning a
  frozen-encoder VAE decoder *hurts* FID. A later clean-latent decoder fine-tune can recover a
  bit of the train/test gap without undoing the encoder's effect.
- **Reconstruction–generation trade-off.** Stronger corruption raises tokenizer loss / rFID
  and *lowers* generator FID. rFID is the wrong ranking for this idea.

## Related

- introduces [[2026-yang-ldetok]] — l-DeTok: ViT VAE + interpolative latent noise (`γ=3`)
  and optional masking; MAR-L ImageNet-256 CFG FID 1.35 without a teacher
- extends [[2006-hinton-deep-autoencoder]] — reconstructive encoder/decoder whose training
  signal is now reconstruction-*from-deconstruction*, not clean autoencoding
- applies [[2013-kingma-vae]] — still a diagonal-Gaussian `q(z|x)` and a KL term; denoising
  is applied *after* the reparameterized sample
- contrasts [[sparse-autoencoder-dictionary-learning]] — dense spatial tokens trained for
  generation vs overcomplete L1 features trained for interpretability
- contrasts [[2023-bricken-towards-monosemanticity]] — tokenizer-time objective vs post-hoc
  SAE on frozen activations
- contrasts [[2025-yu-repa]] — change the tokenizer vs keep SD-VAE and align DiT states
  (grey until that PR merges)
