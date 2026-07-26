---
title: "Neural Discrete Representation Learning (VQ-VAE)"
type: source
status: done
date: 2026-07-26
source_kind: paper
tier: A
venue: "NeurIPS 2017"
year: 2017
authors: ["van den Oord", "Vinyals", "Kavukcuoglu"]
approx_citations: 7700
doi: "10.48550/arXiv.1711.00937"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/vae
  - topic/autoencoder
  - method/vq-vae
  - method/vae
---

# Neural Discrete Representation Learning (VQ-VAE)

van den Oord, Vinyals & Kavukcuoglu, *NeurIPS 2017* (DeepMind; arXiv Nov 2017). The **canonical Vector Quantised-VAE (VQ-VAE)** — learns discrete codebook latents with a straight-through VQ bottleneck, then fits an autoregressive prior over those codes.

## Summary

VQ-VAE keeps the encoder–decoder generative-AE skeleton of a VAE but replaces continuous Gaussian latents with a **finite embedding table** \(e\in\mathbb{R}^{K\times D}\). The encoder emits \(z_e(x)\); nearest-neighbour assignment picks a code \(z_q(x)=e_k\); the decoder reconstructs from that embedding. Gradients skip the hard argmin via a straight-through copy. A **commitment loss** plus VQ dictionary loss train the codebook. With a uniform prior during AE training the KL term is constant (\(\log K\)); after training, a PixelCNN/WaveNet prior over the discrete codes enables high-quality image, video, and speech generation, and unsupervised phoneme-like structure in raw audio.

## Key claims / results

- **Discrete latents without collapse:** hard VQ avoids the “posterior collapse” pattern where a powerful autoregressive decoder ignores continuous latents.
- **Parity with continuous VAEs:** on CIFAR-10, VQ-VAE reaches 4.67 bits/dim vs 4.51 for a matched continuous VAE and 5.14 for VIMCO — first discrete-latent VAE in that ballpark.
- **Compression + prior:** ImageNet \(128\times128\) → \(32\times32\) codes with \(K=512\); PixelCNN prior samples are coherent class-conditioned images.
- **Two-stage hierarchy:** a second VQ-VAE on DM-Lab latents still uses three global codes under a powerful PixelCNN decoder — continuous VAEs typically collapse here.
- **Audio:** unsupervised discovery of phoneme-like units; speaker-id conditioning enables voice conversion without changing content.

## Methodology

- **Quantisation:** \(q(z=k|x)=1\) iff \(k=\arg\min_j\|z_e(x)-e_j\|_2\); decoder input \(z_q(x)=e_k\).
- **Loss:** \(L=\log p(x|z_q)+\|\mathrm{sg}[z_e]-e\|_2^2+\beta\|z_e-\mathrm{sg}[e]\|_2^2\) with \(\beta=0.25\); stop-gradient partitions reconstruction / dictionary / commitment terms.
- **Prior:** uniform categorical while training the AE; afterwards fit PixelCNN (images) or WaveNet (audio) on frozen discrete codes.
- **Architectures:** residual strided conv encoder/decoder (CIFAR/ImageNet); speaker embedding concatenated in the audio decoder.

## Related

- contrasts [[2013-kingma-vae]] — replaces continuous reparameterized Gaussian latents + ELBO KL with hard VQ codes and constant \(\log K\) KL under a uniform prior
- extends [[2006-hinton-deep-autoencoder]] — same reconstructive encoder/decoder path, but the bottleneck is a shared discrete codebook rather than a continuous low-dim code
- contrasts [[2023-bricken-towards-monosemanticity]] — end-to-end generative discrete codebook vs post-hoc L1-sparse overcomplete AE on frozen LM activations
- introduces [[vector-quantized-vae]] — discrete VQ bottleneck + commitment loss + post-hoc autoregressive prior
- contrasts [[passive-latent-dimensions]] — VQ hard assignment is designed so powerful decoders cannot ignore the latent path
- contrasts [[sparse-autoencoder-dictionary-learning]] — VQ is hard 1-of-K dictionary lookup; SAEs use soft sparse combinations of overcomplete atoms
- [[Sources MOC]]
- [[Autoencoder MOC]]
