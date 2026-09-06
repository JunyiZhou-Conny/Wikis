---
title: "HOTA: Hamiltonian framework for Optimal Transport Advection"
type: source
status: done
date: 2026-09-06
source_kind: paper
tier: A
venue: "ICLR 2026"
year: 2026
authors: ["Buzun", "Shlenskii", "Bobrin", "Dylov"]
approx_citations: 0
doi: "10.48550/arXiv.2507.17513"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/neural-ot
  - topic/wasserstein
  - method/neural-ot
---

# HOTA: Hamiltonian framework for Optimal Transport Advection

Buzun, Shlenskii, Bobrin & Dylov, *ICLR 2026*. A **density-free HJB dual** for dynamical OT
(generalized Schrödinger bridge): one neural value function is both the Kantorovich potential
and the optimal-control Hamiltonian.

## Summary

Static Monge–Kantorovich OT only sees the terminal coupling; the path it induces is a
cost-determined geodesic and cannot dodge obstacles or follow a state potential \(U\). HOTA
treats the **generalized Schrödinger bridge** — controlled diffusion
\(\mathrm{d}x_t=v(t,x_t)\,\mathrm{d}t+\sigma\,\mathrm{d}W_t\) with Lagrangian
\(\mathcal{L}=\|v\|^2/2+U(x)\) — as a Kantorovich dual. The \(c\)-transform of the terminal
potential \(g\) is the value function \(s(t,x)\) of that control problem; \(s\) solves an HJB
PDE with \(s(1,\cdot)=-g\), and the optimal drift is \(v^*=-\nabla_x s\). Training never models
intermediate densities \(\rho_t\): a potential-matching loss enforces \(\beta\)-marginality, an
HJB residual (with EMA target net + replay buffer) enforces trajectory optimality, and adaptive
gradient balancing keeps the two losses on the same scale. The method is claimed to work when
\(U\) is non-smooth, unlike GSBM-style matching that needs a differentiable state cost and
Gaussian conditionals.

## Key claims / results

- **Theorem 1 (dual GSB).** Under the kinetic-plus-potential Lagrangian, dynamical OT is
  equivalent to \(\max_{s(1,\cdot)}\{\mathbb{E}_\alpha s(1,x_1)-\mathbb{E}_\beta s(1,y)\}\)
  subject to the HJB
  \(-\partial_t s=-\tfrac12\|\nabla_x s\|^2+U(x)+\tfrac{\sigma^2}{2}\mathrm{tr}\{\nabla^2 s\}\).
  The first term is a discriminator for \(\beta\); the second term is path optimality.
- Viscosity uniqueness of the HJB when \(U\) is bounded and \(\sigma>0\) (coercive Hamiltonian).
- Optimal control is closed-form: \(v_t^*=-\nabla_x s(t,x_t)\); trajectories are Euler–Maruyama
  rolls of that policy. No intermediate-density model.
- On Stunnel / Vneck / GMM (Liu et al. GSBM suite) and the near-nonsmooth BabyMaze / Slit / Box
  suite, HOTA beats NLSB, NLOT, and GSBM on both **feasibility** \(W_2(T_\#\alpha,\beta)\) and
  **optimality** (integral path cost). Largest gap on GMM (feasibility \(0.19\) vs GSBM \(4.13\);
  cost \(80\) vs \(229\)).
- Scales on \(N\)-sphere barrier problems and a \(d=1000\) opinion-depolarization control task
  (vs DeepGSB / GSBM).
- Ablation: dropping the replay buffer wrecks feasibility (Vneck \(0.002\to 16.47\)); dropping
  gradient balancing does the same on Stunnel / GMM. Raising \(\lambda_a\) or \(\lambda_{\mathrm{hjb}}\)
  trades feasibility for lower path cost.
- Limitations (authors): sensitive to Fourier time encoding; a single MLP must serve as both
  control value and Kantorovich potential — stronger architectures left open. Very new (0 cites
  at ingest).

## Methodology

- Start from Korotin-style weak / stochastic OT: \(c(x,\mu)\) is the infimal expected path cost
  of a controlled process from \(x\) to \(\mu\); the Kantorovich dual uses the \(c\)-transform
  over stochastic maps.
- Identify \(g^c(x)\) with the HJB value \(s(0,x)\) and set \(s(1,x)=-g(x)\). Substitute
  \(\mathcal{L}=\|v\|^2/2+U\) to get \(v^*=-\nabla s\) and the constrained dual of Theorem 1.
- Parameterize \(s_\theta(t,x)\) as an MLP with frequency-normalized Fourier time features
  (\(f\in[1,20]\)).
- Losses: \(L_{\mathrm{pot}}\) = batch estimate of \(\mathbb{E}s_\theta(1,x_T)-\mathbb{E}s_\theta(1,y)\);
  \(L_{\mathrm{hjb}}\) = squared HJB residual against an EMA target \(\overline{s}\), plus an
  optional angular-acceleration regularizer \(\lambda_a\|a\|\) that straightens paths.
- Data for \(L_{\mathrm{hjb}}\): linear interpolants of \((\alpha,\beta)\) for the first \(N_0\)
  steps, then a replay buffer of simulated trajectories (only the first traj of each batch is
  stored).
- Update: \(g=g_{\mathrm{pot}}+\lambda_{\mathrm{hjb}}\,\alpha\,g_{\mathrm{hjb}}\) with EMA-scaled
  \(\alpha=\|\nabla L_{\mathrm{pot}}\|/\|\nabla L_{\mathrm{hjb}}\|\). Adam + cosine decay,
  70k steps, batch 1024, <10 min on an RTX 3090.

## Related

- applies [[monge-kantorovich-formulations]] — terminal \(\beta\)-matching is a Kantorovich dual over \(g\); \(s(1,\cdot)=-g\)
- applies [[neural-optimal-transport]] — one network parameterizes the dual potential *and* the HJB value / drift
- background-for [[wasserstein-distance]] — feasibility is reported as \(W_2(T_\#\alpha,\beta)\); Lagrangian reduces to kinetic energy when \(U=0\)
- extends [[2023-korotin-neural-optimal-transport]] — reuses NOT's \(c\)-transform over stochastic maps, but for controlled *paths* with state cost \(U\) rather than a static weak plan
- applies [[2023-bunne-cellot-neural-ot]] — sibling neural dual: CellOT recovers a static ICNN Monge map; HOTA recovers a time-dependent drift
- background-for [[2019-peyre-computational-optimal-transport]] — cites the monograph for the static / computational backdrop HOTA leaves for a dynamical dual
- [[Sources MOC]]
- [[Optimal Transport MOC]]
