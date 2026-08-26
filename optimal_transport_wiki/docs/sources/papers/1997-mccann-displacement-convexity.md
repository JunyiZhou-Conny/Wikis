---
title: "A Convexity Principle for Interacting Gases"
type: source
status: done
date: 2026-08-26
source_kind: paper
tier: A
venue: "Advances in Mathematics"
year: 1997
authors: ["McCann"]
approx_citations: 1200
doi: "10.1006/aima.1997.1634"
source_path: ""
tags:
  - source
  - domain/math
  - domain/literature
  - topic/wasserstein
  - topic/optimal-transport
---

# A Convexity Principle for Interacting Gases

McCann, *Advances in Mathematics* 1997. The paper that put a usable convex structure on
probability measures: **displacement interpolation** along Brenier's monotone map, and
**displacement convexity** of the energies that live on that path.

## Summary

Ordinary convex combination of densities is the wrong interpolation for an attracting gas.
A Dirac at \(x\) minimizes the interaction energy \(G\), but \((1-t)\delta_x + t\delta_y\)
does not. McCann instead moves mass along straight lines from \(x\) to its image \(y(x)\)
under Brenier's gradient of a convex potential, and defines the interpolant by push-forward,

\[\rho_t := \bigl[(1-t)\,\mathrm{id} + t\nabla\psi\bigr]_{\#}\rho, \qquad \nabla\psi_{\#}\rho=\rho'.\]

Along this path both the internal energy \(U(\rho)=\int A(\rho)\,dx\) and the interaction
energy \(G(\rho)=\tfrac12\iint V(x-y)\,d\rho(x)\,d\rho(y)\) become convex in \(t\). The
total energy \(E=U+G\) then has a ground state that is unique up to translation, even though
\(E\) itself is not convex on densities. The same estimates recover Brunn–Minkowski for
sets and, as a remark, saturate Prékopa–Leindler.

## Key claims / results

- **Displacement interpolation** (Def. 1.1) is a genuine convex structure on absolutely
  continuous probabilities: endpoints are recovered, the path stays absolutely continuous,
  and it is symmetric and reparameterization-consistent (Prop. 1.3). Gaussians stay
  Gaussian; the interpolating covariance is the unique positive matrix solving the
  linear-map equation (Ex. 1.7).
- **Potential energy is displacement convex** (Prop. 1.2). If \(V\) is strictly convex,
  the inequality is strict unless \(\rho'\) is a translate of \(\rho\).
- **Internal energy is displacement convex** (Thm. 2.2) under (A1): \(\lambda^d A(\lambda^{-d})\)
  convex and non-increasing. Physically this is \(P(\varrho)/\varrho^{(d-1)/d}\) non-decreasing.
  Strict unless the Aleksandrov Hessian of \(\psi\) is the identity \(\rho\)-a.e.
- \(\|\rho_t\|_q^{-p/d}\) is concave for Hölder conjugates \(p,q\), and affine on dilates
  (Thm. 2.3). The case \(A(\varrho)=-\varrho^{(d-1)/d}\) is Brunn–Minkowski (Rmk. 2.4);
  the displacement interpolant of two sets sits inside their Minkowski combination and is
  typically strictly smaller (Rmk. 2.5).
- **Existence and uniqueness of a ground state** (Thm. 3.1) for strictly convex \(V\)
  under (P1)–(P2). The minimizer can be taken even. If \(V\) is only spherically symmetric,
  uniqueness up to translation still holds when (P1) is strict (Thm. 3.3).
- The change-of-variables formula for monotone maps (Thm. 4.4) makes the Monge–Ampère
  equation \(\rho'(\nabla\psi(x))\det D^2\psi(x)=\rho(x)\) hold a.e. in the Aleksandrov sense
  (Rmk. 4.5).

## Methodology

- Build the interpolant from Brenier's polar factorization (and McCann's 1995 Duke
  extension to general probabilities): \(\nabla\psi\) is the unique \(\rho\)-a.e. cyclically
  monotone map pushing \(\rho\) onto \(\rho'\).
- Prove \(G(\rho_t)\) convex by change of variables plus convexity of \(V\) in the
  Lagrangian coordinates. Prove \(U(\rho_t)\) convex by a local-cube argument: the
  Jacobian \(\det[(1-t)I+t D^2\psi]\) has concave \(d\)-th root (Hadwiger–Ohmann /
  AM–GM), and (A1) turns that into convexity of the integrand.
- Existence by weak-* compactness after displacement-symmetrizing the minimizing
  sequence (\(\rho \mapsto \rho \mathbin{\tilde t}_{1/2} \rho(-\,\cdot\,)\)) so mass cannot
  escape. Uniqueness is immediate from strict displacement convexity.

## Related

- introduces [[displacement-convexity]] — the interpolant and the convexity principle
- applies [[wasserstein-distance]] — the path \(\rho_t\) is the constant-speed geodesic for \(W_2\)
- applies [[monge-kantorovich-formulations]] — interpolates along Brenier's monotone Monge map
- background-for [[2019-peyre-computational-optimal-transport]] — the monograph's displacement-interpolation / geodesic chapter
- [[Sources MOC]]
- [[Optimal Transport MOC]]
