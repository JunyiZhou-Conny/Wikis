---
title: "Auto-association by multilayer perceptrons and singular value decomposition"
type: source
status: done
date: 2026-08-13
source_kind: paper
tier: A
venue: "Biological Cybernetics"
year: 1988
authors: ["Bourlard", "Kamp"]
approx_citations: 1231
doi: "10.1007/BF00332918"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - topic/dimensionality-reduction
  - method/autoencoder
---

# Auto-association by multilayer perceptrons and singular value decomposition

Bourlard & Kamp, *Biological Cybernetics* 1988. The **canonical auto-associative MLP ↔ SVD / Karhunen–Loève** paper — proves that a bottleneck autoencoder with linear outputs has an optimal solution given by singular value decomposition, so hidden-unit nonlinearities are unnecessary for auto-association.

## Summary

For an MLP trained in **auto-association** (identity mapping) with a narrow hidden layer \(p < n\) and **linear outputs**, minimizing squared reconstruction error is exactly a **best rank-\(p\) matrix approximation** problem. After centering via output biases, the optimum is the truncated SVD of the training matrix (equivalently, projection onto the leading \(p\) principal components / Karhunen–Loève subspace). Sigmoidal hidden units can only *approximate* this linear optimum (by operating in their locally linear regime with small activations); they do not improve upon it. Closed-form SVD weights therefore replace iterative error back-propagation for this architecture, and random-init EBP is shown to stall in inferior local minima on a speech-cepstrum example.

## Key claims / results

- **Hidden nonlinearities are useless for auto-association:** with linear outputs and \(p < n\), the MSE-optimal encoder/decoder is obtained by purely linear algebra (SVD / low-rank approximation); the sigmoid at the bottleneck is theoretically of no help.
- **Optimum = truncated SVD / KL:** after mean removal, \(W_2 H'\) must be the best rank-\(p\) approximation of the centered data matrix \(X'\); the network projects inputs onto the subspace spanned by the first \(p\) principal components.
- **Biases enforce mean matching:** optimal output bias forces average reconstructed vectors to equal average inputs and reduces the problem to zero-mean patterns; output covariance is the best rank-\(p\) approximation of input covariance.
- **Latent basis freedom:** the centered hidden codes are determined only up to an arbitrary invertible \(p\times p\) scaling \(T\) — subspace recovery, not a preferred latent basis.
- **EBP vs closed form:** initializing EBP at the SVD solution yields no further MSE improvement; random-weight EBP repeatedly lands in worse local minima on the reported experiment.
- **Scope:** results require linear outputs and a compressive bottleneck; deeper *expansion then bottleneck* nets (hidden width \(q > n\) around the bottleneck) can do nonlinear preprocessing where linear algebra no longer gives the full solution.

## Methodology

- Frobenius-norm analysis of one-hidden-layer auto-associative MLPs; rewrite training as SVD of the column-centered data matrix \(X'\).
- Derive closed-form \(W_1, W_2, w_1, w_2\) for linear hidden units; extend to sigmoids via local linearization with small \(\|T\|\).
- Speech experiment: 60 sixteen-dimensional cepstral vectors, rank-5 bottleneck; SVD initialization vs random-init EBP.

## Related

- background-for [[2020-bao-regularized-lae-pca]] — Bourlard gives the SVD/KL *subspace* optimum; Bao adds regularizers that recover *ordered, axis-aligned* PCs
- background-for [[2006-hinton-deep-autoencoder]] — supplies the linear AE≡PCA/SVD baseline that deep nonlinear autoencoders are measured against
- background-for [[1989-baldi-lae-pca]] — same linear auto-association setting; Baldi adds the full critical-point / saddle landscape (grey until that PR merges)
- introduces [[linear-autoencoder-pca-equivalence]] — the foundational auto-associative MLP ↔ truncated SVD / PC-subspace theorem
- background-for [[choosing-latent-dimension]] — bottleneck width \(p\) selects the PC subspace dimension; variance ceilings still need ordered axes beyond plain SVD recovery
- [[Sources MOC]]
- [[Autoencoder MOC]]
