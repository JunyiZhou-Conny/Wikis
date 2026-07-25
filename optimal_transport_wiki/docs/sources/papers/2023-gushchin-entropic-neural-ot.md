---
title: "Entropic Neural Optimal Transport via Diffusion Processes"
type: source
status: done
date: 2026-07-25
source_kind: paper
tier: A
venue: "NeurIPS 2023"
year: 2023
authors: ["Gushchin", "Kolesov", "Korotin", "Vetrov", "Burnaev"]
approx_citations: 56
doi: "10.48550/arXiv.2211.01156"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/neural-ot
  - topic/wasserstein
  - method/neural-ot
  - method/entropic-ot
---

# Entropic Neural Optimal Transport via Diffusion Processes

Gushchin, Kolesov, Korotin, Vetrov & Burnaev, *NeurIPS 2023* (oral). **ENOT**: an end-to-end
neural solver for continuous **entropic OT** via a saddle-point reformulation of the dynamic
**Schrödinger Bridge** — the entropic counterpart to Korotin-style neural OT.

## Summary

Dual neural OT methods struggle with entropic OT: small entropy coefficients make the dual
numerically unstable, yet those small \(\varepsilon\) values are exactly what data→data tasks need for
mild, controllable stochasticity. ENOT sidesteps estimating \(H(\pi)\) from samples by lifting EOT
to its dynamic SB form (finite-energy diffusion closest in KL to a Wiener prior), then relaxing
the terminal-marginal constraint with a Lagrange potential \(\beta\). The resulting maximin
objective \(\sup_\beta\inf_{T_f}\mathcal{L}(\beta,T_f)\) is Monte-Carlo estimable from samples of
\(\mathbb{P}_0\), \(\mathbb{P}_1\), and an Euler–Maruyama simulation of the drift network \(f_\theta\). Optimal
\(T_{f^*}\) solves the SB; its endpoint coupling is the EOT plan. Empirically ENOT handles
\(\varepsilon\) down to \(0\), recovers Gaussian EOT plans better than LSOT/SCONES/DiffSB baselines, and
scales to colored-MNIST translation and CelebA unpaired super-resolution with FID competitive
with (and often better than) prior EOT solvers.

## Key claims / results

- Theorem 4.1 / Cor. 4.2: every saddle \((\beta^*,T_{f^*})\) of the relaxed DSB Lagrangian yields the
  SB process and the EOT plan \(\pi^{T_{f^*}}\); energy
  \(\mathbb{E}_{T_f}[\int\|f\|^2\,dt]\) replaces the hard-to-estimate entropy term.
- Theorem 4.3: total-variation error of the recovered process/plan is bounded by
  \(\sqrt{\epsilon_1+\epsilon_2}\) (inner/outer duality gaps) — without requiring ICNN convexity on \(\beta\).
- On Gaussian EOT (dims 2–128, \(\varepsilon=1\)), ENOT achieves the best \(\mathrm{BW}_2^2\)-UVP on the
  plan and intermediate SB marginals vs LSOT, SCONES, MLE-SB, DiffSB, FB-SDE.
- On colored MNIST 2→3 and CelebA unpaired \(2\times\) super-resolution, \(\varepsilon\) cleanly trades
  diversity (LPIPS variance) vs fidelity; ENOT remains stable at small \(\varepsilon\) where SCONES
  fails, with FID \(3.78\) at \(\varepsilon=0\) on CelebA (vs SCONES \(18.88\) at \(\varepsilon=100\)).
- Limitation: Euler–Maruyama simulation makes large-\(\varepsilon\) training memory-heavy (long
  backprop through the trajectory).

## Methodology

- Start from dynamic SB \(\inf_{T_f\in\mathcal{D}(\mathbb{P}_0,\mathbb{P}_1)}\mathrm{KL}(T_f\|W^\varepsilon)\); relax the
  \(t=1\) marginal with potential \(\beta\) to get Lagrangian \(\mathcal{L}(\beta,T_f)\).
- Parametrize drift \(f_\theta\) and potential \(\beta_\phi\); Algorithm 1 (ENOT) alternates SGD ascent on
  \(\phi\) with \(K_f\) inner descent steps on \(\theta\), estimating energy and terminal law via
  Euler–Maruyama.
- Inference is a single forward SDE simulation — no Langevin sampling of conditionals (contrast
  SCONES) and no multi-stage IPF loops (contrast DiffSB / MLE-SB).

## Related

- introduces [[neural-optimal-transport]] — end-to-end neural solver for continuous entropic OT plans via SB
- extends [[entropic-regularization-sinkhorn]] — continuous/sample-based EOT where Sinkhorn needs discrete supports
- applies [[monge-kantorovich-formulations]] — recovers the entropic Kantorovich plan as the SB endpoint coupling
- background-for [[wasserstein-distance]] — quadratic-cost EOT / \(\varepsilon\to 0\) unregularized \(\mathrm{W}_2\) as working geometry
- introduces [[schrodinger-bridge]] — saddle-point DSB reformulation that makes EOT trainable with neural drifts
- extends [[2023-korotin-neural-optimal-transport]] — same maximin neural-OT line; ENOT targets entropic/SB plans vs strong/weak (non-entropic) costs
- benchmarks [[2013-cuturi-sinkhorn-distances]] — discrete entropic OT baseline; ENOT is the continuous out-of-sample analogue
- [[Sources MOC]]
- [[Optimal Transport MOC]]
