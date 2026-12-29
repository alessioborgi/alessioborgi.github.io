---
layout: single
title: 'Gaussian Embeddings: How a JEPA Can Reveal Data Density'
date: 2026-12-28
categories:
- jepa
book: jepa
subsection: theory
tags:
- JEPA
- density-estimation
- JEPA-SCORE
- outlier-detection
published: true
excerpt: If a network maps complicated data to a simple Gaussian, its Jacobian must record how data density was reshaped. JEPA-SCORE turns that idea into an outlier score.
author_profile: true
read_time: true
is_overview: false
icon: 📈
read_mins: 3
permalink: /blog/jepa/gaussian-embeddings/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Anti-collapse terms push embeddings towards a Gaussian. To turn irregular data into a regular Gaussian, the encoder must stretch dense regions and compress sparse ones. The paper shows that this stretching, read from the Jacobian, estimates the data density at the optimum. The resulting JEPA-SCORE ranks inputs from typical to unusual.</div>

{% include paper-preview.html paper="arxiv-2510-05949" %}

## A map remembers how it stretched the territory

**Intuition first.** Imagine redrawing a population map so that people are spread evenly. Cities must expand and deserts must shrink. Someone who only sees how much each region was stretched can recover where people live.

An encoder trained to produce Gaussian embeddings faces the same task. [Balestriero et al.](https://arxiv.org/abs/2510.05949) ask whether the output distribution can be fixed without learning anything about the input distribution. Their answer is no.

## The change of variables does the work

In high dimensions, a suitably scaled Gaussian concentrates near a sphere and becomes almost uniform on it. The output density is therefore nearly constant. By the change-of-variables formula, variation in the input density must be balanced by the local stretching of the encoder $$f$$, which the singular values $$\sigma_k$$ of its Jacobian measure. The Jacobian lists how each output changes when each input value is nudged, and its singular values are the stretching factors along the main directions.

In one dimension this is easy to see. If the output density is constant, a region that holds twice as much data must occupy twice as much output space, so the map there is twice as steep.

The practical estimator is

<div class="formula-box">
\[
\text{JEPA-SCORE}(x)=\sum_{k=1}^{\operatorname{rank}(J_f(x))}\log\sigma_k\bigl(J_f(x)\bigr).
\]
</div>

A higher score means more local expansion, which the theory associates with higher data density. No decoder and no additional training are needed.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="gaussian-embeddings-f1-title gaussian-embeddings-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="gaussian-embeddings-f1-title">Reading density from an encoder</title>
<desc id="gaussian-embeddings-f1-desc">Input image leads to Encoder Jacobian leads to Sum of log singular values leads to Relative density score.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Reading density from an encoder</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="84" text-anchor="middle" font-size="15">Input image</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Encoder</text>
<text x="242" y="93" text-anchor="middle" font-size="15">Jacobian</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Sum of log</text>
<text x="398" y="93" text-anchor="middle" font-size="15">singular values</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Relative</text>
<text x="555" y="93" text-anchor="middle" font-size="15">density score</text></g>
</svg>
<figcaption>The encoder weights stay fixed. Only derivatives with respect to the input are needed.</figcaption>
</figure></div>

## Worked example: comparing two inputs

Suppose the encoder has two outputs, and its Jacobians at inputs A and B have these singular values:

| Input | Singular values | Sum of logs |
|---|---|---:|
| A | 2 and 2 | 1.39 |
| B | 4 and 0.5 | 0.69 |

B is stretched more strongly in one direction, but A has the larger product of singular values: $$4$$ against $$2$$. The score therefore ranks A as more typical. What counts is the change in volume rather than the largest stretch.

The absolute numbers are not calibrated probabilities. The result holds up to a proportionality constant, so use scores from one model to compare inputs with each other. Comparing raw scores between two models has no clear meaning.

## What the evidence covers

On synthetic Gaussian mixtures, where the true density is known, the score correlates strongly with it. For pretrained DINOv2, MetaCLIP and I-JEPA models there is no ground-truth density, so the evidence is qualitative. Within one ImageNet class, the different models place similar images at the two extremes. Galaxy images, which were not part of pretraining, receive much lower scores than ImageNet images.

This suggests uses in data curation and outlier detection. The paper is a short preprint and presents these as openings rather than finished applications.

## Read the theorem with its assumptions

- The exact statement holds **at the optimum** of the JEPA objective. Real models are only approximately optimal.
- The density concerns the pretraining generator under the chosen augmentations. Directions that augmentations erase are averaged away.
- "Low density" means unusual with respect to the pretraining data. It does not mean mislabelled, harmful or useless.
- [LeJEPA](/blog/jepa/lejepa/) enforces Gaussianity explicitly. DINOv2 and I-JEPA encourage diversity indirectly, so the link is looser for them.

<div class="insight-box"><strong>Key Insight:</strong> Forcing embeddings into a simple shape does not discard the shape of the data. It moves that information into the encoder's derivatives, where it can be read back.</div>

## References

1. Balestriero, R., Ballas, N., Rabbat, M., & LeCun, Y. [Gaussian Embeddings: How JEPAs Secretly Learn Your Data Density](https://arxiv.org/abs/2510.05949). *arXiv preprint, 2025*.
