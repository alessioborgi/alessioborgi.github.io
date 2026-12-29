---
layout: single
title: 'Shape Metrics: Giving Networks a Proper Distance'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: measurement
tags:
- shape-metrics
- Procrustes
- representational-similarity
- neuroscience
published: true
excerpt: To cluster thousands of networks, a similarity score is not enough. Shape metrics provide true distances that respect the triangle inequality.
author_profile: true
read_time: true
is_overview: false
icon: 🔷
read_mins: 3
permalink: /blog/representation-learning/shape-metrics/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Many similarity scores compare two networks well but behave badly across a large collection, because they violate the triangle inequality. Shape metrics fix this. They align two representations with the best allowed transformation and measure the angle or distance that remains. Networks can then be clustered, embedded and used as data points themselves.</div>

{% include paper-preview.html paper="arxiv-2110-14739" %}

## What makes a distance a distance?

**Intuition first.** If Rome is near Florence and Florence is near Bologna, then Rome cannot be arbitrarily far from Bologna. We rely on this rule every time we read a map. Many scores used to compare networks do not guarantee it.

For two networks this hardly matters. For a map of thousands of networks it does. [Williams et al.](https://arxiv.org/abs/2110.14739) borrow the solution from the statistics of shapes.

## Shapes ignore how you hold them

A triangle remains the same triangle after you rotate the page. In the same way, call two representations equivalent when an allowed transformation $$T$$ maps one onto the other. After centring and normalising, the distance is the smallest angle left after alignment:

<div class="formula-box">
\[
\theta(X_i,X_j)=\min_{T\in\mathcal G}\arccos\langle X_i,X_jT\rangle .
\]
</div>

$$\mathcal G$$ is a group of transformations that preserve lengths, such as rotations or permutations of neurons. Under this condition the result is a true metric: it is symmetric, it is zero only for equivalent representations, and it obeys the triangle inequality.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="shape-metrics-f1-title shape-metrics-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="shape-metrics-f1-title">Comparing two shapes</title>
<desc id="shape-metrics-f1-desc">Two sets of activations leads to Centre and normalise leads to Best allowed rotation leads to Remaining angle.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Comparing two shapes</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Two sets of</text>
<text x="85" y="93" text-anchor="middle" font-size="15">activations</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Centre and</text>
<text x="242" y="93" text-anchor="middle" font-size="15">normalise</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Best allowed</text>
<text x="398" y="93" text-anchor="middle" font-size="15">rotation</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="84" text-anchor="middle" font-size="15">Remaining angle</text></g>
</svg>
<figcaption>Choosing the set of allowed transformations is a scientific decision. It states which differences do not matter.</figcaption>
</figure></div>

## Worked example: a small change with large consequences

Consider three unit vectors at angles $$0^\circ$$, $$45^\circ$$ and $$90^\circ$$. A tempting dissimilarity is $$1-\cos\theta$$.

- From the first to the second: $$1-\cos45^\circ\approx0.29$$. The same holds from the second to the third.
- From the first to the third: $$1-\cos90^\circ=1$$.

The direct route costs $$1$$ while the detour costs only $$0.59$$. The triangle inequality fails. With the angle itself, $$45^\circ+45^\circ=90^\circ$$, and the inequality holds.

This has practical effects. A clustering method that sees two short steps may merge all three points into one group, although the first and the third have nothing in common.

Applying $$\arccos$$ to a suitable similarity costs almost nothing. It is often the difference between a score and a metric.

## Why it helps in practice

Clustering and nearest-neighbour methods have guarantees that assume a metric. The authors also find that their distances can be approximated well by ordinary Euclidean vectors. Each network becomes a point that any standard method can use.

They demonstrate this at two very different scales:

- **Mouse brains.** Responses recorded across visual areas are embedded as points, and their positions help to predict the anatomical hierarchy.
- **Artificial networks.** In a large architecture benchmark, networks that are close in an early layer tend to be close in later layers. Even early layers help to predict final accuracy.

## A detail for convolutional networks

Flattening an image layer treats a scrambled image as equivalent to the original, since pixels are just coordinates. The paper adds a metric that allows spatial shifts but not arbitrary scrambling. This keeps the structure that makes a convolutional layer meaningful.

## Limits worth remembering

The authors stress that geometry may be only loosely connected to the algorithm a network implements. The metrics mainly rely on linear alignment and do not capture topology directly. The Euclidean embedding is an approximation and should be checked for distortion.

<div class="insight-box"><strong>Key Insight:</strong> If you want to compare many networks, use a real distance. A small mathematical correction makes the whole toolbox of data analysis available.</div>

## References

1. Williams, A. H., Kunz, E., Kornblith, S., & Linderman, S. W. [Generalized Shape Metrics on Neural Representations](https://arxiv.org/abs/2110.14739). *NeurIPS 2021*.
