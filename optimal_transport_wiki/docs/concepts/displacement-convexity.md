---
title: Displacement convexity
type: concept
status: done
date: 2026-08-26
tags:
  - concept
  - domain/math
  - topic/wasserstein
  - topic/optimal-transport
distilled_from:
  - "[[1997-mccann-displacement-convexity]]"
  - "[[2019-peyre-computational-optimal-transport]]"
---

# Displacement convexity

A functional \(E\) on probability measures is **displacement convex** when
\(t\mapsto E(\rho_t)\) is convex along **displacement interpolation**: the path that
pushes \(\rho\) forward along straight lines under Brenier's monotone map to \(\rho'\),

\[\rho_t=\bigl[(1-t)\,\mathrm{id}+t\nabla\psi\bigr]_{\#}\rho.\]

This is not the same as convexity under ordinary mixtures \((1-t)\rho+t\rho'\).

## Why it matters / where it shows up

Mixture convexity fails for the energies that actually appear in OT. Interaction
energies like \(\iint |x-y|^2\,d\rho\,d\rho'\) are concave under mixing, and internal
energies \(\int A(\rho)\,dx\) need not help. Displacement convexity is the substitute
that makes uniqueness and compactness arguments work on \(W_2\) space. It is the
reason later computational OT can treat displacement interpolation as the geodesic
and run convex analysis on barycenters and gradient flows.

## Details

- McCann introduced the interpolant and proved displacement convexity of the
  interaction energy (convex \(V\)) and of internal energies satisfying
  \(\lambda^d A(\lambda^{-d})\) convex non-increasing
  ([[1997-mccann-displacement-convexity]]).
- The path is the \(W_2\) geodesic: mass travels in straight lines at constant speed,
  with no crossings, because \(\nabla\psi\) is cyclically monotone.
- The Peyré–Cuturi monograph treats the same interpolation as the computational-OT
  geodesic and the starting point for barycenters
  ([[2019-peyre-computational-optimal-transport]]).

## Related

- introduces [[1997-mccann-displacement-convexity]] — the interpolant, the (A1) criterion, and the gas-energy application
- background-for [[2019-peyre-computational-optimal-transport]] — textbook treatment of displacement interpolation as the \(W_2\) geodesic
- extends [[wasserstein-distance]] — convexity is along \(W_2\) geodesics, not along mixtures
- applies [[monge-kantorovich-formulations]] — the path is the push-forward of Brenier's optimal map
