---
title: "Variational Inference with Normalizing Flows"
type: source
status: done
date: 2026-08-09
source_kind: paper
tier: A
venue: "ICML 2015"
year: 2015
authors: ["Rezende", "Mohamed"]
approx_citations: 5062
doi: "10.48550/arXiv.1505.05770"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/vae
  - topic/autoencoder
  - method/vae
  - method/normalizing-flow
---

# Variational Inference with Normalizing Flows

Rezende & Mohamed, *ICML 2015* (arXiv 1505.05770; Google DeepMind). The **canonical normalizing-flow VAE** paper — builds flexible amortized posteriors by pushing a simple base density through a chain of invertible maps with tractable Jacobians.

## Summary

Standard amortized VAEs use a diagonal (or low-rank) Gaussian \(q_\phi(z|x)\), so even with perfect optimization the ELBO cannot recover a multimodal or tightly constrained true posterior. This paper specifies \(q\) as a **normalizing flow**: sample \(z_0\sim q_0\) (e.g. diagonal Gaussian from an inference net), then apply \(K\) invertible transforms \(z_K=f_K\circ\cdots\circ f_1(z_0)\) and correct the density with \(\sum_k\log|\det\partial f_k/\partial z_{k-1}|\). They introduce **planar** and **radial** finite flows with \(O(D)\) log-det cost, situate volume-preserving flows (NICE, HVI) in the same framework, and show longer flows systematically tighten the free energy and improve MNIST / CIFAR-10 likelihoods for deep latent Gaussian models.

## Key claims / results

- **Posterior family is the bottleneck:** mean-field / diagonal-Gaussian \(q\) underestimates posterior variance and biases parameters; richer \(q\) is needed even asymptotically.
- **Finite flows with linear-time Jacobians:** planar maps \(f(z)=z+uh(w^\top z+b)\) and radial maps around a reference point yield \(\log|\det J|\) in \(O(D)\), so flow length \(K\) is a cheap knob on posterior capacity.
- **Infinitesimal limit can recover the true posterior:** Langevin / Hamiltonian continuous-time flows have stationary law equal to the target — variational inference need not be forever misspecified.
- **Length helps systematically:** on binarized MNIST (40-D latents), DLGM+NF test NLL bounds improve from diagonal \(\leq 89.9\) to \(K=10/20/40/80\) at \(\leq 87.5/86.5/85.7/85.1\), beating NICE at matched \(K\); CIFAR-10 patches improve from \(K=0\) (\(-293.7\)) to \(K=10\) (\(-320.7\)).
- **Unified view of competitors:** NICE is a finite volume-preserving flow; Hamiltonian VI is an infinitesimal volume-preserving flow — both sit inside the same taxonomy.

## Methodology

- **Model:** deep latent Gaussian models (DLGMs) with neural net conditionals; amortized inference network maps \(x\) → base \(q_0=\mathcal{N}(\mu,\sigma)\) and flow parameters \(\lambda\).
- **Objective:** free-energy / ELBO rewritten as an expectation under \(q_0\), minus the sum of log-abs-det Jacobian terms (Eq. 15); optional inverse-temperature anneal \(\beta_t\) on the joint term during training.
- **Estimator:** single-sample stochastic backpropagation (reparameterization) through the flow; RMSprop, minibatch 100, Maxout nets (400 hidden); report IW marginal estimates with 200 samples.
- **Baselines:** diagonal DLGM, NICE (± permutation / orthogonal mixing), and published HVI / DARN numbers under related but not identical protocols.

## Related

- extends [[2013-kingma-vae]] — same amortized ELBO / reparameterized VAE; replaces diagonal-Gaussian \(q\) with a flow-transformed posterior
- extends [[2014-rezende-stochastic-backpropagation]] — builds the flexible-\(q\) layer on stochastic backpropagation / DLGM amortized inference
- benchmarks [[2016-burda-importance-weighted-autoencoders]] — complementary ELBO-tightening axis (richer \(q\) via flows vs multi-sample IW bound)
- introduces [[normalizing-flow-posterior]] — invertible pushforward construction of approximate posteriors with tractable density
- applies [[vae-elbo-scrna-count-models]] — same ELBO decomposition; flows attack the KL / posterior-mismatch term rather than the count likelihood
- [[Sources MOC]]
- [[Autoencoder MOC]]
