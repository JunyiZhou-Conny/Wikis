---
title: Equivariant regularization of spatial autoencoder latents
type: concept
status: done
date: 2026-08-24
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - topic/vae
  - method/autoencoder
distilled_from:
  - "[[2025-kouzelis-eq-vae]]"
  - "[[2006-hinton-deep-autoencoder]]"
  - "[[2013-kingma-vae]]"
---

# Equivariant regularization of spatial autoencoder latents

An image autoencoder's latent grid is **equivariant** to a spatial transform `τ` when
`E(τ∘x) = τ∘E(x)` — rotating or scaling the picture should rotate or scale the code. Most
KL- or VQ-regularized AEs reconstruct `τ∘x` well but fail this test, so a downstream
generator has to undo extra latent complexity.

## Why it matters / where it shows up

Classic deep AEs only ask the bottleneck to reconstruct ([[2006-hinton-deep-autoencoder]]);
VAEs add a KL-to-prior ([[2013-kingma-vae]]). Neither term mentions spatial symmetry.
[[2025-kouzelis-eq-vae]] shows that *implicitly* enforcing scale/rotation equivariance
(decode `τ∘E(x)`, match `τ∘x`) flattens the latent manifold — lower TwoNN intrinsic
dimension, smoother PCA maps — and speeds DiT / SiT / MaskGIT without a reconstruction hit.
Explicit `‖τ∘E(x) − E(τ∘x)‖²` is the wrong tool: the encoder can satisfy it by collapsing
to a constant.

## Details

- **Implicit vs explicit:** supervise through the decoder + GAN (+ existing KL/VQ), not by
  matching encoder outputs. Identity `τ` is mixed in (`p_α ≈ 0.5`) so ordinary reconstruction
  is not forgotten.
- **Which `τ`:** isotropic scale (`s ∈ (0.25, 1)`) does most of the generative work; 90°
  rotations help a bit more; anisotropic scale is slightly better for FID but can raise rFID.
- **Where to apply `τ`:** on the continuous feature map; for VQ models, *before* the codebook.
- **Not an architecture:** no steerable convs, no group-CNN. A few fine-tune epochs on a
  pretrained SD-VAE / VQ-GAN is the point.
- **Not the SAE story:** this *structures* a compressive spatial code; dictionary-learning
  SAEs *expand* a vector of activations ([[sparse-autoencoder-dictionary-learning]]).

## Related

- introduces [[2025-kouzelis-eq-vae]] — implicit `D(τ∘E(x)) ≈ τ∘x` fine-tune of SD-VAE /
  VQ-GAN; ×7 DiT-XL and ×4 REPA wall-clock to matched FID
- extends [[2006-hinton-deep-autoencoder]] — reconstructive bottleneck plus a symmetry
  constraint on the *spatial* code
- extends [[2013-kingma-vae]] — stacked on top of KL regularization rather than replacing it
- applies [[spatial-compression-autoencoder]] — assumes an `(H/f)×(W/f)×C` latent; complementary
  to raising `f` (grey until the DC-AE note lands)
- applies [[intrinsic-dimension-latent-sizing]] — uses TwoNN ID as a relative complexity score
  of a *fixed-width* latent, not a recipe for choosing `c` or `f`
- contrasts [[sparse-autoencoder-dictionary-learning]] — compressive equivariant grid vs
  overcomplete sparse dictionary
