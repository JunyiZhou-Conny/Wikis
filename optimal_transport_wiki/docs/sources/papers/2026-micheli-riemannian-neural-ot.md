---
title: "Riemannian Neural Optimal Transport"
type: source
status: done
date: 2026-08-29
source_kind: paper
tier: A
venue: "ICML 2026"
year: 2026
authors: ["Micheli", "Cao", "Monod", "Bhatt"]
approx_citations: 0
doi: "10.48550/arXiv.2602.03566"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/math
  - domain/literature
  - topic/neural-ot
  - topic/wasserstein
  - method/neural-ot
---

# Riemannian Neural Optimal Transport

Micheli, Cao, Monod & Bhatt, *ICML 2026*. Neural OT maps that live on compact Riemannian
manifolds, with a proof that discrete-output manifold solvers cannot escape the curse of
dimensionality.

## Summary

Euclidean neural OT (ICNNs, maximin duals) learns an amortized map you can evaluate on new
points. On spheres, tori, and other compact manifolds the existing constructions either stay
Euclidean or discretize the map. Riemannian Convex Potential Maps (RCPM; Cohen et al. 2021)
write a c-concave potential as a min over finitely many squared-distance templates, so the
induced map \(T_\varphi(x)=\exp_x(-\nabla\varphi(x))\) can only hit those finite sites.

This paper proves that *any* discrete-output map on a compact Riemannian manifold inherits a
quantization lower bound: RMSE against the true OT map is at least \(C m^{-1/p}\) when the
pushforward is supported on \(m\) points and the target is absolutely continuous (Thm 3.1).
Hitting error \(\delta\) therefore needs \(m \ge (C/\delta)^p\). Riemannian Neural OT (RNOT)
avoids that trap. A neural net on a landmark-distance embedding supplies a continuous
prepotential; the c-transform enforces c-concavity; the map is the McCann exponential formula.
Under Hölder regularity the parameter count needed for accuracy \(\varepsilon\) is polynomial
in \(\varepsilon^{-1}\), not exponential in dimension.

## Key claims / results

- **CoD barrier (Thm 3.1, Cor 3.2).** Any \(T\) with \(\#\mathrm{supp}(T_\#\mu)\le m\)
  satisfies \(\mathrm{RMSE}_\mu(T,T^\star)\ge C m^{-1/p}\). RCPM maps sit in that class, so
  the barrier is not an optimization failure. It is the parameterization.
- **Universality (Thm 4.1).** If the feature map \(\phi:M\to\mathbb{R}^n\) is continuous and
  injective and the Euclidean class \(\mathcal{F}\) is ucc-dense, then c-transforms of
  pullbacks \(f\circ\phi\) induce maps \(T_k(x)=\exp_x(-\nabla\varphi_k(x))\) that converge
  to the true Riemannian OT map \(\mu\)-a.e.
- **Polynomial rates (Thm 5.1, Cor 5.2, Thm 5.3).** For a \(C^{kp,1}\) prepotential and
  non-affine piecewise-linear activations, some network with
  \(W_\varepsilon=O(\varepsilon^{-4p/3(kp+1)})\) parameters and
  \(L_\varepsilon=O(\varepsilon^{-2p/3(kp+1)})\) layers approximates the potential uniformly
  to \(\varepsilon\). The induced map is then pointwise \(O(\sqrt{\varepsilon})\) close on a
  full-\(\mu\)-measure set.
- **Experiments.** Continental drift on \(S^2\) (GPlates coastlines, 150 Ma \(\to\) present):
  the learned \(T_t(x)=\exp_x(-t\nabla\varphi(x))\) traces plate-like geodesics with no
  tectonic labels. On wrapped-normal targets over \(S^n\) and \(T^n\), RCPM wins the low-d
  KL on \(S^2\) (0.0037, ESS 0.996) while RNOT stays flat as dimension grows and RCPM
  collapses. FPS landmarks and LogSumExp inner-loop init are the ablations that move the
  needle.
- **Limits they own.** Compact manifolds only. Rates need regularity of the prepotential.
  Training cost is the inner Riemannian solve for the c-transform. The paper does not claim
  a win on every low-d KL number.

## Methodology

- Ground cost is \(c(x,y)=\tfrac12 d(x,y)^2\). McCann (2001): if \(\mu\ll\mathrm{vol}_M\),
  the OT map is \(T(x)=\exp_x(-\nabla\varphi(x))\) for a c-concave potential.
- Feature map: geodesic distances to landmarks, either random or farthest-point sampling.
  Landmarks embed functions on \(M\). They do not discretize the map's range.
- Hypothesis class: \(\varphi=(f\circ\phi)^c\) for an MLP \(f\). c-concavity is built in.
- Train the Kantorovich semi-dual
  \(J(\psi)=\mathbb{E}_{x\sim\mu}[\psi^c(x)]+\mathbb{E}_{y\sim\nu}[\psi(y)]\)
  from samples. No Jacobian log-det. Inner c-transform by Riemannian gradient descent,
  warm-started from a target-sample LogSumExp softmin; envelope theorem stops gradients
  through the argmin.
- Synthetic protocol: 2-layer width-128 MLP, 128 landmarks, batch 256, 1000 outer steps,
  up to 2500 inner solves. Baselines: RCPM, Riemannian CNFs, Moser Flows.

## Related

- introduces [[riemannian-ot]] — continuous neural parameterization of McCann maps on compact manifolds
- extends [[neural-optimal-transport]] — same amortized dual/map idea, now intrinsic to \((M,g)\)
- applies [[monge-kantorovich-formulations]] — semi-dual Kantorovich + McCann exponential map
- background-for [[wasserstein-distance]] — \(W_2\) with geodesic cost \(\tfrac12 d^2\)
- extends [[2023-korotin-neural-optimal-transport]] — Euclidean neural OT (strong/weak plans) lifted off \(\mathbb{R}^d\)
- benchmarks [[2023-bunne-cellot-neural-ot]] — sibling ICNN Monge maps; CellOT is Euclidean \(W_2\), RNOT is manifold \(W_2\)
- [[Sources MOC]]
- [[Optimal Transport MOC]]
