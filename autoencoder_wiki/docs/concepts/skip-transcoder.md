---
title: Skip transcoder
type: concept
status: done
date: 2026-08-30
tags:
  - concept
  - domain/ml
  - topic/autoencoder
  - method/sparse-autoencoder
distilled_from:
  - "[[2025-mcdougall-gemma-scope-2]]"
  - "[[2023-bricken-towards-monosemanticity]]"
---

# Skip transcoder

A **skip transcoder** is an MLP transcoder with an extra affine map from its input
(pre-MLP residual) straight to its output. The sparse dictionary is asked to explain
the *nonlinear leftover*, not the part of the MLP that is already a linear transform
of the residual.

## Why it matters / where it shows up

A vanilla SAE reconstructs the activation it sees
([[2023-bricken-towards-monosemanticity]]). A transcoder instead predicts MLP-out from
pre-MLP residual, which is what you want if you are going to read circuits *through*
an MLP. MLPs still do a lot of near-linear carry-through, and features also smear
across layers (cross-layer superposition). If the transcoder has to spend latents on
that linear map, the dictionary gets noisier and attribution graphs get denser.
The skip term `W_skip x` is the cheap way to peel that off. Gemma Scope 2 trains
the with/without-skip pair at every Gemma 3 layer and on the small-model CLTs
([[2025-mcdougall-gemma-scope-2]]).

## Details

- **Objective.** Encoder `f(x)` is a sparse JumpReLU code. Decoder is
  `W_dec f + b_dec + W_skip x`, trained to match `y_MLP(x)`.
- **What the skip is for.** Affine residual-to-MLP-out maps (rotations, rescales,
  "this feature just continues"). Cross-layer superposition is the same phenomenon
  stretched over depth. The skip is also why a CLT can keep per-layer affine skips
  without mixing layers in `W_skip`.
- **What you measure.** FVU–L0 should move when you add the skip. On attribution
  graphs, fewer nodes/edges should capture the same influence. Gemma Scope 2 sees
  both.
- **Not a new SAE.** The encoder is still a sparse dictionary. The change is the
  reconstruction *target* (MLP-out) plus an explicit linear bypass.

## Related

- introduces [[2025-mcdougall-gemma-scope-2]] — all-layer skip-transcoder sweep on Gemma 3, with FVU and attribution-graph ablations
- extends [[2024-dunefsky-transcoders]] — skip connection is the variant Dunefsky et al. already used to model linear MLP behavior
- background-for [[2023-bricken-towards-monosemanticity]] — SAE dictionary learning is the encoder; the skip changes what that dictionary is asked to reconstruct
- applies [[sparse-autoencoder-dictionary-learning]] — same overcomplete sparse code, different faithfulness target
- applies [[2025-ameisen-circuit-tracing]] — CLT attribution graphs are the evaluation that makes the skip's circuit-sparsity claim checkable
