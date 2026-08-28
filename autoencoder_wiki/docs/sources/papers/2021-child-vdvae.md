---
title: "Very Deep VAEs Generalize Autoregressive Models and Can Outperform Them on Images"
type: source
status: done
date: 2026-08-28
source_kind: paper
tier: A
venue: "ICLR"
year: 2021
authors: ["Child"]
approx_citations: 400
doi: "10.48550/arXiv.2011.10650"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/vae
  - topic/autoencoder
  - method/vae
  - method/hierarchical-vae
---

# Very Deep VAEs Generalize Autoregressive Models and Can Outperform Them on Images

Rewon Child (OpenAI), *ICLR* 2021 spotlight (arXiv 2011.10650; OpenReview `RLRXCV6DbEJ`).
**VDVAE**: a top-down hierarchical VAE scaled past 70 stochastic layers. First non-autoregressive
likelihood model to beat Gated PixelCNN / PixelCNN++ on the standard natural-image density
benchmarks, with a single forward pass at sample time.

Citation indexes split. OpenAlex arXiv records ~45 and ~79; Semantic Scholar / Scholar sit
around 350–400. Use ~400.

## Summary

Autoregressive image models had long held the log-likelihood lead even though a VAE with latents
*should* be able to learn a simpler generative story. Child's observation is that a hierarchical
VAE with independent \(p(x|z)\) can *represent* an autoregressive model. Set the encoder to copy
pixels into \(z\) in order and put the autoregression in the prior. That construction needs as
many stochastic layers as the data dimension \(D\) (3072 for CIFAR). If a shorter hierarchy of
conditionally independent latents exists, a \(K\)-layer VAE can learn it (Prop. 2). Prior
hierarchical VAEs stopped at 3–30 groups (BIVA 15, IAF-VAE 12, NVAE 30). VDVAE is the same
Ladder-style top-down graph with bottleneck ResNet blocks, GELU, diagonal Gaussians, and
nearest-neighbor unpool, scaled to 45–78 stochastic layers. Depth, holding parameter count
fixed, still helps out to 48 layers on ImageNet-32. The resulting models beat PixelCNN
likelihoods with fewer parameters and sample in one network evaluation.

## Key claims / results

- **Depth, not width.** Table 1 (ImageNet-32, 41M params): grouping top-down blocks so they
  share an input drops stochastic depth without changing capacity. Test loss 4.30 (3 layers) →
  3.95 (48). Putting more of those 48 layers at 32×32 / 16×16 rather than 1×1 also helps
  (3.98 → 3.95).
- **Beats PixelCNN with fewer params.** Table 2, ELBO as \(\le\) NLL. CIFAR-10: 45 layers,
  39M, **2.87** bpd vs PixelCNN++ 2.92 / NVAE 2.91 (131M, 30 groups). ImageNet-32: 78 layers,
  119M, **3.80** vs Gated PixelCNN 3.83 / NVAE 3.92. ImageNet-64: 75 layers, 125M, **3.52**,
  matching SPN and beating Gated PixelCNN 3.57. Trails Sparse Transformer (CIFAR 2.80,
  ImageNet-64 3.44), which is still autoregressive and samples in \(D\) steps.
- **FFHQ.** 5-bit 256: 62 layers, 115M, **0.61** vs NVAE 0.68. 8-bit 1024: 72 layers, same
  115M, 2.42 bpd. The 1024 model is capacity-matched to the 32×32 nets and the paper says it
  does not capture that distribution well.
- **Sampling is one eval.** PixelCNN needs \(D\) network evaluations. VDVAE needs one, so
  thousands of times faster at 256 and a further thousand-fold gap at 1024. Same training
  budget (32 V100s, ~2.5 weeks, 1.5–1.7M steps) works from 32×32 to 1024×1024 by adding
  unpool stages.
- **Hierarchy, not a pixel copy.** Fig. 4: on FFHQ-256 the low-resolution groups are <1% of
  the latents but already pin global structure. Remaining high-res variables look spatially
  independent, which is the parallel hierarchy Prop. 2 allows. ~30% fewer parameters than
  PixelCNN on the same tasks.
- **Collapse is an architecture bug here.** No free-bits and no KL warmup. Appendix Fig. 5:
  drop residual connections in the top-down path and the first 45 of 73 ImageNet-32 layers
  encode nothing. Learned conv unpool kills the first 13. Nearest-neighbor unpool keeps
  early layers alive. Residual last-layer scale \(1/\sqrt{N}\) stops 75-layer runs from
  diverging (Table 3). Gradient-norm skip (<0.01% of steps) catches the remaining \(10^{15}\)
  spikes. Spectral regularization (NVAE) is named as an alternative, not used.

## Methodology

- **Graph:** Sønderby-style top-down. Deterministic bottom-up pass, then groups
  \(z_0,\ldots,z_N\) from coarse to fine. Prior and posterior share the top-down features.
  \(p(x|z)\) is independent across pixels (no PixelCNN decoder). \(q\) and \(p(z_\ell|z_{<\ell})\)
  are diagonal Gaussians. Sample from \(q\) at train time, from \(p\) at sample time.
- **Cells:** bottleneck ResNet blocks, GELU before every conv, average-pool / nearest-neighbor
  unpool. Default PyTorch init except the last conv in each residual, scaled by \(1/\sqrt{N}\).
- **Depths (Table 4):** CIFAR-10 45 / hidden 384 / bottleneck 96; ImageNet-32 78 / 512 / 128;
  ImageNet-64 75; FFHQ-256 62; FFHQ-1024 72. 16 latent channels per layer. Adam, skip
  thresholds 180–500, 2–32 V100s.
- **Eval:** reported numbers are ELBOs (hence \(\le\)). Code and weights at
  `openai/vdvae`.

## Related

- extends [[2013-kingma-vae]] — same reparameterized ELBO and independent decoder; replaces
  one Gaussian code with a top-down stack whose depth is the claimed missing ingredient
- extends [[2020-vahdat-nvae]] — same hierarchical image-VAE setting; VDVAE goes 30 → 45–78
  groups with a smaller net and no spectral regularizer, and reports better CIFAR / ImageNet-32
  / FFHQ-256 ELBOs (grey until that PR merges)
- extends [[2016-sonderby-ladder-vae]] — uses Ladder's shared top-down prior / posterior
  order as the base graph (grey until that PR merges)
- introduces [[deep-vae-autoregressive-generalization]] — an \(N\)-layer VAE can implement
  an autoregressive model, and extra stochastic depth (not extra parameters) is what closes
  the PixelCNN likelihood gap
- applies [[hierarchical-vae-architecture]] — multi-scale groups plus residual top-down
  cells, taken to greater \(N\) (grey until the NVAE concept lands)
- applies [[ladder-vae-top-down-inference]] — bidirectional reuse of the generative
  top-down path (grey until that PR merges)
- applies [[passive-latent-dimensions]] — nearest-neighbor unpool and residual scaling keep
  coarse groups from dying, so free-bits / KL warmup are unnecessary here
- contrasts [[choosing-latent-dimension]] — over-provisions spatial latents and spends extra
  groups at high resolution rather than sweeping a small bottleneck
- contrasts [[vae-elbo-scrna-count-models]] — same hierarchical ELBO; decoder is image pixels,
  not a count noise model
- contrasts [[2006-hinton-deep-autoencoder]] — many stochastic groups vs one deterministic
  compressive code
- contrasts [[2023-bricken-towards-monosemanticity]] — end-to-end generative hierarchy vs a
  post-hoc L1 dictionary on frozen activations
- [[Sources MOC]]
- [[Autoencoder MOC]]
