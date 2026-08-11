---
title: "Neural networks and principal component analysis: Learning from examples without local minima"
type: source
status: done
date: 2026-08-11
source_kind: paper
tier: A
venue: "Neural Networks"
year: 1989
authors: ["Baldi", "Hornik"]
approx_citations: 1654
doi: "10.1016/0893-6080(89)90014-2"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/autoencoder
  - topic/dimensionality-reduction
  - method/autoencoder
---

# Neural networks and principal component analysis: Learning from examples without local minima

Baldi & Hornik, *Neural Networks* 1989. The **canonical linear autoencoder ↔ PCA** paper — proves that MSE training of a linear one-hidden-layer network has a unique global minimum equal to projection onto the leading principal subspace, and that every other critical point is a saddle.

## Summary

For layered **linear** feed-forward nets trained by quadratic loss (including backprop), the paper gives a complete spectral description of the error landscape \(E(A,B)=\sum_t\|y_t-ABx_t\|^2\). With a bottleneck of width \(p\), every critical global map \(W=AB\) is ordinary least-squares regression composed with an orthogonal projection onto some \(p\)-eigenvector subspace of a covariance built from the training pairs; in the **auto-associative** case \(x_t=y_t\), that covariance is \(\Sigma_{xx}\) and the unique local/global minimum is the orthogonal projection onto the first \(p\) principal components. All other index sets (and all rank-deficient critical points) are **saddles**, not spurious local minima. The factorization \(A,B\) is unique only up to invertible \(p\times p\) transforms, so the optimum fixes the **subspace**, not a preferred latent basis — the hinge later work uses when asking for ordered, axis-aligned PCs.

## Key claims / results

- **Unique minimum = leading PC subspace:** under distinct eigenvalues of \(\Sigma=\Sigma_{YX}\Sigma_{XX}^{-1}\Sigma_{XY}\), the sole local and global minimum of \(E\) at full rank \(p\) is projection onto eigenvectors for \(\lambda_1>\cdots>\lambda_p\); auto-association recovers the leading PCA subspace of \(\Sigma_{xx}\).
- **No bad local minima:** every other full-rank critical point (wrong eigenvector index set) and every rank-deficient critical point is a saddle; gradient methods can in principle stall on saddles but are not trapped in inferior basins.
- **Alternating convexity:** for fixed full-rank \(A\) (resp. \(B\)), \(E\) is strictly convex in \(B\) (resp. \(A\)) with closed-form minimizers — the landscape is PCA geometry plus easy block updates.
- **Basis ambiguity:** \(AB=(AC)(C^{-1}B)\) for invertible \(C\), so latent coordinates at the optimum need not be the ordered principal axes unless \(C\) is chosen specially (e.g. identity).
- **Generalization in closed form:** in auto-association, reconstruction error on a new pattern equals its distance to the learned \(p\)-PC subspace.

## Methodology

- Spectral / linear-algebra analysis of the quadratic loss for one linear hidden layer (affine case via mean subtraction or a bias unit); multi-hidden-layer linear nets collapse similarly.
- Characterizes critical points via orthogonal projectors commuting with the relevant covariance; proves saddle-ness by eigenvector-direction perturbations that strictly decrease \(E\).
- Situates auto-association relative to Bourlard & Kamp (1988) SVD analysis (comprised by these landscape results) and notes equivalence (up to \(C\)) with Oja-style Hebbian PCA on a single linear unit.

## Related

- background-for [[2020-bao-regularized-lae-pca]] — Bao sharpens the remaining invertible ambiguity: regularization that recovers *ordered, axis-aligned* PCs, not only the subspace
- background-for [[2006-hinton-deep-autoencoder]] — supplies the linear AE↔PCA baseline that deep nonlinear autoencoders are measured against
- extends [[1988-bourlard-autoassociation-svd]] — same linear auto-association setting; adds the full critical-point / saddle landscape that SVD optimality alone does not describe
- introduces [[linear-autoencoder-pca-equivalence]] — the foundational LAE↔PCA subspace theorem (and the \(C\)-ambiguity that blocks naive variance ranking)
- background-for [[choosing-latent-dimension]] — why a PCA variance ceiling is only well-posed once latent axes are ordered, not merely spanning the PC subspace
- [[Sources MOC]]
- [[Autoencoder MOC]]
