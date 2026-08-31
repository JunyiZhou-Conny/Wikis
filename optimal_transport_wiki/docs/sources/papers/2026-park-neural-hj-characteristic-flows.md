---
title: "Neural Hamilton–Jacobi Characteristic Flows for Optimal Transport"
type: source
status: done
date: 2026-08-31
source_kind: paper
tier: A
venue: "ICLR 2026"
year: 2026
authors: ["Park", "Liu", "Zhou", "Osher"]
approx_citations: 0
doi: "10.48550/arXiv.2510.01153"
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

# Neural Hamilton–Jacobi Characteristic Flows for Optimal Transport

Park, Liu, Zhou & Osher, *ICLR 2026*. A **single-network, min-only** neural OT solver: the
viscosity solution of the Hamilton–Jacobi (HJ) equation yields **closed-form bidirectional
Monge maps** via the method of characteristics, without ODE integration or adversarial duals.

## Summary

Standard neural OT either trains a min–max dual (two nets, unstable) or a dynamical flow (ODEs
at train and test time). This paper parameterizes the HJ potential \(u_\theta(x,t)\) with one
implicit neural representation and recovers the OT map from **straight-line characteristics**
\(T(x)=x+t_f\nabla h(\nabla u)\). An implicit residual of the viscosity formula replaces PINN-style
HJ penalties; an energy-distance MMD term supplies the missing initial condition \(g\) from
samples. The same \(u_\theta\) gives the inverse map by evaluating at \(t=t_f\). Quadratic cost
is the running example (\(W_2\)); the construction applies to strictly convex difference costs
\(\ell(x-y)\) and to class-conditional transport.

## Key claims / results

- Viscosity solution of the Benamou–Brenier HJ equation characterizes both forward and backward
  OT maps in closed form (Prop. 4.1); characteristics are straight lines because \(\dot p=0\).
- **Consistency (Thm. 5.1):** if the combined HJ+MMD loss is zero and the recovered map is
  bijective with positive-definite Jacobian, both directions are the \(W_2\) OT maps.
- **Stability (Thm. 5.4, Gaussians, quadratic parameterization):**
  \(\|u_\theta-u^*\|_\infty+\|T-T^*\|_\infty\le C(\mathcal{L}_{\mathrm{HJ}}^{1/3}+\mathcal{L}_{\mathrm{MMD}}^{1/4})\);
  MMD alone is non-unique, the HJ residual selects the OT map.
- High-dimensional Gaussians (\(d=2\ldots64\)): NCF UVP is \(0.010\)–\(0.858\), beating strong NOT
  (77–197), WGAN-QC, and LS; MM-v1 (ICNN min–max) is slightly more accurate at high \(d\) but
  \(>20\times\) slower to train and much heavier in memory.
- Color transfer (CycleGAN winter/summer, Monet, van Gogh): best EMD and histogram intersection
  vs histogram matching, Reinhard, NOT, and MM-v1.
- Class-conditional Fashion-MNIST\(\to\)MNIST (in a \(\beta\)-VAE latent): accuracy \(83.42\%\)
  vs GNOT \(83.22\%\) and NOT \(10.96\%\); raw FID \(18.27\) is decoder-limited (FID to VAE
  reconstructions \(2.73\)).
- Limitation: high-\(d\) image transport is done in a VAE latent; stability is proved only for a
  quadratic potential class, not general nets.

## Methodology

- Cost \(c(x,y)=\ell(x-y)\) with \(\ell\) l.s.c., strictly convex; Hamiltonian \(h=\ell^*\);
  OT map \(T^*(x)=x+\nabla h(\nabla\varphi^*)\) (Santambrogio). Dynamical form is Benamou–Brenier;
  optimality is the HJ equation \(\partial_t u+h(\nabla u)=0\).
- Implicit viscosity formula \(u=-t h(\nabla u)+t\nabla u^\top\nabla h(\nabla u)+g(x-t\nabla h(\nabla u))\),
  with \(g\) replaced by \(u_\theta(\cdot,0)\). Loss: Monte-Carlo \(\mathcal{L}_{\mathrm{HJ}}\) plus
  \(\lambda\) times energy-distance MMD (\(k(x,y)=-\|x-y\|_2\)) between \(T_\#\mu\) and \(\nu\).
- Class-conditional variant keeps the same HJ residual and averages MMD over \(K\) labeled
  class pairs.
- Ablation: replacing the implicit residual by a PINN HJ penalty (HJ-PINN) yields crossing,
  non-optimal trajectories.

## Related

- applies [[neural-optimal-transport]] — single-net HJ parameterization of the OT map vs ICNN / maximin duals
- applies [[monge-kantorovich-formulations]] — recovers the Monge map from the HJ dual potential of the dynamical problem
- background-for [[wasserstein-distance]] — quadratic \(\ell=\tfrac12\|\cdot\|^2\) experiments are \(W_2\) maps
- benchmarks [[2023-korotin-neural-optimal-transport]] — strong/weak NOT is the main neural-OT baseline (2D maps, Gaussian UVP, color transfer)
- extends [[2023-bunne-cellot-neural-ot]] — same neural-map goal (out-of-sample Monge maps) without ICNN min–max; cites CellOT as the biomedical OT-map use case
- [[Sources MOC]]
- [[Optimal Transport MOC]]
