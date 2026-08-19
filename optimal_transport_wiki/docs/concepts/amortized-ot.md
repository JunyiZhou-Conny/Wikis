---
title: Amortized optimal transport
type: concept
status: done
date: 2026-08-19
tags:
  - concept
  - domain/ml
  - topic/neural-ot
  - method/sinkhorn
distilled_from:
  - "[[2025-geuter-universal-neural-ot]]"
  - "[[2013-cuturi-sinkhorn-distances]]"
---

# Amortized optimal transport

Learn a **function of measure pairs** that predicts an OT solution (dual potentials, plan, or
cost) for *new* instances, instead of running an iterative solver from scratch on each pair.

## Why it matters / where it shows up

Applications that call OT inside an inner loop (minibatch couplings, barycenters, single-cell
screens, Sinkhorn-as-a-layer) spend most of their time re-solving nearby problems. Amortization
moves that work into a trained operator: one forward pass, optionally followed by a few
**warm-started** Sinkhorn steps that keep differentiability and exact marginals.

## Details

- **What is amortized:** the map \((\mu,\nu)\mapsto (f,g)\) (or \(v=\exp(g/\varepsilon)\)) of
  *entropic* discrete OT. The plan is then \(\Pi=\mathrm{diag}(u)K\mathrm{diag}(v)\) with
  \(K=\exp(-C/\varepsilon)\) — the same closed form as [[2013-cuturi-sinkhorn-distances]].
- **UNOT** ([[2025-geuter-universal-neural-ot]]) is the canonical method here: a Fourier Neural
  Operator, discretization-invariant across grid sizes, trained with a Sinkhorn-bootstrap loss
  against a synthetic generator. Distinct from **per-instance neural OT**
  ([[neural-optimal-transport]]), which parameterizes *one* map \(T\) between two fixed continuous
  measures.
- **Warm-start vs replace:** a predicted dual can be used as-is or as \(v^0\) for Sinkhorn;
  the latter recovers Cuturi's guarantees after a few iterations and is how UNOT reports
  \(7.4\times\) speedups.

## Related

- introduces [[2025-geuter-universal-neural-ot]] — FNO dual predictor + adversarial generator; SOTA Sinkhorn init
- background-for [[2013-cuturi-sinkhorn-distances]] — the iterative scaling scheme being amortized / warm-started
- contrasts [[neural-optimal-transport]] — amortized discrete duals vs per-instance continuous maps/plans
- applies [[entropic-regularization-sinkhorn]] — Gibbs kernel and Sinkhorn iterates are the computational substrate
