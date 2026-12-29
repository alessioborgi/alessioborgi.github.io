---
layout: single
title: 'From Plato to Aristotle: One Lattice for Competing Claims'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: platonic
tags:
- theory
- Platonic Representation Hypothesis
- metrics
- lattice
published: true
excerpt: Studies of convergence disagree partly because they test claims of different strength. This paper orders the tests and re-examines four influential results.
author_profile: true
read_time: true
is_overview: false
icon: 🪜
read_mins: 3
permalink: /blog/representation-learning/lattice-representation-hypothesis/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Same neighbours, same ranking and same distances are three different claims, and some imply others. This paper arranges such criteria in a lattice. Much of the disagreement about convergence comes from studies that sit at different points, or use different scales and calibration. It leaves the question of global convergence open.</div>

{% include paper-preview.html paper="arxiv-2610-20286" %}

## "They agree" is not yet a claim

**Intuition first.** Two judges score a figure-skating event. They may agree on the winner, on the complete ranking, or on every mark. Agreement on the marks implies agreement on the ranking. Agreement on the winner implies very little.

[Shi et al.](https://arxiv.org/abs/2610.20286) observe that studies of representations often compare different kinds of agreement as if they were one.

## A ladder with branches

Criterion A is **stronger** than criterion B if any two models that pass A also pass B.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="lattice-representation-hypothesis-f1-title lattice-representation-hypothesis-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="lattice-representation-hypothesis-f1-title">From strong to weak agreement</title>
<desc id="lattice-representation-hypothesis-f1-desc">All distances leads to Order of all distances leads to Rankings per input leads to Neighbour sets.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">From strong to weak agreement</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="84" text-anchor="middle" font-size="15">All distances</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Order of all</text>
<text x="242" y="93" text-anchor="middle" font-size="15">distances</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Rankings per</text>
<text x="398" y="93" text-anchor="middle" font-size="15">input</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="84" text-anchor="middle" font-size="15">Neighbour sets</text></g>
</svg>
<figcaption>Spanning trees form a separate branch below the order of all distances. They neither imply nor follow from equal neighbour sets.</figcaption>
</figure></div>

Because of branches, the structure is a *lattice* rather than a simple ladder. Each criterion also has a scale, such as the number of neighbours, and a protocol, such as which layers are compared and how scores are calibrated.

## Worked example: same order, different geometry

From one image, model A places three others at distances $$1,2,3$$. Model B places them at $$1,4,9$$.

- **Neighbour sets:** identical for every $$k$$.
- **Ranking:** identical.
- **Ratios of distances:** different. The farthest image is 3 times as far as the nearest in A and 9 times in B.

"Do the models agree?" has two correct answers. The [Platonic hypothesis](/blog/representation-learning/platonic-representation-hypothesis/) concerns the top of the lattice, while its main evidence, neighbour overlap, lies near the bottom.

Now move the third point of model B from 9 to 3. The neighbour sets for $$k=1$$ are unchanged, but the ranking of the last two images flips. A test with $$k=1$$ would miss this, while $$k=2$$ would detect it. Scale belongs to the claim.

## Four studies, re-examined

1. **Plato.** The claim is stronger than the evidence offered for it.
2. **[Aristotle](/blog/representation-learning/aristotelian-view/).** Calibrating the *maximum* over layers can remove a real trend, because the chance level grows with the effective dimension. On one model family, a trend of 0.68 became −0.85. With fixed layers, the calibrated global trend kept its sign. Global convergence is therefore undecided.
3. **[The cave](/blog/representation-learning/back-into-platos-cave/).** With a fixed $$k$$, a larger gallery tests shorter distances. At least part of the fall in agreement is this change of scale.
4. **[Structure over geometry](/blog/representation-learning/structure-over-geometry/).** Every spanning tree contains each input's nearest-neighbour link. These links make up about 88% of the shared edges, so the "global" score mostly repeats a local one.

## Can independently trained models agree at all?

The paper also studies simple models in which this can be proved. In a linear autoencoder, the training procedure decides whether two runs agree on distances. In a small contrastive model, two different objectives produce the same *order* of distances while their geometry differs. One would expect the reachable level of agreement to depend on how models are trained.

## Limits worth remembering

The theorems apply to simplified models. The authors report that several predictions fail on trained networks outside those assumptions. This is a framework for sorting evidence, still under review, and not a final theory of representations.

<div class="insight-box"><strong>Key Insight:</strong> Name the relation, the scale and the calibration before claiming convergence. Many contradictory results stop contradicting each other once these are written down.</div>

## References

1. Shi, D., Han, A., Li, X., Thompson, L., & Hernández-Lobato, J. M. [From Plato to Aristotle: Toward a General Theory of Representation Hypotheses](https://arxiv.org/abs/2610.20286). *arXiv preprint, 2026*.
