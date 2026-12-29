---
layout: single
title: 'Back into Plato''s Cave: Does Convergence Survive More Data?'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: platonic
tags:
- Platonic Representation Hypothesis
- evaluation
- scale
- Umwelt
published: true
excerpt: With 1,024 examples, vision and language models seem to agree about neighbours. With millions, the fine-grained agreement falls while the coarse structure stays.
author_profile: true
read_time: true
is_overview: false
icon: 🕳️
read_mins: 3
permalink: /blog/representation-learning/back-into-platos-cave/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> The original evidence for convergence used 1,024 image–caption pairs. When the gallery grows to millions and the number of neighbours stays fixed, the overlap between vision and language falls sharply. Coarse categories remain shared. The authors describe the two modalities as overlapping worlds, each with its own fine organisation.</div>

{% include paper-preview.html paper="arxiv-2604-18572" %}

## Agreement is easy in a small town

**Intuition first.** Ask two people for the restaurant most similar to a pizzeria. In a village with five restaurants, they will probably agree. In a city with ten thousand, one will choose by the taste of the dough and the other by the neighbourhood. Both are sensible, and they disagree.

[Koepke et al.](https://arxiv.org/abs/2604.18572) find the same effect in the evidence for the [Platonic Representation Hypothesis](/blog/representation-learning/platonic-representation-hypothesis/).

## What happens at scale

A vision model may match a car with another car in the same pose. A language model may match its caption with the same car model in any pose. The denser the gallery, the more such differences show. With only 1,024 images there may be just one other car, and both models must choose it.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="back-into-platos-cave-f2-title back-into-platos-cave-f2-desc" viewBox="0 0 640 190" style="width:100%;max-width:640px;height:auto">
<title id="back-into-platos-cave-f2-title">Neighbour agreement as the gallery grows</title>
<desc id="back-into-platos-cave-f2-desc">1,024 pairs, k=10: 0.135; 1,024 pairs, k=1: 0.058; 15M pairs, k=10: 0.008; 15M pairs, k=1: 0.001</desc>
<rect width="640" height="190" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Neighbour agreement as the gallery grows</text>
<text x="235" y="63" text-anchor="end" font-size="14">1,024 pairs, k=10</text><rect x="245" y="46" width="300" height="24" rx="4" fill="#0f766e"/><text x="552" y="63" font-size="14">0.135</text>
<text x="235" y="97" text-anchor="end" font-size="14">1,024 pairs, k=1</text><rect x="245" y="80" width="129" height="24" rx="4" fill="#2563eb"/><text x="381" y="97" font-size="14">0.058</text>
<text x="235" y="131" text-anchor="end" font-size="14">15M pairs, k=10</text><rect x="245" y="114" width="18" height="24" rx="4" fill="#7c3aed"/><text x="270" y="131" font-size="14">0.008</text>
<text x="235" y="165" text-anchor="end" font-size="14">15M pairs, k=1</text><rect x="245" y="148" width="2" height="24" rx="4" fill="#b45309"/><text x="254" y="165" font-size="14">0.001</text></g>
</svg>
<figcaption>Mutual k-nearest-neighbour scores between DINOv2 and OpenLLaMA, as reported in the paper.</figcaption>
</figure></div>

If $$k$$ grows with the gallery, at $$k=n/100$$, the agreement stays roughly stable. Pairs of models from the *same* modality remain much more stable in the fixed-$$k$$ test. So the drop is not simply a problem of large galleries.

The two settings ask different questions. A fixed $$k=10$$ among 15 million asks for the very closest matches. With $$k=n/100$$, the neighbourhood holds 150,000 items, which is closer to asking for the same broad topic.

## Worked example: two ways to read 0.008

By chance, a neighbour set overlaps with probability of about $$k/n$$.

| Gallery | Score | Chance | Ratio |
|---|---:|---:|---:|
| 1,024 | 0.135 | 0.0098 | about 14 |
| 15 million | 0.008 | 0.0000007 | about 12,000 |

The absolute agreement collapses: more than 99% of the fine neighbours differ. The agreement is nevertheless far above chance. (The ratios are my calculation.) Both statements are true, and they answer different questions. "Is there shared structure?" gets a yes. "Is the fine structure shared?" gets a no.

## Three more tests

- **Newer models.** The rise in alignment with language-model strength levels off for recent models.
- **Many-to-many data.** Real images have many captions, and captions fit many images. Allowing this lowers the score. The authors regard this as a limitation of the protocol rather than proof of disagreement.
- **Richer captions.** Longer descriptions help up to roughly 100–250 words. The gap to same-modality agreement remains.

On ImageNet, vision and language agree on the layout of categories. They differ in how they arrange examples *within* a category.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="back-into-platos-cave-f1-title back-into-platos-cave-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="back-into-platos-cave-f1-title">Coarse agreement, fine disagreement</title>
<desc id="back-into-platos-cave-f1-desc">Same broad categories leads to Different order within them leads to Shared coarse structure only.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Coarse agreement, fine disagreement</text>
<rect x="20" y="44" width="183" height="70" rx="8" fill="#ccfbf1"/>
<text x="111" y="84" text-anchor="middle" font-size="15">Same broad categories</text>
<path d="M206 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="229" y="44" width="183" height="70" rx="8" fill="#dbeafe"/>
<text x="320" y="75" text-anchor="middle" font-size="15">Different order within</text>
<text x="320" y="93" text-anchor="middle" font-size="15">them</text>
<path d="M414 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="437" y="44" width="183" height="70" rx="8" fill="#ede9fe"/>
<text x="529" y="75" text-anchor="middle" font-size="15">Shared coarse</text>
<text x="529" y="93" text-anchor="middle" font-size="15">structure only</text></g>
</svg>
<figcaption>Each modality is consistent with other models of its own kind. The arrangements differ between modalities.</figcaption>
</figure></div>

## Overlapping worlds

The biologist Jakob von Uexküll used the word *Umwelt* for the world as an organism perceives it. A tick and a bat share a forest and live in different perceptual worlds. The authors prefer this picture: vision and language overlap in broad meaning without moving towards one common form.

## How strong is the conclusion?

The results weaken a popular reading of the hypothesis, that modality will not matter. They do not prove that convergence is impossible for future models. A [later analysis](/blog/representation-learning/lattice-representation-hypothesis/) argues that part of the drop is a matter of scale: with more data, a fixed $$k$$ asks a finer question. A [second study](/blog/representation-learning/where-alignment-emerges/) finds that the trend with capability returns when captions are clean and informative.

<div class="insight-box"><strong>Key Insight:</strong> An alignment score is always measured at a resolution. Vision and language can share the large map and still disagree on the streets.</div>

## References

1. Koepke, A. S., Zverev, D., Ginosar, S., & Efros, A. A. [Back into Plato's Cave: Examining Cross-modal Representational Convergence at Scale](https://arxiv.org/abs/2604.18572). *arXiv preprint, 2026*.
