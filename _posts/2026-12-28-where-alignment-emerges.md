---
layout: single
title: Where Does Alignment Emerge, and How Much Is a Lot?
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: platonic
tags:
- Platonic Representation Hypothesis
- layers
- baselines
- captions
published: true
excerpt: Vision–language agreement sits in the later layers and about 100 dimensions. Caption quality decides whether stronger language models appear better aligned.
author_profile: true
read_time: true
is_overview: false
icon: 🔬
read_mins: 3
permalink: /blog/representation-learning/where-alignment-emerges/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> A single alignment score hides where the agreement comes from and how large it is. This paper maps it across layers and dimensions, tests different captions and adds reference points. Separately trained models can align better than CLIP, yet remain far below two models of the same modality.</div>

{% include paper-preview.html paper="arxiv-2611-12869" %}

## Is 0.14 a lot?

**Intuition first.** A child is 120 cm tall. Is that tall? You need the age. An alignment score of 0.14 has the same problem: without reference points, it cannot be read.

[Herbst et al.](https://arxiv.org/abs/2611.12869) supply the reference points, and also look at *where* in the networks the agreement lives.

## Where: late layers, few dimensions

They compare every layer of a vision model with every layer of a language model, using the overlap of 10 nearest neighbours among 1,024 pairs.

- Cross-modal agreement appears mainly in later layers. The last layer is never the best one. A comparison that uses only final layers therefore underestimates the agreement.
- After compressing each representation, about **100 dimensions** retain most of the agreement. The language models have between 1,536 and 5,120.
- Compressing much further destroys it. The shared part is small, but it is not a single direction.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="where-alignment-emerges-f1-title where-alignment-emerges-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="where-alignment-emerges-f1-title">From one score to a location</title>
<desc id="where-alignment-emerges-f1-desc">Compare all layer pairs leads to Keep the best region leads to Compress dimensions leads to See what survives.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">From one score to a location</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Compare all</text>
<text x="85" y="93" text-anchor="middle" font-size="15">layer pairs</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Keep the best</text>
<text x="242" y="93" text-anchor="middle" font-size="15">region</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Compress</text>
<text x="398" y="93" text-anchor="middle" font-size="15">dimensions</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">See what</text>
<text x="555" y="93" text-anchor="middle" font-size="15">survives</text></g>
</svg>
<figcaption>The compression is fitted separately for vision and language, so it does not search for shared directions.</figcaption>
</figure></div>

## How much: building a scale

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="where-alignment-emerges-f2-title where-alignment-emerges-f2-desc" viewBox="0 0 640 156" style="width:100%;max-width:640px;height:auto">
<title id="where-alignment-emerges-f2-title">Peak neighbour agreement on WIT</title>
<desc id="where-alignment-emerges-f2-desc">Vision and language: 0.14; Two language models: 0.5; Two vision models: 0.54</desc>
<rect width="640" height="156" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Peak neighbour agreement on WIT</text>
<text x="235" y="63" text-anchor="end" font-size="14">Vision and language</text><rect x="245" y="46" width="78" height="24" rx="4" fill="#0f766e"/><text x="330" y="63" font-size="14">0.14</text>
<text x="235" y="97" text-anchor="end" font-size="14">Two language models</text><rect x="245" y="80" width="278" height="24" rx="4" fill="#2563eb"/><text x="530" y="97" font-size="14">0.5</text>
<text x="235" y="131" text-anchor="end" font-size="14">Two vision models</text><rect x="245" y="114" width="300" height="24" rx="4" fill="#7c3aed"/><text x="552" y="131" font-size="14">0.54</text></g>
</svg>
<figcaption>Best layer pairs from Figure 1 of the paper. The language value is approximate.</figcaption>
</figure></div>

On datasets with better captions, cross-modal agreement exceeds 0.3. That is higher than for CLIP and SigLIP 2, which were trained on paired data. It is still clearly below pairs from one modality, and below a recent embedding model trained on both.

## Worked example: a normalised reading

Chance agreement is about $$10/1023\approx0.01$$. Take the agreement of two vision models, 0.54, as a practical ceiling. The relative position of 0.14 is then

<div class="formula-box">
\[
\frac{0.14-0.01}{0.54-0.01}\approx0.25 .
\]
</div>

About a quarter of the way from chance to a good same-modality pair. This rescaling is mine, not a statistic from the paper, but it gives the number a meaning.

## Do better language models align better?

It depends on the captions. On short, noisy Wikipedia captions, the relationship with benchmark accuracy is moderate ($$r=0.46$$). On the careful captions of DOCCI it is stronger ($$r=0.66$$). Shortening those captions to 10% of their length keeps most of the effect ($$r=0.59$$). Clean content seems to matter more than length.

The kind of skill matters too. Alignment follows factual and scientific benchmarks, and shows no significant relation with mathematical problem solving on GSM8K. It is not a general measure of intelligence. This is plausible, since a photograph shows facts about the world and rarely the steps of a calculation.

## Limits worth remembering

These are correlations across 21 language models, tested on image–text data with one main metric. Two caption sets differ in more than cleanliness, so the explanation is plausible rather than fully isolated. The results do temper the conclusion of [Back into Plato's Cave](/blog/representation-learning/back-into-platos-cave/) that the trend has ended.

<div class="insight-box"><strong>Key Insight:</strong> Report an alignment score together with chance, a trained cross-modal model and a same-modality pair. Only then can a reader judge its size.</div>

## References

1. Herbst, J., Roschmann, S., Bouniot, Q., & Akata, Z. [Where Does Alignment Emerge and What Does It Mean? A Closer Look at the Platonic Representation Hypothesis](https://arxiv.org/abs/2611.12869). *Neural Network Artifacts workshop, NeurIPS 2026*.
