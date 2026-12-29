---
layout: single
title: 'Point-JEPA: Latent Prediction on 3D Point Clouds'
date: 2026-12-28
categories:
- jepa
book: jepa
subsection: domains
tags:
- Point-JEPA
- point-clouds
- 3D-vision
- self-supervised-learning
published: true
excerpt: Point clouds have no natural order, which makes block masking awkward. Point-JEPA orders patches with a simple greedy walk, then applies latent prediction.
author_profile: true
read_time: true
is_overview: false
icon: ☁️
read_mins: 3
permalink: /blog/jepa/point-jepa/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Point-JEPA groups points into small patches, arranges the patches so that neighbours in the list are usually neighbours in space, and predicts hidden blocks in feature space. The simple ordering makes contiguous blocks cheap to sample. A linear SVM on the frozen features reaches 93.7% on ModelNet40.</div>

{% include paper-preview.html paper="arxiv-2404-16432" %}

## A chair without a reading order

**Intuition first.** A scanner returns a chair as thousands of 3D points. Shuffle the list and it is still the same chair. But if you want to hide "one leg", consecutive entries in a shuffled list are useless, because they are scattered over the whole object.

[Saito, Kudeshia and Poovvancheri](https://arxiv.org/abs/2404.16432) address this practical obstacle. Once nearby patches sit next to each other in a list, choosing a spatial block is as simple as choosing an interval.

## Three steps before prediction

1. **Group.** Farthest-point sampling chooses well-spread centres by always adding the point farthest from those already chosen. Nearest neighbours form a patch around each one.
2. **Embed.** A small PointNet turns each patch into a vector. Max-pooling makes the result independent of point order.
3. **Order.** Start at the centre with the smallest coordinate sum. Then move repeatedly to the closest unvisited centre.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="point-jepa-f1-title point-jepa-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="point-jepa-f1-title">Turning a point set into a JEPA problem</title>
<desc id="point-jepa-f1-desc">Point patches leads to Greedy sequence leads to Context and target blocks leads to Latent prediction.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Turning a point set into a JEPA problem</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="84" text-anchor="middle" font-size="15">Point patches</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="84" text-anchor="middle" font-size="15">Greedy sequence</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Context and</text>
<text x="398" y="93" text-anchor="middle" font-size="15">target blocks</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Latent</text>
<text x="555" y="93" text-anchor="middle" font-size="15">prediction</text></g>
</svg>
<figcaption>Shared ordering makes context and target selection cheap, because spatial blocks become index ranges.</figcaption>
</figure></div>

## The objective

The target encoder processes all patches. The predictor estimates the features of $$M$$ target blocks from the visible context:

<div class="formula-box">
\[
\mathcal L=\frac1M\sum_{i=1}^{M}\sum_{j\in B_i}
\operatorname{SmoothL1}(\hat y_j,y_j),\qquad
\bar\theta\leftarrow\tau\bar\theta+(1-\tau)\theta .
\]
</div>

The second expression is the moving-average update of the target encoder. No 3D points are reconstructed, which avoids the cost of a decoder in input space.

## Worked example: the greedy walk

Take four patch centres in a plane: $$A=(0,0)$$, $$B=(5,0)$$, $$C=(1,1)$$ and $$D=(1,0)$$.

- Start at $$A$$, which has the smallest coordinate sum.
- $$D$$ is nearest, at distance $$1$$.
- From $$D$$, $$C$$ is at distance $$1$$ and $$B$$ at distance $$4$$, so go to $$C$$.
- Only $$B$$ remains, at distance $$\sqrt{17}\approx4.12$$.

The sequence is $$A,D,C,B$$. The first three are close together, but the final pair is not. If a target block covers positions 2 and 3, the model must predict $$D$$ and $$C$$, a compact region. A block covering positions 3 and 4 would contain $$C$$ and $$B$$, which lie apart. The authors acknowledge such gaps: neighbouring indices usually, though not always, mean neighbouring patches.

## Results

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="point-jepa-f2-title point-jepa-f2-desc" viewBox="0 0 640 224" style="width:100%;max-width:640px;height:auto">
<title id="point-jepa-f2-title">ModelNet40 accuracy with a linear classifier</title>
<desc id="point-jepa-f2-desc">Point-BERT: 87.4%; Point-MAE: 90%; Point-M2AE: 92.9%; CluRender: 93.2%; Point-JEPA: 93.7%</desc>
<rect width="640" height="224" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">ModelNet40 accuracy with a linear classifier</text>
<text x="235" y="63" text-anchor="end" font-size="14">Point-BERT</text><rect x="245" y="46" width="280" height="24" rx="4" fill="#0f766e"/><text x="532" y="63" font-size="14">87.4%</text>
<text x="235" y="97" text-anchor="end" font-size="14">Point-MAE</text><rect x="245" y="80" width="288" height="24" rx="4" fill="#2563eb"/><text x="540" y="97" font-size="14">90%</text>
<text x="235" y="131" text-anchor="end" font-size="14">Point-M2AE</text><rect x="245" y="114" width="297" height="24" rx="4" fill="#7c3aed"/><text x="549" y="131" font-size="14">92.9%</text>
<text x="235" y="165" text-anchor="end" font-size="14">CluRender</text><rect x="245" y="148" width="298" height="24" rx="4" fill="#b45309"/><text x="550" y="165" font-size="14">93.2%</text>
<text x="235" y="199" text-anchor="end" font-size="14">Point-JEPA</text><rect x="245" y="182" width="300" height="24" rx="4" fill="#be123c"/><text x="552" y="199" font-size="14">93.7%</text></g>
</svg>
<figcaption>Models pretrained on ShapeNet. Values from Table 1 of the paper.</figcaption>
</figure></div>

Two findings are worth separating.

- **Frozen features.** Point-JEPA leads this comparison, and also the few-shot settings reported by the authors.
- **Full fine-tuning.** Point2Vec remains ahead on ModelNet40, at 94.8% against 94.1% with voting.

The greedy order also trained faster in their setup: 7.47 hours, against 8.30 for z-ordering and 10.78 for Hilbert ordering.

## Limits worth remembering

Pretraining uses ShapeNet, which contains single, clean objects. The authors list detection and scene-level segmentation as future work. A greedy walk starting near an object's edge is a sensible choice for one chair, but a full room may need something else.

The masking result does transfer: several smaller target blocks worked better than one large mask. This echoes the lesson of [I-JEPA](/blog/jepa/i-jepa/) that the mask defines the problem.

<div class="insight-box"><strong>Key Insight:</strong> The main contribution is a data-structuring step. With a cheap notion of "nearby", standard latent prediction works on unordered 3D data without input reconstruction.</div>

## References

1. Saito, A., Kudeshia, P., & Poovvancheri, J. [Point-JEPA: A Joint Embedding Predictive Architecture for Self-Supervised Learning on Point Cloud](https://arxiv.org/abs/2404.16432). *arXiv preprint, 2024 (revised 2025)*.
