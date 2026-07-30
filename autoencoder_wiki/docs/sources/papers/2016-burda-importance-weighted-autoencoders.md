---
title: "Importance Weighted Autoencoders"
type: source
status: done
date: 2026-07-30
source_kind: paper
tier: A
venue: "ICLR 2016"
year: 2016
authors: ["Burda", "Grosse", "Salakhutdinov"]
approx_citations: 1700
doi: "10.48550/arXiv.1509.00519"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/vae
  - topic/autoencoder
  - method/vae
---

# Importance Weighted Autoencoders

Burda, Grosse & Salakhutdinov, *ICLR 2016* (arXiv Sep 2015; Toronto). The **canonical IWAE** paper — same encoder/decoder architecture as the VAE, but trained on a strictly tighter multi-sample importance-weighted lower bound on \(\log p(x)\).

## Summary

Standard VAEs maximize a single-sample ELBO that harshly penalizes approximate-posterior samples that fail to explain \(x\). That pressure pushes the model toward posteriors that are nearly factorial and easy for a feed-forward recognition net — at the cost of unused modeling capacity and overly simplified latents. IWAE keeps the VAE architecture (including the reparameterization trick) but replaces the objective with the \(k\)-sample importance-weighted bound \(\mathcal{L}_k\): average \(k\) unnormalized importance weights \(w_i = p(x,h_i)/q(h_i|x)\) inside a log. As \(k\) grows, \(\mathcal{L}_k\) monotonically tightens toward the true log-likelihood, giving the recognition model more flexibility to place only a fraction of its mass on high-posterior regions. Empirically this yields richer latent representations (more active units) and better test log-likelihoods on MNIST and Omniglot.

## Key claims / results

- **Tighter bound:** \(\log p(x) \ge \mathcal{L}_{k+1} \ge \mathcal{L}_k\), with \(\mathcal{L}_1\) recovering the VAE ELBO; under a bounded weight assumption \(\mathcal{L}_k \to \log p(x)\) as \(k\to\infty\) (Theorem 1).
- **Same architecture, different objective:** IWAE is not a new generative model class — only the training bound and the importance-weighted gradient change.
- **Density estimation:** on binarized MNIST / Omniglot, IWAE improves with \(k\in\{5,50\}\) while VAE gains little from multi-sample gradients of \(\mathcal{L}_1\); best reported IWAE (2 stochastic layers, \(k=50\)) reaches about \(-82.90\) nats on MNIST vs \(-84.78\) for the matched VAE (both evaluated with \(\mathcal{L}_{5000}\)).
- **Richer latents:** with \(k>1\), IWAE consistently activates more latent dimensions than a matched VAE (active = \(\mathrm{Cov}_x[\mathbb{E}_{q(u|x)}[u]] > 10^{-2}\)); removing inactive units changes test NLL by \(<0.06\) nats.
- **Objective, not optimization:** continuing to train a converged VAE with the IWAE objective increases active dims and log-likelihood; swapping IWAE → VAE does the opposite — so inactive units are driven by the bound, not dead-unit initialization.

## Methodology

- **Generative / recognition nets:** ancestral Gaussian (diagonal) cascades with deterministic MLP layers between stochastic layers; Bernoulli likelihood for binary images; fixed \(\mathcal{N}(0,I)\) top prior — same families as Kingma & Welling.
- **Objective:** \(\mathcal{L}_k(x)=\mathbb{E}_{h_1,\ldots,h_k\sim q}\big[\log\frac{1}{k}\sum_i w_i\big]\) with \(w_i=p(x,h_i)/q(h_i|x)\).
- **Gradients:** reparameterize each of the \(k\) samples; backprop through \(\sum_i \tilde{w}_i\nabla_\theta\log w_i\) with normalized weights \(\tilde{w}_i\). Optional variance/compute tradeoff: \(k\) forward passes, then one backward on a single sample drawn proportional to \(\tilde{w}_i\).
- **Setup:** Adam, 1- or 2-stochastic-layer MLPs on MNIST and Omniglot; compare VAE vs IWAE at \(k\in\{1,5,50\}\).

## Related

- extends [[2013-kingma-vae]] — same reparameterized VAE architecture; replaces the single-sample ELBO with a multi-sample importance-weighted bound
- applies [[passive-latent-dimensions]] — measures and mitigates unused latent axes; shows the VAE bound itself drives inactivation
- introduces [[importance-weighted-elbo]] — \(k\)-sample IW lower bound and importance-weighted reparameterized updates
- contrasts [[vae-elbo-scrna-count-models]] — tightens the generic ELBO path these count VAEs inherit; does not change the decoder noise model
- contrasts [[2023-bricken-towards-monosemanticity]] — end-to-end generative multi-sample IW training vs post-hoc L1-sparse AE on frozen activations
- [[Sources MOC]]
- [[Autoencoder MOC]]
