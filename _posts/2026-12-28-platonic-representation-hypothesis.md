---
layout: single
title: 'The Platonic Representation Hypothesis: Are Models Converging?'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: platonic
tags:
- Platonic Representation Hypothesis
- multimodal
- alignment
- convergence
published: true
excerpt: Vision and language models never see each other's data, yet as they improve they relate the world in increasingly similar ways. This paper proposes a reason.
author_profile: true
read_time: true
is_overview: false
icon: 🏛️
read_mins: 3
permalink: /blog/representation-learning/platonic-representation-hypothesis/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> The hypothesis states that capable networks, trained on different data and with different objectives, are converging towards a shared statistical model of reality. The main evidence is that better language models agree more with vision models about which examples are neighbours. The measured agreement is still low, and the authors present the endpoint as a conjecture.</div>

{% include paper-preview.html paper="arxiv-2405-07987" %}

## Two shadows of the same object

**Intuition first.** Hold a cup in front of a lamp. From one side its shadow is a rectangle, from above it is a circle. Someone who studies many shadows of each kind could eventually work out the same cup.

In Plato's cave, prisoners see only shadows of the real world. [Huh et al.](https://arxiv.org/abs/2405.07987) suggest that images and text are such shadows, and that models of either are recovering the same thing behind them.

> Neural networks, trained with different objectives on different data and modalities, are converging to a shared statistical model of reality in their representation spaces.

## How do you compare an image model and a text model?

Their vectors live in unrelated spaces, so you cannot subtract them. You can compare *neighbourhoods*. Take 1,024 images with captions. For each pair, find the 10 nearest images according to the vision model and the 10 nearest captions according to the language model. Then count the overlap:

<div class="formula-box">
\[
m_{\text{kNN}}=\frac1n\sum_{i=1}^{n}\frac{|\mathcal N_k^{\text{img}}(i)\cap\mathcal N_k^{\text{txt}}(i)|}{k}.
\]
</div>

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="platonic-representation-hypothesis-f1-title platonic-representation-hypothesis-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="platonic-representation-hypothesis-f1-title">Mutual nearest neighbours</title>
<desc id="platonic-representation-hypothesis-f1-desc">Image and its caption leads to Neighbours in each model leads to Count shared neighbours leads to Average over pairs.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Mutual nearest neighbours</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Image and its</text>
<text x="85" y="93" text-anchor="middle" font-size="15">caption</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Neighbours in</text>
<text x="242" y="93" text-anchor="middle" font-size="15">each model</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Count shared</text>
<text x="398" y="93" text-anchor="middle" font-size="15">neighbours</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Average over</text>
<text x="555" y="93" text-anchor="middle" font-size="15">pairs</text></g>
</svg>
<figcaption>No training is needed. The two models only have to rank the same set of image-caption pairs.</figcaption>
</figure></div>

## Worked example

For the picture of a beach, the vision model returns the pairs {harbour, lake, desert}. For its caption, the language model returns {lake, harbour, holiday}. Two of three neighbours agree, so this pair scores $$2/3$$.

Two unrelated models would share about $$k/n=10/1024\approx1\%$$ of their neighbours. The best alignment reported in the paper is about $$0.16$$: far above chance, and far below the maximum of 1. In concrete terms, of ten neighbours, fewer than two are shared on average.

## The evidence

- Among 78 vision models, those that solve more tasks are more similar to one another.
- Language models with better language performance align better with vision models, although they never saw an image.
- More detailed captions increase the alignment.

## Why would this happen?

The authors propose three pressures. **More tasks** leave fewer representations that work for all of them. **Larger models** can represent more functions, so they are more likely to contain and find a shared solution. A **preference for simple solutions** steers them towards the same one.

They also describe an idealised world in which contrastive learners recover how often events occur together. If each modality is a one-to-one view of the same events, every learner arrives at the same similarities.

## The objections were already in the paper

Real modalities are not one-to-one. A sentence cannot fully describe a sunset, and a photograph cannot show the statement "I believe in the freedom of speech". The authors discuss this limit, the influence of the metric, and the possibility that human choices push models towards each other.

They also leave open whether $$0.16$$ signals strong agreement plus noise, or a large unexplained gap. Much of the later work in this section tries to answer that question. [One group](/blog/representation-learning/aristotelian-view/) finds that only local structure converges, [another](/blog/representation-learning/back-into-platos-cave/) finds only coarse structure, and [a third](/blog/representation-learning/platonic-jepa/) proves convergence under specific conditions.

## Why it matters

If the hypothesis is right, data from one modality can help another, and translating between models should need few paired examples. Several chapters in [the next part](/blog/representation-learning/relative-representations/) turn this prediction into a method.

<div class="insight-box"><strong>Key Insight:</strong> The hypothesis is about relations, not coordinates. Two models can use entirely different vectors and still agree on what is similar to what.</div>

## References

1. Huh, M., Cheung, B., Wang, T., & Isola, P. [The Platonic Representation Hypothesis](https://arxiv.org/abs/2405.07987). *ICML 2024 (PMLR 235)*.
