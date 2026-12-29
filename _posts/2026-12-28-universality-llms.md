---
layout: single
title: 'Universality in LLMs: Meaning Lives in the Slow Waves'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: domains
tags:
- LLM
- renormalization-group
- statistical-physics
- multilingual
published: true
excerpt: Translations share meaning but no words. Inside language models, what they share appears in slow patterns that extend across many tokens.
author_profile: true
read_time: true
is_overview: false
icon: 🌊
read_mins: 3
permalink: /blog/representation-learning/universality-llms/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Sentences and their translations have similar representations in the middle of a language model. This paper studies which part of the activity they share. It borrows tools from physics that examine a system at different scales. The common information sits in slow, long-range patterns, and the middle layers show signs of scale invariance.</div>

{% include paper-preview.html paper="arxiv-2612-11262" %}

## Step back from the painting

**Intuition first.** Stand very close to a painting and you see brush strokes. Two painters of the same landscape use entirely different strokes. Step back, and the hills and the river appear in both.

A sentence and its translation differ in every word and in the word order. [Acevedo et al.](https://arxiv.org/abs/2612.11262) ask whether their similarity appears when one steps back from single tokens.

## Physics has a tool for stepping back

Water near its critical point and a magnet near its critical temperature consist of very different matter. Still, their large-scale fluctuations follow the same laws. Physicists explain this *universality* with the **renormalization group**: average small groups of neighbours, rescale, and repeat. Microscopic differences fade and a common large-scale description may remain.

Here the neighbours are consecutive tokens, and the values are neuron activations.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="universality-llms-f1-title universality-llms-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="universality-llms-f1-title">Coarse-graining a sentence</title>
<desc id="universality-llms-f1-desc">Activity per token leads to Average neighbours leads to Rescale and repeat leads to Large-scale pattern.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Coarse-graining a sentence</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Activity per</text>
<text x="85" y="93" text-anchor="middle" font-size="15">token</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Average</text>
<text x="242" y="93" text-anchor="middle" font-size="15">neighbours</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Rescale and</text>
<text x="398" y="93" text-anchor="middle" font-size="15">repeat</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Large-scale</text>
<text x="555" y="93" text-anchor="middle" font-size="15">pattern</text></g>
</svg>
<figcaption>Averaging keeps slow variations and removes what differs from one token to the next.</figcaption>
</figure></div>

## Worked example: how fast does averaging calm things down?

Average $$a$$ consecutive tokens and measure the variance of the result. It shrinks as $$a^{-\beta}$$.

- **Independent tokens:** $$\beta=1$$. Averaging 16 tokens leaves $$1/16\approx6\%$$ of the variance.
- **Middle layers in the paper:** $$\beta\approx0.54$$. Averaging 16 tokens leaves $$16^{-0.54}\approx22\%$$.

The fluctuations survive averaging because distant tokens move together. Compare a crowd of strangers with a choir: average many strangers' voices and they blur into noise, while the choir's melody remains. Their correlation decays slowly, as a power law:

<div class="formula-box">
\[
C(\tau)\sim\tau^{-\alpha},\qquad f(k)\sim k^{-\gamma},\qquad \alpha+\gamma\approx1 .
\]
</div>

$$C$$ is the correlation at distance $$\tau$$, and $$f$$ is the strength of the wave with frequency $$k$$. The last relation is predicted for such systems and holds approximately in the middle layers.

## Where translations agree

The authors split activations into slow and fast waves along the sentence. They then compare a text with its translation separately for each frequency. Agreement concentrates in the **slow** waves. It is not only the average over all tokens, since slow but varying patterns agree too.

This suggests a picture of the network: early layers handle specific tokens, middle layers carry broad content, and final layers return to the details of the next word.

## How far does the analogy go?

A power law is suggestive, and it does not by itself prove that a language model is a critical physical system. The authors speak of *initial evidence* for a common large-scale distribution. Three cautions apply:

- Sentences have finite length, so scaling can only be observed over a limited range.
- Natural text itself contains long-range correlations, which the model may partly inherit.
- The experiments concern languages. Whether images and captions share slow patterns in the same way is left open.

Even without the physics, the practical idea is attractive: compare representations scale by scale, not with one overall number. A single average over all tokens keeps only the constant part and discards every wave.

<div class="insight-box"><strong>Key Insight:</strong> Translations agree in slow patterns across many tokens rather than in the details of single tokens. Separating the scales shows where shared meaning may be carried.</div>

## References

1. Acevedo, S., Biroli, G., Laio, A., & Baroni, M. [Universality in LLM Representations](https://arxiv.org/abs/2612.11262). *arXiv preprint, 2026*.
