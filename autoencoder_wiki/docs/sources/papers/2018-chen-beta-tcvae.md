---
title: "Isolating Sources of Disentanglement in Variational Autoencoders (β-TCVAE)"
type: source
status: done
date: 2026-08-20
source_kind: paper
tier: A
venue: "NeurIPS 2018"
year: 2018
authors: ["Chen", "Li", "Grosse", "Duvenaud"]
approx_citations: 1600
doi: "10.48550/arXiv.1802.04942"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/vae
  - topic/autoencoder
  - method/vae
---

# Isolating Sources of Disentanglement in Variational Autoencoders (β-TCVAE)

Chen, Li, Grosse & Duvenaud, *NeurIPS 2018* (arXiv 1802.04942). The **canonical β-TCVAE** paper —
decomposes the VAE KL into index-code MI + total correlation + dimension-wise KL, then reweights
only the TC term. Also introduces the classifier-free **mutual information gap (MIG)**.

## Summary

Unsupervised disentanglement wants latent axes that track independent factors of variation.
β-VAE does this by inflating the whole per-example KL, but that KL mixes three different
quantities. The authors write \(\mathbb{E}_n[\mathrm{KL}(q(z|n)\|p(z))]\) as
**(i) index-code mutual information** \(I_q(z;n)\), **(ii) total correlation**
\(\mathrm{KL}(q(z)\|\prod_j q(z_j))\), and **(iii) dimension-wise KL**
\(\sum_j \mathrm{KL}(q(z_j)\|p(z_j))\). They argue (ii) is why β-VAE works, then train
**β-TCVAE**: keep α = γ = 1 on (i) and (iii) and raise only β on TC, estimated with a
**minibatch-weighted sampler** (no extra network or inner loop). A new **MIG** score measures
the gap between the top two latent–factor mutual informations so axis-alignment and compactness
are required. On dSprites and 3D faces, β-TCVAE beats β-VAE on the ELBO–MIG Pareto front and
matches FactorVAE without a TC discriminator; TC and MIG are strongly negatively correlated
under their training method.

## Key claims / results

- **ELBO already contains a TC term.** With a factorized prior, the average encoder KL splits
  into index-code MI + TC of the aggregate posterior + per-dimension KL to the prior (Eq. 2).
  Heavier β in β-VAE therefore penalizes all three; the authors claim TC is the term that
  actually drives factorial / disentangled codes.
- **β-TCVAE is a plug-in β-VAE replacement.** Objective (Eq. 4) uses α = γ = 1 and a single
  extra knob β on TC. Ablating index-code MI (α = 0) or swapping in a factorized normalizing-flow
  prior did not help much; tuning TC was the useful lever.
- **Estimator needs no extra hyperparameters.** Minibatch-weighted sampling estimates
  \(\log q(z)\) (and the product of marginals) from the current batch; biased (Jensen lower
  bound) but free of a discriminator / inner optimization. FactorVAE uses an equivalent TC
  penalty but the density-ratio trick, which they say underestimates TC and is fragile with
  fully connected nets.
- **MIG is classifier-free and axis-aligned.** For each known factor \(v_k\), take the gap
  between the largest and second-largest \(I(z_j;v_k)/H(v_k)\); average over factors. Bounded
  in [0, 1]; unlike Higgins / FactorVAE classifier scores it is unbiased for hyperparameter
  settings and applies to any latent family with estimable MI.
- **Better ELBO–disentanglement trade-off than β-VAE.** Across β, β-TCVAE keeps higher MIG at
  matched generative quality; large β in β-VAE over-penalizes index-code MI and hurts the
  latent. Median MIG (β = 6 vs β-VAE at β = 4) is highest among VAE / InfoGAN / FactorVAE on
  their box plots; FactorVAE is weaker on fully connected dSprites.
- **TC tracks disentanglement under this trainer.** Averaged over 40 seeds, mean TC vs mean MIG
  is strongly negative for β-TCVAE and weaker for β-VAE. The same TC level yields higher MIG
  under β-TCVAE.
- **Works with sampling bias.** On two-factor 3D-face pose with non-uniform, dependent, or
  correlated joints (Fig. 5), β-TCVAE still finds the factors more often than β-VAE / InfoGAN.
  Qualitatively, chairs pick up material and swivel (beyond β-VAE’s azimuth / size / legs /
  backrest); CelebA attributes (baldness, face width, gender, mustache) extrapolate farther
  than the entangled β-VAE codes.

## Methodology

- **Decomposition:** identify each training point with an index \(n\); write
  \(q(z)=\mathbb{E}_{p(n)}[q(z|n)]\). Split \(\mathbb{E}_n[\mathrm{KL}(q(z|n)\|p(z))]\) under
  a factorized \(p(z)\).
- **Minibatch-weighted sampling:** for a batch of size \(M\), estimate
  \(\mathbb{E}_{q(z)}[\log q(z)]\) by averaging \(\log\bigl(\tfrac{1}{NM}\sum_{j=1}^M q(z(n_i)|n_j)\bigr)\)
  so the mixture component that generated \(z\) is not missed.
- **Models:** convolutional or fully connected encoder/decoder VAEs with diagonal-Gaussian
  \(q(z|x)\) and \(p(z)=\mathcal{N}(0,I)\). dSprites uses MLP (InfoGAN kept conv for stability);
  3D faces use conv. Reported β: 4 for β-VAE, 6 for β-TCVAE; FactorVAE β swept in [1, 80] with
  double the iterations.
- **Eval:** dSprites (scale / rotation / posX / posY; shape treated as noise) and Paysan 3D
  faces (azimuth / elevation / lighting; identity as noise); qualitative chairs (Aubry) and
  CelebA. MIG estimated with a full data pass; compared to Higgins metric, FactorVAE majority
  vote, and InfoGAN (5 continuous codes + 5 noise, instance noise).

## Related

- extends [[2013-kingma-vae]] — same amortized ELBO / reparameterized VAE; isolates the TC
  already sitting inside the encoder KL
- extends [[2017-higgins-beta-vae]] — explains β-VAE’s success as an implicit TC penalty and
  reweights only that term; open PR, grey until merged
- benchmarks [[2018-kim-factor-vae]] — equivalent TC objective, different estimator
  (minibatch-weighted sampling vs density-ratio discriminator); open PR, grey until merged
- contrasts [[2019-rolinek-vae-pca-directions]] — Chen et al. push factorial codes via TC;
  Rolínek et al. explain when an ordinary / β-VAE instead aligns with local PCA directions
- introduces [[elbo-tc-decomposition]] — three-way KL split + β-TCVAE / MIG as the operational
  use of that split
- applies [[passive-latent-dimensions]] — dimension-wise KL is the per-axis complexity penalty
  that keeps unused codes near the prior; TC = 0 is also achieved by full collapse
- contrasts [[monosemantic-features-vs-polysemantic-neurons]] — generative-factor independence
  inside an end-to-end VAE vs post-hoc sparse features for LM superposition
- [[Sources MOC]]
- [[Autoencoder MOC]]
