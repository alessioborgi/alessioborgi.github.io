---
layout: single
title: 'Local Orthogonal Atlases: Many Small Maps Instead of One'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: alignment
tags:
- geometry
- curvature
- alignment
- robotics
published: true
excerpt: No flat map shows the whole Earth without distortion, but an atlas of small maps works well. The same holds for aligning curved representation spaces.
author_profile: true
read_time: true
is_overview: false
icon: 🗺️
read_mins: 3
permalink: /blog/representation-learning/local-orthogonal-atlases/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> One rotation often fails to align two encoders. This paper gives two reasons. The spaces may be curved differently, and one sensor may simply not record what the other does. Dividing the space into regions with one rotation each handles the first problem. Only additional sensors can handle the second.</div>

{% include paper-preview.html paper="arxiv-2612-09518" %}

## Why every world map is wrong

**Intuition first.** Peel an orange and try to press the peel flat. It tears. This is why a flat world map distorts something, while a city map does not. An atlas uses many small maps, and each is accurate where it is used.

Several chapters in this section align two representations with one global rotation. [Lee](https://arxiv.org/abs/2612.09518) asks what happens when the spaces are curved in different ways.

## Two obstructions

**Curvature.** Representations of continuously changing scenes form curved surfaces. If two surfaces have different intrinsic curvature, no smooth map can preserve all distances. A rotation that fits at one point drifts away from it. The distance over which it stays coherent shrinks with the curvature mismatch:

<div class="formula-box">
\[
L_c\;\propto\;|\Delta\kappa|^{-1/2}.
\]
</div>

**Missing information.** A camera in a dark street gives nearly the same image everywhere, while a laser scanner still sees the buildings. If different places produce the same measurement, no transformation applied afterwards can separate them.

## Worked example: how many maps?

If the curvature mismatch becomes four times larger, the useful radius halves, since $$4^{-1/2}=1/2$$. On a two-dimensional surface, covering the same area with regions of half the radius takes about four times as many regions.

The number of maps grows with mismatch, and each map needs its own calibration examples: paired measurements from both sensors in that region. This is the price of locality.

## Building the atlas

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="local-orthogonal-atlases-f1-title local-orthogonal-atlases-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="local-orthogonal-atlases-f1-title">A local alignment</title>
<desc id="local-orthogonal-atlases-f1-desc">Two frozen encoders leads to Split into regions leads to Fit one rotation each leads to Search as usual.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">A local alignment</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Two frozen</text>
<text x="85" y="93" text-anchor="middle" font-size="15">encoders</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Split into</text>
<text x="242" y="93" text-anchor="middle" font-size="15">regions</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Fit one</text>
<text x="398" y="93" text-anchor="middle" font-size="15">rotation each</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="84" text-anchor="middle" font-size="15">Search as usual</text></g>
</svg>
<figcaption>The rotations are applied to the database in advance, so a search still needs only one dot product per item.</figcaption>
</figure></div>

A pure rotation cannot represent stretching. An unrestricted linear map can, but behaves badly in directions that the few calibration examples did not cover. The paper proposes a midpoint between the two that absorbs some stretch and stays invertible. It needs no additional tuned parameter.

## What the tests show

The experiments use vision models, laser scans and event cameras in rooms, campuses and city streets, mostly for recognising a place. Curvature behaves as predicted on constructed surfaces, and local maps clearly improve retrieval over a single rotation. For the darkest images, better encoders do not help, while adding a different sensor does.

## Where the idea applies

- The theory assumes **smooth** spaces of at least two dimensions, such as camera poses. The author excludes token sequences, graphs and discrete categories.
- Calibration belongs to one environment. A new place needs new examples or an automatic starting procedure.
- The paper is a recent single-author preprint submitted for review.

For readers of this section, the conceptual point matters most. Locally similar and globally different is what one would expect from curved spaces. This offers one possible explanation for the [Aristotelian](/blog/representation-learning/aristotelian-view/) finding, although the paper does not test language models.

<div class="insight-box"><strong>Key Insight:</strong> If one global rotation fails, the spaces may still agree locally. Before fitting a more complex map, check whether the information was recorded at all.</div>

## References

1. Lee, A. J. [On Approximating Universal Representations with Local Orthogonal Atlases](https://arxiv.org/abs/2612.09518). *arXiv preprint, 2026*.
