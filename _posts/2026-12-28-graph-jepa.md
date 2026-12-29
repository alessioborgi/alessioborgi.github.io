---
layout: single
title: 'Graph-JEPA: Predicting One Subgraph from Another'
date: 2026-12-28
categories:
- jepa
book: jepa
subsection: domains
tags:
- Graph-JEPA
- graph-neural-networks
- self-supervised-learning
- hyperbolic-geometry
published: true
excerpt: Graph-JEPA splits a graph into subgraphs and predicts the latent code of hidden ones, using a two-dimensional hyperbolic target to encourage hierarchy.
author_profile: true
read_time: true
is_overview: false
icon: 🕸️
read_mins: 3
permalink: /blog/jepa/graph-jepa/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Graph-JEPA brings latent prediction to whole-graph representation learning. It partitions a graph, encodes one context subgraph, and predicts targets from other subgraphs using positional information. Each target is reduced to a point on a hyperbola. The method needs neither negative pairs nor graph augmentations.</div>

{% include paper-preview.html paper="arxiv-2309-16014" %}

## What is a "patch" of a graph?

**Intuition first.** Hide a corner of a photograph and you still know where the missing corner belongs. Hide part of a molecule and there is no left, right or fixed grid. You need another way to say *which part* is missing.

[Skenderi et al.](https://arxiv.org/abs/2309.16014) divide the graph into subgraphs with METIS, a graph-partitioning algorithm. They describe positions with random-walk features: how likely a random walker is to be back at its starting node after 1, 2, 3 or more steps. This gives the two ingredients [I-JEPA](/blog/jepa/i-jepa/) takes for granted in images: patches and coordinates.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="graph-jepa-f1-title graph-jepa-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="graph-jepa-f1-title">From a graph to a training signal</title>
<desc id="graph-jepa-f1-desc">Partition into subgraphs leads to Encode one as context leads to Predict targets by position leads to Compare on hyperbola.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">From a graph to a training signal</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Partition into</text>
<text x="85" y="93" text-anchor="middle" font-size="15">subgraphs</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Encode one as</text>
<text x="242" y="93" text-anchor="middle" font-size="15">context</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Predict targets</text>
<text x="398" y="93" text-anchor="middle" font-size="15">by position</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Compare on</text>
<text x="555" y="93" text-anchor="middle" font-size="15">hyperbola</text></g>
</svg>
<figcaption>At test time, the subgraph embeddings are pooled into one vector for the whole graph.</figcaption>
</figure></div>

## A target on the hyperbola

Graphs often contain hierarchy: atoms form rings, and rings form scaffolds. The authors argue that ordinary Euclidean targets do not express this well. They average the target embedding $$Z_l$$ into a single number and treat it as a hyperbolic angle:

<div class="formula-box">
\[
\alpha_l=\frac1d\sum_{n=1}^{d}Z_l^{(n)},\qquad
\psi_l=\begin{pmatrix}\cosh\alpha_l\\ \sinh\alpha_l\end{pmatrix}.
\]
</div>

The predictor outputs a point in the plane, and a smooth L1 loss compares it with $$\psi_l$$. This avoids optimising distances in a high-dimensional Poincaré ball, which produced numerical failures in the authors' comparison.

## Worked example: one target subgraph

Suppose a target embedding is $$(0.2,0.6,0.7)$$. Its mean is $$\alpha=0.5$$, so

<div class="formula-box">
\[
\psi=(\cosh 0.5,\sinh 0.5)\approx(1.128,\,0.521).
\]
</div>

The point lies on the unit hyperbola, since $$1.128^2-0.521^2\approx1$$. Why a hyperbola? Distances in hyperbolic space grow exponentially, as does the number of nodes in a tree with each level. This makes it a natural home for hierarchies.

Notice also how much was compressed. The embedding $$(0.5,0.5,0.5)$$ gives exactly the same target. The prediction task is therefore simple, while the encoder keeps its high-dimensional code for downstream use.

## What stops collapse?

If all subgraphs received the same embedding, prediction would be perfect. Graph-JEPA uses a target encoder updated by a moving average, a stop-gradient, and a deliberately simple predictor. These are the familiar safeguards from I-JEPA. There is no explicit distribution penalty like the one in [VICReg](/blog/jepa/vicreg/).

## Results

The embeddings are evaluated on TU graph-classification datasets. Graph-JEPA reaches 91.25% on MUTAG and 91.99% on REDDIT-B. It is not best everywhere: S2GAE leads on PROTEINS, IMDB-B and IMDB-M.

A second test checks expressivity. The EXP dataset contains 600 pairs of non-isomorphic graphs that the 1-WL test cannot separate. This test repeatedly summarises the neighbours of each node, and standard message-passing networks cannot distinguish more than it does.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="graph-jepa-f2-title graph-jepa-f2-desc" viewBox="0 0 640 224" style="width:100%;max-width:640px;height:auto">
<title id="graph-jepa-f2-title">Accuracy on EXP graph pairs</title>
<desc id="graph-jepa-f2-desc">GCN: 51.9%; GINE: 50.69%; Graph Transformer: 52.35%; Graph-MLP-Mixer: 100%; Graph-JEPA: 98.77%</desc>
<rect width="640" height="224" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Accuracy on EXP graph pairs</text>
<text x="235" y="63" text-anchor="end" font-size="14">GCN</text><rect x="245" y="46" width="156" height="24" rx="4" fill="#0f766e"/><text x="408" y="63" font-size="14">51.9%</text>
<text x="235" y="97" text-anchor="end" font-size="14">GINE</text><rect x="245" y="80" width="152" height="24" rx="4" fill="#2563eb"/><text x="404" y="97" font-size="14">50.69%</text>
<text x="235" y="131" text-anchor="end" font-size="14">Graph Transformer</text><rect x="245" y="114" width="157" height="24" rx="4" fill="#7c3aed"/><text x="409" y="131" font-size="14">52.35%</text>
<text x="235" y="165" text-anchor="end" font-size="14">Graph-MLP-Mixer</text><rect x="245" y="148" width="300" height="24" rx="4" fill="#b45309"/><text x="552" y="165" font-size="14">100%</text>
<text x="235" y="199" text-anchor="end" font-size="14">Graph-JEPA</text><rect x="245" y="182" width="296" height="24" rx="4" fill="#be123c"/><text x="548" y="199" font-size="14">98.77%</text></g>
</svg>
<figcaption>Values from Table 2 of the paper. All models except Graph-JEPA are trained end to end with labels.</figcaption>
</figure></div>

Standard message-passing networks perform close to chance. A linear classifier on Graph-JEPA embeddings almost solves the task. The patch-based architecture, with its positional features, deserves part of the credit: the supervised Graph-MLP-Mixer uses similar ingredients and is perfect.

## Limits worth remembering

The TU datasets are small, and many results have standard deviations of two to six points, so close rankings are uncertain. Random partitions also performed strongly, which suggests that METIS is a sensible default rather than an essential choice. Node-level and edge-level tasks are left for future work.

<div class="insight-box"><strong>Key Insight:</strong> Moving JEPA to a new domain means redefining three things: the unit to hide, the way to name its position, and the geometry in which a prediction is judged.</div>

For background, see [message passing](/blog/gnn/message-passing/) in the graph book.

## References

1. Skenderi, G., Li, H., Tang, J., & Cristani, M. [Graph-level Representation Learning with Joint-Embedding Predictive Architectures](https://arxiv.org/abs/2309.16014). *arXiv preprint, 2023 (revised 2025)*.
