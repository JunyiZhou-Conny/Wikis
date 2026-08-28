---
title: Earth Mover's Distance
type: concept
status: done
date: 2026-08-28
tags:
  - concept
  - domain/ml
  - domain/math
  - topic/wasserstein
  - topic/optimal-transport
distilled_from:
  - "[[2000-rubner-emd-image-retrieval]]"
  - "[[2013-cuturi-sinkhorn-distances]]"
  - "[[2019-peyre-computational-optimal-transport]]"
---

# Earth Mover's Distance

The discrete Kantorovich transportation cost between two **signatures** (cluster centers plus
weights), normalized by the total mass actually moved. When both sides are probability
histograms and the ground cost is a metric $d$, this is $W_1$. In computer vision it is almost
always called EMD.

## Why it matters / where it shows up

Before Sinkhorn, this was how applied people computed Wasserstein: a transportation simplex on a
few dozen clusters, not a linear program on every pixel. Rubner et al. showed that the LP, plus
per-image vector quantization, retrieves color and texture better than bin-by-bin histogram
distances. Cuturi's entropic scheme is a reply to the same LP becoming unbearable once the
support is an ML-sized histogram rather than an 8-cluster signature.

## Details

- **Signatures, not (usually) histograms.** A signature $\{(m_j, w_j)\}$ is a variable-length
  codebook for one image. A histogram is the special case of a fixed global binning. Rubner
  argues you should *not* run EMD on fine histograms: the LP is slow, and coarse bins make the
  ground distance meaningless.
- **Normalization.** Work is divided by total flow, so EMD is an *average* ground distance.
  Wasserstein on probabilities skips that extra $1/M$ because the masses already sum to one.
- **Partial matching.** If the masses differ, the LP ships $\min(\sum w_P, \sum w_Q)$ and leaves
  a surplus unmatched. That is a primitive unbalanced / partial OT, and it is why EMD is a
  metric only in the equal-mass case.
- **Solvers.** Rubner uses transportation simplex (Russell start). Cuturi replaces the objective
  with $\langle \Gamma, C \rangle - \lambda H(\Gamma)$ and gets matrix scaling. Same polytope,
  different regularizer.

## Related

- introduces [[2000-rubner-emd-image-retrieval]] — signatures, the transportation LP, metric
  proof, color/texture retrieval
- background-for [[2013-cuturi-sinkhorn-distances]] — Sinkhorn is entropic regularization of
  this LP, aimed at large histograms rather than short signatures
- background-for [[2019-peyre-computational-optimal-transport]] — discrete OT / EMD as the
  computational starting point of the monograph
- extends [[monge-kantorovich-formulations]] — discrete Kantorovich, with a min-mass flow
  constraint when totals differ
- applies [[wasserstein-distance]] — equal-mass EMD coincides with discrete $W_1$
- contrasts [[entropic-regularization-sinkhorn]] — simplex on clusters vs iterative scaling on
  dense cost matrices
