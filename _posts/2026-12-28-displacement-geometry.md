---
layout: single
title: 'Displacement Geometry: Models Share Directions, Not Positions'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: platonic
tags:
- geometry
- alignment
- CLIP
- knowledge-transfer
published: true
excerpt: The step from "cat" to "dog" points in a similar direction across models, even when the positions of "cat" and "dog" do not match.
author_profile: true
read_time: true
is_overview: false
icon: 🧭
read_mins: 3
permalink: /blog/representation-learning/displacement-geometry/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Most studies compare where models place examples. This one compares the arrows between them. Across 44 vision and language encoders, one rotation is enough to make many of these arrows roughly parallel, and more so for concepts than for single examples. The authors use the shared structure to import visual detail from DINO into CLIP.</div>

{% include paper-preview.html paper="arxiv-2609-24209" %}

## Two maps, one walk

**Intuition first.** Two maps of a city are cropped differently. The station is in the corner of one and in the centre of the other. Still, "from the station to the cathedral" means walking north-east on both. Positions differ and directions agree.

[Shang et al.](https://arxiv.org/abs/2609.24209) ask whether representations behave like these maps.

## Comparing arrows

Reduce both spaces to the same dimension and whiten them, so that every direction has equal variance. Then fit a single rotation on held-out examples. Finally compare, for inputs $$i$$ and $$j$$ in models $$a$$ and $$b$$:

<div class="formula-box">
\[
\underbrace{\cos(a_i,b_i)}_{\text{same position?}}
\qquad\text{and}\qquad
\underbrace{\cos(a_i-a_j,\;b_i-b_j)}_{\text{same direction?}}
\]
</div>

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="displacement-geometry-f1-title displacement-geometry-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="displacement-geometry-f1-title">One simple alignment</title>
<desc id="displacement-geometry-f1-desc">Common dimension leads to Whiten leads to Fit one rotation leads to Compare positions and arrows.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">One simple alignment</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Common</text>
<text x="85" y="93" text-anchor="middle" font-size="15">dimension</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="84" text-anchor="middle" font-size="15">Whiten</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Fit one</text>
<text x="398" y="93" text-anchor="middle" font-size="15">rotation</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="66" text-anchor="middle" font-size="15">Compare</text>
<text x="555" y="84" text-anchor="middle" font-size="15">positions and</text>
<text x="555" y="102" text-anchor="middle" font-size="15">arrows</text></g>
</svg>
<figcaption>The same rotation is used for every measurement, so no score receives special treatment.</figcaption>
</figure></div>

## Worked example: a private offset

In model $$a$$, cat is $$(1,0,0)$$ and dog is $$(0,1,0)$$. Model $$b$$ adds something of its own to all animals: cat is $$(1,0,2)$$ and dog is $$(0,1,2)$$.

- Positions: $$\cos=1/\sqrt5\approx0.45$$ for both animals.
- Arrow from dog to cat: $$(1,-1,0)$$ in both models, so $$\cos=1$$.

Subtraction removes whatever the two animals share, including the private part. The paper describes representations in this way: a shared semantic component plus a model-specific one.

## What the 44 encoders show

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="displacement-geometry-f2-title displacement-geometry-f2-desc" viewBox="0 0 640 258" style="width:100%;max-width:640px;height:auto">
<title id="displacement-geometry-f2-title">Agreement for concepts</title>
<desc id="displacement-geometry-f2-desc">Vision pairs, position: 0.41; Vision pairs, direction: 0.73; Language pairs, position: 0.36; Language pairs, direction: 0.91; Cross-modal, position: 0.25; Cross-modal, direction: 0.49</desc>
<rect width="640" height="258" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Agreement for concepts</text>
<text x="235" y="63" text-anchor="end" font-size="14">Vision pairs, position</text><rect x="245" y="46" width="135" height="24" rx="4" fill="#0f766e"/><text x="387" y="63" font-size="14">0.41</text>
<text x="235" y="97" text-anchor="end" font-size="14">Vision pairs, direction</text><rect x="245" y="80" width="241" height="24" rx="4" fill="#2563eb"/><text x="493" y="97" font-size="14">0.73</text>
<text x="235" y="131" text-anchor="end" font-size="14">Language pairs, position</text><rect x="245" y="114" width="119" height="24" rx="4" fill="#7c3aed"/><text x="371" y="131" font-size="14">0.36</text>
<text x="235" y="165" text-anchor="end" font-size="14">Language pairs, direction</text><rect x="245" y="148" width="300" height="24" rx="4" fill="#b45309"/><text x="552" y="165" font-size="14">0.91</text>
<text x="235" y="199" text-anchor="end" font-size="14">Cross-modal, position</text><rect x="245" y="182" width="82" height="24" rx="4" fill="#be123c"/><text x="334" y="199" font-size="14">0.25</text>
<text x="235" y="233" text-anchor="end" font-size="14">Cross-modal, direction</text><rect x="245" y="216" width="162" height="24" rx="4" fill="#0f766e"/><text x="414" y="233" font-size="14">0.49</text></g>
</svg>
<figcaption>Average cosine across pairs of independently trained encoders. Values reported in the paper.</figcaption>
</figure></div>

For single examples the same pattern holds more weakly: 0.31 for directions between vision and language, against 0.19 for positions. Concepts are averages over many examples, and averaging removes noise.

The training objective matters as well. Fine-tuning kept positions and reduced agreement in directions, whereas distilling relations did the opposite. This matches what the authors predicted.

## A practical use: Shadow Casting

If semantics are shared and special abilities are private, one could import only the private part. The authors run DINO once over a dataset, store its outputs, and train small add-ons that bring its fine visual detail into a frozen CLIP. For CLIP-Large, accuracy on a test of visual detail (MMVP) rises from 20.0% to 29.6%.

## Limits worth remembering

- The study does not evaluate neighbour overlap or CKA, so it does not show that directions survive where those weaken.
- A cross-modal value of 0.49 for concepts is partial agreement.
- One global rotation cannot capture structure that needs different rotations in different regions, a theme of [local orthogonal atlases](/blog/representation-learning/local-orthogonal-atlases/).
- The largest current models were not included.

<div class="insight-box"><strong>Key Insight:</strong> Subtracting two representations cancels what is private to both. The difference between concepts can be shared even when the concepts themselves are placed differently.</div>

## References

1. Shang, C., Tang, Y., Ou Yang, J. J., Xu, R., Breuer, A., & Singh, N. [Displacement Geometry Captures Platonic Shared Reality Across Models and Modalities](https://arxiv.org/abs/2609.24209). *NeurIPS 2026*.
