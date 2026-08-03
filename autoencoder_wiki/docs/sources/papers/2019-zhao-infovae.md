---
title: "InfoVAE: Balancing Learning and Inference in Variational Autoencoders"
type: source
status: done
date: 2026-08-03
source_kind: paper
tier: A
venue: "AAAI 2019"
year: 2019
authors: ["Zhao", "Song", "Ermon"]
approx_citations: 300
doi: "10.1609/aaai.v33i01.33015885"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/vae
  - topic/autoencoder
  - method/mmd
  - method/infovae
---

# InfoVAE: Balancing Learning and Inference in Variational Autoencoders

Zhao, Song & Ermon, *AAAI 2019* (arXiv 1706.02262). The **canonical InfoVAE / MMD-VAE** paper — diagnoses ELBO failures (bad amortized inference + latent-code ignoring) and replaces them with an explicit trade-off between data fit, aggregate prior matching, and mutual information.

## Summary

Standard VAE training jointly optimizes a lower bound on likelihood and amortized inference quality, but with finite capacity the ELBO can favor fitting \(p_{\mathcal{D}}(x)\) over correct \(q_\phi(z|x)\approx p_\theta(z|x)\). Separately, flexible decoders (e.g. PixelCNN) make mutual information \(I(x;z)\) collapse: the model matches the data while setting \(q_\phi(z|x)\approx p(z)\). InfoVAE makes both preferences explicit — scale the aggregated-posterior divergence with \(\lambda\), add an MI weight \(\alpha\) — and rewrites the objective into a tractable form whose last term can be any strict divergence on \(q_\phi(z)\) vs \(p(z)\) (adversarial / Stein / **MMD**). Empirically, **MMD-VAE** is the stable, high-performing instantiation across sampling, posterior accuracy, and semi-supervised probes.

## Key claims / results

- **ELBO ≠ accurate inference:** even maximizing ELBO can drive \(D_{\mathrm{KL}}(q_\phi(z|x)\|p_\theta(z|x))\to\infty\) (Prop. 1; two-point Gaussian toy); on MNIST the aggregated \(q_\phi(z)\) systematically overestimates prior variance, especially with small \(N\).
- **Information preference:** with a decoder flexible enough to model \(p_{\mathcal{D}}(x)\) alone, both ELBO terms in the \(D_{\mathrm{KL}}(p_{\mathcal{D}}\|p_\theta)+\mathbb{E}[D_{\mathrm{KL}}(q\|p_{\mathrm{post}})]\) form hit zero while \(I_q(x;z)=0\).
- **InfoVAE family (Eq. 6):** \(\mathbb{E}[\log p_\theta(x|z)]-(1-\alpha)\mathbb{E}[D_{\mathrm{KL}}(q_\phi(z|x)\|p(z))]-(\alpha+\lambda-1)\,D(q_\phi(z)\|p(z))\). Special cases: ELBO (\(\alpha=0,\lambda=1\)), \(\beta\)-VAE (\(\alpha+\lambda-1=0\)), AAE (\(\alpha=1,\lambda=1\), JS).
- **Recommended knobs:** set \(\lambda\) so \(\mathcal{X}\)- and \(\mathcal{Z}\)-losses are comparable; \(\alpha=0\) for simple decoders, \(\alpha=1\) when information preference is a risk; prefer **MMD** over adversarial/Stein for stability.
- **Empirics (binarized MNIST, PixelCNN decoder):** MMD-VAE matches prior better, keeps class-balanced samples, trains faster/stabler than AAE, yields informative latents for semi-supervised SVM (ELBO latents ≈ chance), and best estimated log-likelihood in their table (MMD-VAE 80.76 vs ELBO 82.75 nats; lower better).

## Methodology

- Start from the ELBO rewrite in terms of \(D_{\mathrm{KL}}(q_\phi(z)\|p(z))\) and reverse conditional KL; add \(\lambda\) on aggregate matching and \(+\alpha I_q(x;z)\).
- Optimize reconstruction + weighted per-example KL via reparameterization; replace intractable \(D_{\mathrm{KL}}(q_\phi(z)\|p(z))\) with MMD (RBF kernel), Stein variational gradient, or a latent discriminator.
- Architectures: DCGAN-style nets for variance-overestimation studies; PixelCNN decoder when stressing information preference; latent dim 2 (viz) / 5–10 (metrics).

## Related

- extends [[2013-kingma-vae]] — keeps amortized encoder/decoder but generalizes ELBO with MI weight \(\alpha\) and scaled aggregate divergence \(\lambda\)
- contrasts [[2006-hinton-deep-autoencoder]] — reconstructive AE has no ELBO/inference trade-off; InfoVAE targets failures that appear once a prior-matching VAE objective is added
- introduces [[info-vae-objective]] — InfoVAE / MMD-VAE family for balancing inference quality vs latent information
- applies [[passive-latent-dimensions]] — information-preference / unused-\(z\) failure mode that \(\alpha>0\) and aggregate matching are meant to prevent
- contrasts [[vae-elbo-scrna-count-models]] — ELBO/KL path vs InfoVAE’s reconstruction + weighted aggregate \(D(q(z)\|p(z))\) (often MMD)
- contrasts [[probabilistic-vae-vs-count-autoencoder]] — InfoVAE stays a latent-variable generative AE, but changes *how* the prior and MI are enforced vs plain ELBO
- contrasts [[2018-tolstikhin-wasserstein-autoencoders]] — sibling aggregate-posterior MMD matching (WAE-MMD) from an OT primal; open PR, grey until merged
- extends [[2016-makhzani-adversarial-autoencoders]] — recovers AAE as InfoVAE with \(\alpha=\lambda=1\) and JS, adding \(\lambda\)/\(\alpha\) knobs and MMD; open PR, grey until merged
- [[Sources MOC]]
- [[Autoencoder MOC]]
