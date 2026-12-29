---
layout: single
title: 'Relative Representations: Describing Points by Their Landmarks'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: alignment
tags:
- relative-representations
- anchors
- model-stitching
- latent-space
published: true
excerpt: Replace a vector's coordinates with its similarities to a few shared anchors. Rotations between networks disappear, and their parts become interchangeable.
author_profile: true
read_time: true
is_overview: false
icon: ⚓
read_mins: 3
permalink: /blog/representation-learning/relative-representations/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Two trainings of the same network often learn the same geometry in rotated coordinates. This paper describes each input by its cosine similarity to a fixed set of anchor examples. Rotation and scale then cancel. An encoder can be connected to a decoder trained with a different encoder, without fitting an adapter.</div>

{% include paper-preview.html paper="arxiv-2209-15430" %}

## "Two blocks from the station"

**Intuition first.** Coordinates depend on where a map places its origin. "Two blocks from the station, five from the park" does not. Anyone who knows the landmarks understands the description, whichever map they own.

[Moschella et al.](https://arxiv.org/abs/2209.15430) describe data points in the same way.

## The idea

Choose anchor examples $$a^{(1)},\dots,a^{(m)}$$ and encode them with the same network as everything else. Represent an input $$x$$ by its similarities to them:

<div class="formula-box">
\[
r_x=\bigl(\cos(e_x,e_{a^{(1)}}),\;\dots,\;\cos(e_x,e_{a^{(m)}})\bigr).
\]
</div>

The new vector has one entry per anchor. Its length no longer depends on the width of the network.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="relative-representations-f1-title relative-representations-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="relative-representations-f1-title">Swapping an encoder</title>
<desc id="relative-representations-f1-desc">Encoder one leads to Similarities to anchors leads to Classifier trained with encoder two.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Swapping an encoder</text>
<rect x="20" y="44" width="183" height="70" rx="8" fill="#ccfbf1"/>
<text x="111" y="84" text-anchor="middle" font-size="15">Encoder one</text>
<path d="M206 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="229" y="44" width="183" height="70" rx="8" fill="#dbeafe"/>
<text x="320" y="75" text-anchor="middle" font-size="15">Similarities to</text>
<text x="320" y="93" text-anchor="middle" font-size="15">anchors</text>
<path d="M414 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="437" y="44" width="183" height="70" rx="8" fill="#ede9fe"/>
<text x="529" y="75" text-anchor="middle" font-size="15">Classifier trained</text>
<text x="529" y="93" text-anchor="middle" font-size="15">with encoder two</text></g>
</svg>
<figcaption>The second classifier never sees the first encoder during training. Both use the same anchor examples.</figcaption>
</figure></div>

## Worked example: a rotation disappears

Network A encodes $$x$$ as $$(0.6,0.8)$$ and the anchors as $$(1,0)$$ and $$(0,1)$$. The relative representation is $$(0.6,0.8)$$.

Network B learned the same geometry rotated by $$90^\circ$$: $$x$$ is $$(-0.8,0.6)$$ and the anchors are $$(0,1)$$ and $$(-1,0)$$. Its similarities are

- first anchor: $$(-0.8)(0)+(0.6)(1)=0.6$$
- second anchor: $$(-0.8)(-1)+(0.6)(0)=0.8$$

The absolute vectors differ. The relative ones are identical.

Scale disappears as well. If network B also doubled every vector, all cosines would stay the same. A *shift* of the whole space would not cancel, because it changes the angles seen from the origin. Centring the vectors first reduces this problem.

## Does it work in practice?

The authors train a sentiment classifier on English reviews and use it with encoders of other languages. Translated reviews serve as anchors.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="relative-representations-f2-title relative-representations-f2-desc" viewBox="0 0 640 258" style="width:100%;max-width:640px;height:auto">
<title id="relative-representations-f2-title">English classifier, encoder in another language</title>
<desc id="relative-representations-f2-desc">Spanish, absolute: 43.7; Spanish, relative: 82.8; French, absolute: 54.4; French, relative: 78.5; Japanese, absolute: 48.7; Japanese, relative: 65.7</desc>
<rect width="640" height="258" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">English classifier, encoder in another language</text>
<text x="235" y="63" text-anchor="end" font-size="14">Spanish, absolute</text><rect x="245" y="46" width="158" height="24" rx="4" fill="#0f766e"/><text x="410" y="63" font-size="14">43.7</text>
<text x="235" y="97" text-anchor="end" font-size="14">Spanish, relative</text><rect x="245" y="80" width="300" height="24" rx="4" fill="#2563eb"/><text x="552" y="97" font-size="14">82.8</text>
<text x="235" y="131" text-anchor="end" font-size="14">French, absolute</text><rect x="245" y="114" width="197" height="24" rx="4" fill="#7c3aed"/><text x="449" y="131" font-size="14">54.4</text>
<text x="235" y="165" text-anchor="end" font-size="14">French, relative</text><rect x="245" y="148" width="284" height="24" rx="4" fill="#b45309"/><text x="536" y="165" font-size="14">78.5</text>
<text x="235" y="199" text-anchor="end" font-size="14">Japanese, absolute</text><rect x="245" y="182" width="176" height="24" rx="4" fill="#be123c"/><text x="428" y="199" font-size="14">48.7</text>
<text x="235" y="233" text-anchor="end" font-size="14">Japanese, relative</text><rect x="245" y="216" width="238" height="24" rx="4" fill="#0f766e"/><text x="490" y="233" font-size="14">65.7</text></g>
</svg>
<figcaption>Mean weighted F1 on binary Amazon review sentiment, from Table 4 of the paper. Absolute means the raw vectors.</figcaption>
</figure></div>

The classifier was never trained on the other language. With absolute vectors, the result is close to guessing between two classes. The original English pair reaches 91.5 with absolute and 90.1 with relative representations, so the change of coordinates costs little.

## What must be true

- **Matching anchors.** Both encoders need the same anchors, or anchors that correspond, such as translations.
- **Preserved angles.** The networks must differ mainly by rotation, reflection and scale. A strong non-linear difference does not cancel.
- **Informative anchors.** Too few, or too similar, and different inputs receive similar descriptions.
- **A decoder trained on relative inputs.** Existing classifiers cannot be used directly. [Inverse relative projection](/blog/representation-learning/inverse-relative-projection/) addresses this.

The Japanese result shows that the assumption holds better for some pairs than for others.

<div class="insight-box"><strong>Key Insight:</strong> A shared set of reference examples can act as a shared coordinate system. What needs to match between networks is the angles, not the axes.</div>

## References

1. Moschella, L., Maiorca, V., Fumero, M., Norelli, A., Locatello, F., & Rodolà, E. [Relative Representations Enable Zero-Shot Latent Space Communication](https://arxiv.org/abs/2209.15430). *ICLR 2023*.
