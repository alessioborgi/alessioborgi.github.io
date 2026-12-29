---
layout: single
title: Do Models of Matter Share a Map of Chemistry?
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: domains
tags:
- materials-science
- interatomic-potentials
- relative-representations
- equivariance
published: true
excerpt: Models that predict atomic forces use incompatible coordinates. Described by similarities to anchor atoms, they reveal a common layout of the chemical elements.
author_profile: true
read_time: true
is_overview: false
icon: ⚛️
read_mins: 3
permalink: /blog/representation-learning/interatomic-potentials/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Machine-learned potentials predict energies and forces for materials. Their internal vectors cannot be compared directly. This paper rewrites them as similarities to a shared set of atomic environments. A common global arrangement appears, in which chemical families group together. Fine neighbourhoods still differ, and distortions can point to physical problems.</div>

{% include paper-preview.html paper="arxiv-2512-05349" %}

## Seven chemists, seven filing systems

**Intuition first.** Seven chemists each file the same samples in a private order. The shelves look unrelated. Now ask each of them how similar every sample is to a hundred well-known reference samples. Their answers can be compared, whatever the shelves look like.

[Li and Walsh](https://arxiv.org/abs/2512.05349) do this with seven foundation models that predict how atoms interact. Such models replace slow quantum-mechanical calculations. *Foundation* means that one model covers a large part of chemistry, not a single material.

## A natural test for convergence

These models learn from physics, not from human descriptions. If they converge, a shared physical reality is a plausible reason. But they differ in training data and in design. Some guarantee that a rotated crystal gives correspondingly rotated forces (*equivariance*), while others must learn this.

## Using anchors

The method is that of [relative representations](/blog/representation-learning/relative-representations/). An atom in its environment has the vector $$e_i$$. Describe it by its similarity to $$K$$ anchor atoms:

<div class="formula-box">
\[
z_i=\bigl[\cos(e_i,a_1),\;\dots,\;\cos(e_i,a_K)\bigr].
\]
</div>

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="interatomic-potentials-f1-title interatomic-potentials-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="interatomic-potentials-f1-title">Building a common space</title>
<desc id="interatomic-potentials-f1-desc">Seven separate models leads to Same anchor atoms leads to Similarities to anchors leads to Comparable maps.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Building a common space</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Seven separate</text>
<text x="85" y="93" text-anchor="middle" font-size="15">models</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Same anchor</text>
<text x="242" y="93" text-anchor="middle" font-size="15">atoms</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Similarities to</text>
<text x="398" y="93" text-anchor="middle" font-size="15">anchors</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="84" text-anchor="middle" font-size="15">Comparable maps</text></g>
</svg>
<figcaption>The anchors are chosen to cover the variety of atomic environments, not at random.</figcaption>
</figure></div>

**Worked example.** One model gives an atom the vector $$(3,4)$$ and another gives $$(15,20)$$. The lengths are 5 and 25. The angle to any anchor is the same, so the cosine is unaffected. This matters because typical lengths differ by a factor of 3 to 5 between these models.

The picture becomes stable with about 100 anchors. An untrained network with random weights shows no chemical organisation, so the structure is not created by the projection alone.

## Shared globally, different locally

- **Global.** Transition metals, halogens and oxygen-like elements form recognisable groups in every model. Closely related models match very well after rotation, with Procrustes scores above 0.86.
- **Local.** The overlap of nearest neighbours stays below 0.38 for all pairs. Between equivariant and non-equivariant models it is close to zero.

This is the opposite emphasis of the [Aristotelian view](/blog/representation-learning/aristotelian-view/), in which neighbourhoods survive. The settings differ in data, metric and calibration, so the results do not refute each other. They show that "global or local" has no single answer across fields. (Procrustes compares two point clouds after the best rotation, so it responds mainly to the overall arrangement.)

## Distortion as a warning sign

If physics suggests that two atoms are equivalent by symmetry, their representations should coincide. The non-equivariant models sometimes separate them. For one crystal, this went together with wrong vibration spectra. The authors propose to use deviations from the common geometry as a diagnostic.

## Limits worth remembering

- Two-dimensional pictures can suggest more agreement than exists in the full space.
- The models share much of their training data and target similar quantum calculations. Some agreement may reflect this common source.
- Diagnosis by geometry was shown in selected cases and needs wider testing.

<div class="insight-box"><strong>Key Insight:</strong> Models of matter can share the large-scale map of chemistry while organising details differently. Where a map bends unexpectedly, the physics deserves a check.</div>

## References

1. Li, Z., & Walsh, A. [Platonic representation of foundation machine learning interatomic potentials](https://arxiv.org/abs/2512.05349). *arXiv preprint, 2025*.
