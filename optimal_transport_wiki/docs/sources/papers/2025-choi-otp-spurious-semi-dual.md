---
title: "Overcoming Spurious Solutions in Semi-Dual Neural Optimal Transport"
type: source
status: done
date: 2026-08-21
source_kind: paper
tier: A
venue: "ICML 2025"
year: 2025
authors: ["Choi", "Choi", "Kwon"]
approx_citations: 5
doi: "10.48550/arXiv.2502.04583"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/neural-ot
  - topic/wasserstein
  - method/neural-ot
---

# Overcoming Spurious Solutions in Semi-Dual Neural Optimal Transport

Jaemoo Choi, Jaewoong Choi & Dohyun Kwon, *ICML 2025*. **OTP** — a smoothing
fix for **fake maximin solutions** in semi-dual neural OT (SNOT). Tier A (ICML);
early-cite (~5 Semantic Scholar; OpenAlex undercounts the arXiv-first record).

## Summary

Semi-dual neural OT (Fan / Rout / Makkuva-style) trains a potential \(V\) and a
map \(T\) as the maximin
\(\sup_V\inf_T\int c(x,T(x))-V(T(x))\,d\mu+\int V\,d\nu\). The true pair
\((V^\star,T^\star)\) is a maximin solution, but **not every** maximin pair is
an OT map — \(T^\dagger\) can miss \(\nu\) entirely (the paper's *fake /
spurious solution* problem). The authors give a source-measure condition that
kills the ambiguity, then **OTP**: convolve \(\mu\) with Gaussian (or VP)
noise so the condition holds, train SNOT on \(\mu_{\varepsilon_k}\), and anneal
\(\varepsilon_k\searrow\varepsilon_{\min}>0\). The induced plans
\(\pi_k^\star=(\mathrm{Id},T_k^\star)_{\#}\mu_{\varepsilon_k}\) converge weakly
(subsequence) to a Kantorovich plan of \((\mu,\nu)\). That lets OTP represent
**stochastic** plans when no Monge map exists (colorization), and it beats
OTM / NOT / DIOTM / DSBM / ASBM on several unpaired I2I FID numbers.

## Key claims / results

- **Thm. 3.1 (quadratic cost).** If \(\mu\) puts no mass on Hausdorff-dimension
  \(\le d-1\) sets, a unique Monge map \(T^\star\) exists and the \(c\)-transform
  argmin \(\mathcal{D}_x=\arg\min_y[c(x,y)-V^\star(y)]\) is a singleton
  \(\mu\)-a.s. — so the SNOT \(T\)-parametrization is well-defined. Cor. 3.3:
  if both measures are absolutely continuous with positive density on a
  bounded target domain, the maximin pair is unique.
- **Failure cases when the condition fails** (even with a unique Monge map):
  perpendicular segments (any map is cost-optimal; constant \(T\equiv 0\) is a
  valid maximin); parallel segments (unique \(T^\star=(x_1,1)\), but SNOT
  accepts any height \(a\)); one-to-many (only a Kantorovich plan exists;
  deterministic *or* \(T(x,z)\) SNOT still collapses to a single branch —
  Prop. 3.4).
- **Thm. 4.1.** Absolute-continuous \(\mu_{\varepsilon_k}\rightharpoonup\mu\)
  \(\Rightarrow\) OT plans of \((\mu_{\varepsilon_k},\nu)\) converge weakly
  along a subsequence to an OT plan of \((\mu,\nu)\). Gaussian and
  variance-preserving convolutions both satisfy the hypotheses.
- Synthetics (Perpendicular / One-to-Many, \(d\in\{2,4,16,64\}\)): OTP keeps
  \(D_{\mathrm{target}}=W_2^2(T_{\#}\mu,\nu)\) and cost error controlled where
  OTM / OTM-s blow up (e.g. \(d=16\) one-to-many: OTP \(0.057/0.65\) vs OTM
  \(71/73\)).
- MNIST→CMNIST colorization: OTM-s mode-collapses to one color (FID 62.4);
  OTP hits RGB modes (FID 3.18). I2I FID: Wild→Cat \(9.66\) (vs DIOTM 10.72,
  OTM 12.42); Male→Female \(128\times128\) \(6.38\) (vs DIOTM 7.40, OTM 7.55,
  ASBM 16.08).
- Limitations (authors): Thm. 4.1 is subsequence-only; Thm. 3.1 is sufficient,
  not necessary-and-sufficient; they stop annealing at \(\varepsilon_{\min}>0\)
  for stability.

## Methodology

- Start from the Kantorovich semi-dual \(S(\mu,\nu)=\sup_{V\in S_c}\int V^c\,d\mu+\int V\,d\nu\)
  with \(V^c(x)=\inf_y[c(x,y)-V(y)]\), and parametrize
  \(T_\theta(x)\in\arg\min_y[c(x,y)-V_\phi(y)]\).
- Smooth: \(\tilde x=x+\sqrt{\varepsilon_k}z\) or
  \(\tilde x=\sqrt{1-\varepsilon_k}\,x+\sqrt{\varepsilon_k}z\),
  \(z\sim\mathcal{N}(0,I)\); schedule \(\varepsilon_k\) as in score-based SDEs
  (Song et al. 2021).
- Alg. 1: at each \(\varepsilon_k\), ascend \(V_\phi\) on
  \(-V(T(\tilde x))+V(y)\), then \(K_T\) inner steps descending
  \(c(\tilde x,T(\tilde x))-V(T(\tilde x))\) (standard SNOT / GAN schedule).
- Inference / eval compares \(x\mapsto T_\theta(x_{\varepsilon_{\min}})\) to
  \(T^\star\); quadratic cost \(c(x,y)=\alpha\|x-y\|^2\).

## Related

- extends [[neural-optimal-transport]] — diagnoses fake SNOT maximins and anneals a smoothed source so the learned map/plan is actually OT
- applies [[monge-kantorovich-formulations]] — semi-dual \(c\)-transform; OTP targets Kantorovich plans when no Monge map exists
- background-for [[wasserstein-distance]] — working geometry is \(W_2\); errors reported as \(W_2^2\) to \(\nu\) and to the OT cost
- extends [[2023-korotin-neural-optimal-transport]] — same maximin neural-OT line; OTP treats *strong* semi-dual fake solutions (Korotin flags the weak-OT saddle; stochastic \(T(x,z)\) alone does not fix SNOT)
- benchmarks [[2023-bunne-cellot-neural-ot]] — sibling neural dual (ICNN Monge maps); OTP keeps a free \(T_\theta,V_\phi\) pair and regularizes \(\mu\) instead of convexity
- grey-links [[2025-choi-diotm-displacement-interpolation]] — same first-author I2I/SNOT line; DIOTM regularizes the *potential* via HJB/DI, OTP regularizes the *source* (pending open PR)
- [[Sources MOC]]
- [[Optimal Transport MOC]]
