---
title: "Semi-supervised Learning with Deep Generative Models"
type: source
status: done
date: 2026-08-05
source_kind: paper
tier: A
venue: "NIPS 2014"
year: 2014
authors: ["Kingma", "Rezende", "Mohamed", "Welling"]
approx_citations: 2950
doi: "10.48550/arXiv.1406.5298"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/vae
  - topic/autoencoder
  - method/vae
  - method/semi-supervised
---

# Semi-supervised Learning with Deep Generative Models

Kingma, Rezende, Mohamed & Welling, *NIPS 2014* (arXiv 1406.5298). The **canonical M1 / M2 semi-supervised VAE** paper — treats scarce labels as missing data in a deep generative model and trains with amortized SGVB.

## Summary

Semi-supervised classification has abundant \(x\) but few \(y\). Instead of graph propagation or self-training heuristics, this paper builds **deep generative models** whose density \(p(x)\) (and optionally \(p(x,y)\)) is parameterized by neural nets, then does **scalable variational inference** so unlabeled points contribute to learning the latent embedding and the classifier. Three constructions: **M1** (VAE features → separate classifier), **M2** (joint model with discrete class \(y\) and continuous style \(z\)), and stacked **M1+M2**. On MNIST with 100 labels, M1+M2 reaches ~3.3% error — then SOTA among the compared methods — and the conditional model cleanly separates digit class from writing style.

## Key claims / results

- **Generative SSL as missing-label imputation:** unlabeled \(y\) is a latent; classification is posterior inference \(q_\phi(y|x)\), not a bolted-on loss alone.
- **M1:** standard VAE \(p(z)p_\theta(x|z)\); inferred \(z\) features train a (transductive) SVM / multinomial classifier — better than raw-input or plain-AE embeddings.
- **M2:** \(p(y)=\mathrm{Cat}(\pi)\), \(p(z)=\mathcal{N}(0,I)\), \(p_\theta(x|y,z)\); labeled bound \(\mathcal{L}(x,y)\) plus unlabeled bound \(\mathcal{U}(x)\) that marginalizes \(y\), with an added classification term \(\alpha\,\mathbb{E}[-\log q_\phi(y|x)]\) so the classifier also trains on labeled data.
- **M1+M2 stack:** embed with M1, then run M2 in that latent space — best numbers (MNIST 100/600/1000/3000 labels: 3.33 / 2.59 / 2.40 / 2.18% error).
- **Style–content separation:** fix \(y\) and walk \(z\) → handwriting style continuum; fix inferred \(z\) and swap \(y\) → analogical digit/SVHN fantasies.
- **Fully supervised MNIST** (all labels) with the deep generative model: 0.96% test error (permutation-invariant).

## Methodology

- Amortized recognition nets: Gaussian \(q_\phi(z|x)\) (M1); factorized \(q_\phi(z|y,x)\,q_\phi(y|x)\) (M2), MLP-parameterized.
- Optimize ELBO-style bounds with the **reparameterization trick** / SGVB (same machinery as [[2013-kingma-vae]]); AdaGrad / RMSProp-style updates; \(\alpha=0.1\cdot N\) for the discriminative add-on.
- Complexity linear in #classes for M2 (evaluate likelihood per class when \(y\) is latent) — noted limitation for large label sets.
- Benchmarks: MNIST (few-label splits), SVHN, NORB; compare NN / SVM / TSVM / CAE / MTC / AtlasRBF.

## Related

- extends [[2013-kingma-vae]] — same amortized VAE + reparameterization; adds discrete class latents and labeled/unlabeled ELBO split for SSL
- background-for [[2021-xu-scanvi]] — scANVI is the scRNA descendant: label-aware semi-supervised VAE on the scVI backbone
- background-for [[2018-lopez-scvi]] — scVI stays unsupervised; this paper is the classical generative-SSL template later adapted into scANVI
- introduces [[semi-supervised-vae-m1-m2]] — M1 feature VAE vs M2 joint \(y,z\) generative classifier
- applies [[probabilistic-vae-vs-count-autoencoder]] — firmly on the probabilistic / variational side (not a deterministic AE + bolted classifier)
- applies [[vae-elbo-scrna-count-models]] — same ELBO/SGVB training pattern later specialized to count likelihoods in scVI-family models
- [[Sources MOC]]
- [[Autoencoder MOC]]
