---
layout: single
title: Contrastive Learning Can Recover the Hidden Causes
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: contrastive
tags:
- contrastive-learning
- identifiability
- nonlinear-ICA
- theory
published: true
excerpt: Images are produced by hidden factors such as position, angle and lighting. Under clear assumptions, contrastive learning recovers them up to a rotation.
author_profile: true
read_time: true
is_overview: false
icon: 🪞
read_mins: 3
permalink: /blog/representation-learning/contrastive-learning-inverts/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Suppose hidden factors generate each image, and a positive pair comes from two similar settings of these factors. If the contrastive loss assumes the right kind of similarity, its best encoder undoes the generation process, up to a rotation. Experiments on simple data tolerate several violated assumptions. On rendered scenes, badly chosen pairs hurt a lot.</div>

{% include paper-preview.html paper="arxiv-2102-08850" %}

## Reading the settings of a camera

**Intuition first.** A machine takes photographs of a teapot. Hidden dials set the teapot's position, its angle and the colour of the light. You only see the photographs. Now you also receive pairs in which the dials moved only a little. Could you work out the dials?

[Zimmermann et al.](https://arxiv.org/abs/2102.08850) prove that contrastive learning can do this, under conditions.

## The assumed world

A hidden vector $$z$$ lies on a sphere, and all directions are equally likely. An unknown one-to-one process $$g$$ turns it into an observation $$x=g(z)$$. A positive pair comes from two nearby hidden vectors, with

<div class="formula-box">
\[
p(\tilde z\mid z)\;\propto\;e^{\kappa\,z^\top\tilde z}.
\]
</div>

A large $$\kappa$$ means that the two settings are very similar.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="contrastive-learning-inverts-f1-title contrastive-learning-inverts-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="contrastive-learning-inverts-f1-title">Generation and its inverse</title>
<desc id="contrastive-learning-inverts-f1-desc">Hidden factors leads to Unknown process leads to Observations leads to Encoder recovers factors.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Generation and its inverse</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="84" text-anchor="middle" font-size="15">Hidden factors</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="84" text-anchor="middle" font-size="15">Unknown process</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="84" text-anchor="middle" font-size="15">Observations</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="66" text-anchor="middle" font-size="15">Encoder</text>
<text x="555" y="84" text-anchor="middle" font-size="15">recovers</text>
<text x="555" y="102" text-anchor="middle" font-size="15">factors</text></g>
</svg>
<figcaption>The encoder never sees the hidden factors. The information comes from knowing which observations belong together.</figcaption>
</figure></div>

## The result

With infinitely many negatives and a flexible encoder $$f$$, a minimiser of the contrastive loss satisfies

<div class="formula-box">
\[
f(g(z))=A\,z\qquad\text{with }A\text{ orthogonal}.
\]
</div>

The intuition has three steps. The loss compares the encoder's similarities with the true probabilities of pairs. At the optimum the two agree, so dot products between hidden vectors are preserved. A map that preserves all dot products on a sphere is a rotation or a reflection. The unknown process $$g$$ may be highly non-linear, and the encoder still undoes it completely.

## Worked example: what a rotation leaves open

Let the true factors be $$z=(1,0)$$, meaning "far to the right, no tilt". With a rotation by $$45^\circ$$, the encoder returns about $$(0.71,0.71)$$. No information is lost, and a linear readout trained on a few known examples can recover both factors.

But neither output coordinate *is* "position" or "tilt". Each mixes the two. Recovering the hidden space is a different achievement from finding named, separate factors. With other pair distributions, the paper derives losses that also reduce this ambiguity.

## Testing on known worlds

The factors are unknown for real photographs, so the authors use generated data. A linear readout of the true factors gives:

| Setting | Explained variance |
|---|---:|
| Assumptions satisfied | 99.4% |
| Pairs from other distributions | above 99% |
| Factors not uniform | 98–99% |

They also render 3D scenes with shadows and changing light. With matching assumptions, the readout still explains about 97%. When the pairs come from standard image augmentations instead of controlled changes of the factors, this falls to about 46%. The choice of pairs is decisive.

## Limits worth remembering

- Ordinary augmentations do not change all hidden factors. A crop never rotates the object, so the theory does not promise that a trained SimCLR model recovers everything.
- The process must be one-to-one. An object hidden behind a wall cannot be recovered.
- The proof describes the optimum with infinite negatives.

This work combines two ideas from neighbouring chapters: [uniformity on the sphere](/blog/representation-learning/alignment-uniformity/) and [linear identifiability](/blog/representation-learning/linear-identifiability/). It also prepares the reasoning behind [Platonic JEPAs](/blog/representation-learning/platonic-jepa/).

<div class="insight-box"><strong>Key Insight:</strong> The way you choose positive pairs is an assumption about how the world varies. If the assumption is right, contrastive learning can recover the hidden causes up to a rotation.</div>

## References

1. Zimmermann, R. S., Sharma, Y., Schneider, S., Bethge, M., & Brendel, W. [Contrastive Learning Inverts the Data Generating Process](https://arxiv.org/abs/2102.08850). *ICML 2021 (PMLR 139)*.
