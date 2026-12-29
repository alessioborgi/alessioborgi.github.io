---
layout: single
title: 'Model Stitching: Can Two Networks Swap Parts?'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: measurement
tags:
- model-stitching
- representational-similarity
- Anna-Karenina
- analysis
published: true
excerpt: Connect the first layers of one network to the last layers of another. If the hybrid still works, their representations are compatible in a practical sense.
author_profile: true
read_time: true
is_overview: false
icon: 🪡
read_mins: 3
permalink: /blog/representation-learning/model-stitching/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Similarity scores compare activations. Stitching tests whether one network can actually use another network's activations. A small trainable layer joins the two frozen halves, and the loss in accuracy measures their incompatibility. Good vision networks turn out to be surprisingly interchangeable, even when one was trained without labels.</div>

{% include paper-preview.html paper="arxiv-2106-07682" %}

## Will the plug fit?

**Intuition first.** Two electrical systems may look very different. The practical test is to build a simple adapter and see whether the lamp turns on. If a simple adapter is enough, the systems were compatible after all.

[Bansal, Nakkiran and Barak](https://arxiv.org/abs/2106.07682) apply the test to networks. The idea goes back to Lenc and Vedaldi (2015).

## The stitching penalty

Take the first layers $$r$$ of one network and the layers after $$\ell$$ of another network $$A$$. Freeze both. Train only a simple layer $$s$$ between them, such as a $$1\times1$$ convolution:

<div class="formula-box">
\[
\mathcal L_\ell(r;A)=\inf_{s\in\mathcal S}\mathcal L\bigl(A_{>\ell}\circ s\circ r\bigr),
\qquad
\text{penalty}=\mathcal L_\ell(r;A)-\mathcal L(A).
\]
</div>

The infimum simply means "with the best adapter of the allowed kind". The penalty is what this best hybrid loses compared with the intact network $$A$$.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="model-stitching-f1-title model-stitching-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="model-stitching-f1-title">A stitched network</title>
<desc id="model-stitching-f1-desc">Input leads to First layers of network one leads to Small trained adapter leads to Last layers of network two.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">A stitched network</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="84" text-anchor="middle" font-size="15">Input</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">First layers of</text>
<text x="242" y="93" text-anchor="middle" font-size="15">network one</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Small trained</text>
<text x="398" y="93" text-anchor="middle" font-size="15">adapter</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Last layers of</text>
<text x="555" y="93" text-anchor="middle" font-size="15">network two</text></g>
</svg>
<figcaption>Both networks stay frozen. Only the small connecting layer is trained.</figcaption>
</figure></div>

The adapter must stay weak. A powerful adapter could solve the task by itself, and the test would say nothing about the original networks.

## Worked example: reading the result

Network $$A$$ classifies 92% of images correctly. With the first layers of network B, it reaches 91%. The penalty is one percentage point: replacing half of $$A$$ costs one image in a hundred.

If the hybrid reached 94%, the penalty would be negative. The new first layers would be *better* for $$A$$ than its own. A symmetric score such as [CKA](/blog/representation-learning/cka/) cannot express this direction. (The numbers here are illustrative.)

## Snowflakes or happy families?

The paper contrasts two pictures. In the **snowflake** picture, every trained network is unique inside. In the **Anna Karenina** picture, named after the opening line of Tolstoy's novel, all successful networks are alike.

The experiments, all in vision, mostly support the second:

- Networks trained from different seeds can be stitched at every layer with little loss.
- ResNet-50 networks trained with self-supervision can be stitched to a supervised ResNet-50 on ImageNet.
- First layers trained with more data, more width or more time can improve a weaker network. The authors call this "more is better".

## How it differs from CKA

A stitching penalty has units that matter: accuracy. It also ignores differences that do not affect the task. In the width experiment, better layers could be plugged in although their CKA was only between 0.7 and 0.9, which on its own would be hard to interpret.

CKA remains the better first tool when you have many layers to compare, since it needs no training. Stitching is worth its cost when the question is whether information can be *used*.

## Limits worth remembering

Each comparison requires training an adapter, so stitching is slower than computing a score. Different architectures need a careful choice of adapter. Most importantly, success shows that the second network can *use* the representation. It does not show that both networks originally computed it in the same way.

[Relative representations](/blog/representation-learning/relative-representations/) take the next step and remove the trained adapter.

<div class="insight-box"><strong>Key Insight:</strong> Stitching replaces "do these look alike?" with "can one replace the other?". The answer is measured in task performance and can depend on the direction.</div>

## References

1. Bansal, Y., Nakkiran, P., & Barak, B. [Revisiting Model Stitching to Compare Neural Representations](https://arxiv.org/abs/2106.07682). *NeurIPS 2021*.
