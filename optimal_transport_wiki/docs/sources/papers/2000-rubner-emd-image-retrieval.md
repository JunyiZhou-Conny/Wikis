---
title: "The Earth Mover's Distance as a Metric for Image Retrieval"
type: source
status: done
date: 2026-08-28
source_kind: paper
tier: A
venue: "International Journal of Computer Vision"
year: 2000
authors: ["Rubner", "Tomasi", "Guibas"]
approx_citations: 4600
doi: "10.1023/A:1026543900054"
source_path: ""
tags:
  - source
  - domain/ml
  - domain/literature
  - topic/wasserstein
  - topic/optimal-transport
---

# The Earth Mover's Distance as a Metric for Image Retrieval

Rubner, Tomasi & Guibas, *IJCV* 2000. The paper that named the **Earth Mover's Distance** and
made the Hitchcock transportation LP a working image-retrieval metric. Discrete $W_1$ with a
vision vocabulary: signatures, ground distance, partial matching.

## Summary

Content-based retrieval needs a distance between color or texture distributions that tracks
perception, not just bin occupancy. Bin-by-bin measures ($L_1$, KL, $\chi^2$, histogram
intersection) ignore neighboring bins, so a small shift in feature space looks like a large
change. The quadratic-form distance does use a ground distance, but it lets the same mass
correspond to several bins at once and overestimates similarity. Rubner et al. instead represent
each image by a **signature**: a variable-length list of cluster centers with weights, obtained
by vector quantization on that image alone. They then solve the classical **transportation
problem** between two signatures. The resulting work, normalized by total flow, is the EMD.

The name is Stolfi's (1994). The transportation idea in vision is older (Peleg, Werman, Rom
1989, matching gray-level "pebbles" in the image plane). The contribution here is to move the
LP into a *feature* space with a perceptual ground distance, to cluster so the LP stays small,
and to allow **partial matches** when the two signatures have different total mass.

## Key claims / results

- EMD is the normalized optimal work $\sum_{i,j} d_{ij} f_{ij} / \sum_{i,j} f_{ij}$. The
  denominator is $\min(\sum w_P, \sum w_Q)$ because the LP ships as much mass as the lighter
  signature allows.
- If the ground distance is a metric and the two signatures have equal total weight, EMD is a
  metric (triangle inequality in Appendix A). Partial matches drop the metric property, which
  the authors treat as a feature (Tversky), not a bug.
- Centroids give a cheap lower bound when $d$ comes from a norm: $\mathrm{EMD}(P,Q) \ge
  \|\bar P - \bar Q\|$. On a 20,000-image Corel color database this bound cuts the number of
  full LP solves, especially when few images are returned.
- Signatures beat histograms on storage *and* retrieval. Color signatures average 8.8 clusters
  vs 128-bin adaptive histograms, and still win precision-recall on 1,504 sampled color sets
  (94 classes). The same pattern holds for 24-dimensional Gabor texture signatures vs 128-bin
  histograms on Brodatz patches.
- On the full Corel set, signature-EMD retrieves more red cars (75 relevant) and brown horses
  (157 relevant) than $L_1$, Jeffrey, $\chi^2$, or quadratic-form, whether those baselines use
  coarse (130 usable bins) or fine (719 usable) CIE-Lab histograms. Histogram-EMD itself
  degrades when bins are coarse, because CIE-Lab Euclidean distance is only meaningful locally.
- Partial queries work without segmentation: 20% of a Brodatz patch plus 80% "don't care"
  retrieves mixed compositions; a zebra-stripe crop asking for at least 20% of that texture
  returns zebras across different backgrounds.
- Solver: transportation simplex with Russell's initial basis. Worst-case simplex is
  exponential, but empirical cost on random signatures of size $n \le 100$ tracks the
  $O(n^3 \log n)$ bipartite min-cost-flow bound. They warn against running EMD on large
  histograms: too few bins wreck the ground distance, too many make the LP slow.

## Methodology

Signatures $P = \{(p_i, w_{p_i})\}_{i=1}^m$, $Q = \{(q_j, w_{q_j})\}_{j=1}^n$, ground matrix
$D = [d_{ij}]$. Find a flow $F = [f_{ij}]$ minimizing $\mathrm{WORK} = \sum_{i,j} d_{ij} f_{ij}$
subject to $f_{ij} \ge 0$, row sums $\le w_{p_i}$, column sums $\le w_{q_j}$, and total flow
equal to the smaller mass. Color: CIE-Lab, $L_2$ ground distance (or a saturating
$1-e^{-\alpha\|p-q\|}$ on the controlled 1,504-sample set). Clustering: a two-stage $k$-d tree
with 25-unit cells, then a half-cell shift to rejoin split clusters; weights below 0.1% are
dropped. Texture: 4-scale × 6-orientation Gabor bank, $1/f$ power-spectrum normalization,
$L_1$ ground distance. Joint color-position uses a 5-D $(L,a,b,x,y)$ space with a $\lambda$
weight on layout.

## Related

- introduces [[earth-movers-distance]] — names EMD and sets the signature / transportation-LP
  recipe used in vision
- applies [[monge-kantorovich-formulations]] — Hitchcock transportation problem on signatures,
  i.e. discrete Kantorovich with a possible mass surplus
- applies [[wasserstein-distance]] — equal-mass EMD is discrete $W_1$ (work divided by total
  mass)
- background-for [[balanced-vs-unbalanced-ot]] — partial matching ships $\min(\mathrm{mass}_P,
  \mathrm{mass}_Q)$ instead of forcing equal marginals
- background-for [[2013-cuturi-sinkhorn-distances]] — the unregularized LP that Cuturi speeds
  up with entropic Sinkhorn scaling
- background-for [[2019-peyre-computational-optimal-transport]] — the monograph's discrete OT /
  EMD chapter starts from this formulation
- [[Sources MOC]]
- [[Optimal Transport MOC]]
