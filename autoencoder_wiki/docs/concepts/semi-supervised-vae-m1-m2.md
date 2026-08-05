---
title: Semi-supervised VAE (M1 / M2)
type: concept
status: done
date: 2026-08-05
tags:
  - concept
  - domain/ml
  - topic/vae
  - method/vae
  - method/semi-supervised
distilled_from:
  - "[[2014-kingma-semi-supervised-dgm]]"
  - "[[2013-kingma-vae]]"
  - "[[2021-xu-scanvi]]"
---

# Semi-supervised VAE (M1 / M2)

A **variational autoencoder** recipe for scarce labels: either (M1) learn a VAE embedding and classify in \(z\), or (M2) put the class \(y\) *inside* the generative model next to a continuous style latent \(z\), treating missing labels as latents.

## Why it matters / where it shows up

Most VAE notes in this wiki are unsupervised (scVI, Tybalt) or post-hoc SAE interpretability. Semi-supervised generative models are the bridge to **label-aware** descendants like [[2021-xu-scanvi]]: use abundant unlabeled \(x\) for density structure, and sparse \(y\) to pin class structure in the latent. Kingma et al. 2014 is the canonical M1/M2 reference.

## Details

- **M1 (latent-feature discriminative):** standard VAE \(p(z)p_\theta(x|z)\); \(q_\phi(z|x)\) features feed a separate classifier (e.g. TSVM).
- **M2 (generative SSL):** \(p(y)p(z)p_\theta(x|y,z)\); labeled ELBO \(\mathcal{L}(x,y)\) + unlabeled bound that sums over \(q_\phi(y|x)\); add \(\alpha\) classification loss so \(q_\phi(y|x)\) trains on labeled points too.
- **M1+M2:** stack — M2 in M1's embedding space; historically the strongest of the three on few-label MNIST.
- **Inference:** amortized MLPs + reparameterized SGVB; prediction is \(q_\phi(y|x)\).
- **Side effect:** fixing \(y\) vs \(z\) gives style–content (class vs within-class) separation for conditional generation.

## Related

- introduces [[2014-kingma-semi-supervised-dgm]] — canonical M1/M2 derivation and MNIST/SVHN/NORB results
- extends [[2013-kingma-vae]] — same ELBO + reparameterization; adds discrete \(y\) and labeled/unlabeled split
- background-for [[2021-xu-scanvi]] — scANVI applies label-conditioned semi-supervised VAE ideas to scRNA integration/annotation
- applies [[probabilistic-vae-vs-count-autoencoder]] — generative variational path (vs deterministic count AE + external labels)
