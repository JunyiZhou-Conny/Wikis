---
title: "On the Translocation of Masses"
type: source
status: done
date: 2026-08-22
source_kind: paper
tier: A
venue: "Doklady Akademii Nauk SSSR"
year: 1942
authors: ["Kantorovich"]
approx_citations: 1600
doi: "10.1007/s10958-006-0049-2"
source_path: ""
tags:
  - source
  - domain/math
  - domain/literature
  - topic/optimal-transport
  - topic/wasserstein
---

# On the Translocation of Masses

Kantorovich, *Doklady AN SSSR* 1942 (English reprints: *Management Science* 1958;
*J. Mathematical Sciences* 2006). The two-page note that introduces the **Kantorovich
formulation** of optimal transport — couplings instead of maps — and the potential
criterion that is today's Kantorovich duality.

## Summary

On a compact metric space \(R\), two **mass distributions** \(\Phi,\Phi'\) of equal
total mass are to be matched. A **translocation** \(\Psi(e,e')\) is a nonnegative
bimeasure with those marginals (a coupling). Given a continuous work function \(r(x,y)\),
the cost of \(\Psi\) is \(\iint r\,d\Psi\). The **minimal translocation work**
\(W(\Phi,\Phi')\) is the infimum; compactness of the set of translocations gives
existence of a minimizer (not uniqueness). Kantorovich proves that \(\Psi\) is
minimal **iff it is potential**: there is a scalar \(U\) with
\(|U(x)-U(y)|\le r(x,y)\) everywhere and \(U(y)-U(x)=r(x,y)\) whenever \(\Psi\)
sends mass from \(x\) to \(y\). He already proposes \(W\) (with \(r=\rho\)) as
"in a sense the most natural" metric on mass distributions, and names two
applications: assigning consumption sites to production sites on a rail network,
and levelling earth (Monge's excavations-and-embankments problem).

## Key claims / results

- **Coupling formulation.** Transport is a linear problem over bivariate measures
  \(\Psi\) with \(\Psi(e,R)=\Phi(e)\) and \(\Psi(R,e')=\Phi'(e')\), not over
  maps. Equal total mass \(\Phi(R)=\Phi'(R)\) is required (the balanced constraint).
- **Existence.** A minimal translocation exists by compactness of \(\{\Psi\}\); it
  need not be unique.
- **Potential = optimality.** \(\Psi\) is minimal iff a potential \(U\) exists
  (1-Lipschitz w.r.t. \(r\), tight on the transport relation \(x\to y\)).
- **Sufficiency** is a dual calculation: for a potential plan,
  \(W(\Psi_0)=\int U\,d\Phi'-\int U\,d\Phi\), and any other plan costs at least as
  much because \(r\ge U(y)-U(x)\).
- **Necessity** constructs \(U\) on transport-connected components of a dense
  sequence, then glues components by a shift \(\mu\) whose interval is nonempty
  by minimality.
- **Practical test.** Attempting to build \(U\) either certifies optimality or
  exhibits a cheaper translocation — a descent method, not just a criterion.
- **Metric suggestion.** Taking \(r=\rho\) and \(W(\Phi,\Phi')\) metrizes the
  space of mass distributions (the later Wasserstein–Kantorovich–Rubinstein
  distance).
- **Applications.** (1) daily rail assignment of \(m\) plants to \(n\) consumers
  with \(\sum a_i=\sum b_k\); (2) earth-moving between two reliefs of equal
  volume. A computational development with Gavurin is deferred (published 1949).

## Methodology

Measure-theoretic linear programming on compact metric spaces. The dual object is
a scalar potential rather than a pair of potentials; the necessity proof is
constructive, chaining pairs with \(\Psi(U_x,U_y)>0\). No algorithm for a
numerical solution is given — Charnes's 1958 *Management Science* foreword already
flags this.

## Related

- introduces [[monge-kantorovich-formulations]] — the coupling / translocation
  relaxation of Monge, with a potential optimality criterion
- introduces [[wasserstein-distance]] — proposes \(W(\Phi,\Phi')\) as the natural
  metric on mass distributions when \(r=\rho\)
- background-for [[balanced-vs-unbalanced-ot]] — the equal-mass, exact-marginal
  baseline that unbalanced OT later relaxes
- background-for [[2019-peyre-computational-optimal-transport]] — the monograph's
  Kantorovich problem and dual start here
- background-for [[2013-cuturi-sinkhorn-distances]] — Cuturi regularizes this
  linear program
- background-for [[2018-chizat-unbalanced-ot-formulations]] — Chizat drops
  \(\Phi(R)=\Phi'(R)\) and the hard marginals
- [[Sources MOC]]
- [[Optimal Transport MOC]]
