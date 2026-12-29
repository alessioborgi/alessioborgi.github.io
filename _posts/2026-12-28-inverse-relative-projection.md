---
layout: single
title: 'Inverse Relative Projection: Translating Between Latent Spaces'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: alignment
tags:
- relative-representations
- latent-translation
- model-stitching
- linear-algebra
published: true
excerpt: Relative representations are a common language, but old classifiers do not speak it. This method translates back into the coordinates they expect.
author_profile: true
read_time: true
is_overview: false
icon: ↩️
read_mins: 3
permalink: /blog/representation-learning/inverse-relative-projection/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Relative representations need a decoder trained to read them. This paper goes one step further and inverts the projection, so that a vector from one network is rewritten in the coordinates of another. Existing classifiers then work unchanged. The inversion is only stable if the anchors are sufficiently different from one another.</div>

{% include paper-preview.html paper="arxiv-2406-15057" %}

## Translating there and back

**Intuition first.** You want to send a message from Finnish to Portuguese, but the only interpreters know English. Translate Finnish into English, then English into Portuguese. Neither interpreter needs the other's language.

[Relative representations](/blog/representation-learning/relative-representations/) are the English in this story. [Maiorca et al.](https://arxiv.org/abs/2406.15057) add the second interpreter.

## The two projections

Let $$A_X$$ and $$A_Y$$ hold the same anchor examples, encoded by the source and the target network, with one anchor per row. All vectors have unit length.

<div class="formula-box">
\[
X_{\text{rel}}=X_{\text{abs}}A_X^\top,
\qquad
\hat Y_{\text{abs}}=X_{\text{rel}}\,(A_Y^\top)^{-1}.
\]
</div>

The first step describes the input by its similarities to the anchors. The second asks: which vector in the *target* space has these similarities? Each anchor contributes one linear equation, and the inverse solves them together. A pseudo-inverse is used when the matrix is not square.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="inverse-relative-projection-f1-title inverse-relative-projection-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="inverse-relative-projection-f1-title">From one network to another</title>
<desc id="inverse-relative-projection-f1-desc">Source vector leads to Similarities to anchors leads to Target vector leads to Existing classifier.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">From one network to another</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="84" text-anchor="middle" font-size="15">Source vector</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Similarities to</text>
<text x="242" y="93" text-anchor="middle" font-size="15">anchors</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="84" text-anchor="middle" font-size="15">Target vector</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Existing</text>
<text x="555" y="93" text-anchor="middle" font-size="15">classifier</text></g>
</svg>
<figcaption>Each network only needs its own anchor vectors. The two spaces never have to be available together.</figcaption>
</figure></div>

## Worked example: rebuilding a vector

The input has similarities $$(0.6,0.8)$$ to two anchors. In the target network, the anchors are $$(0,1)$$ and $$(-1,0)$$. We look for $$y$$ with

- $$y\cdot(0,1)=0.6$$, so $$y_2=0.6$$
- $$y\cdot(-1,0)=0.8$$, so $$y_1=-0.8$$

The result, $$(-0.8,0.6)$$, is exactly the rotated vector from the example in [relative representations](/blog/representation-learning/relative-representations/).

## Why anchors must differ

Suppose the target anchors are $$(1,0)$$ and $$(1,0.01)$$, nearly the same. Then $$y_2$$ is found by dividing a difference of similarities by $$0.01$$. An error of only $$0.01$$ in one similarity moves $$y_2$$ by a full unit. The **condition number** of the anchor matrix measures this sensitivity: it is small when the anchors point in clearly different directions.

The paper reduces this problem by **pruning** anchors that are too similar, and by averaging inversions over several subsets. In its tests, a stable inverse mattered more than a large number of anchors.

## What about lost length?

Normalisation discards the length of the original vector. The method assumes that the target classifier mostly cares about direction. The authors test this assumption by rescaling the inputs of several pretrained models, and find that predictions are robust over a useful range. It should be checked for a new model.

## What it makes possible

Any encoder can be paired with any existing classifier, even when their dimensions differ. The authors test images, text and a news dataset containing both. Translating *from* language encoders worked better than from vision encoders. As expected, plugging in the raw vectors without translation performed at about the level of guessing.

## Limits worth remembering

- Corresponding anchors are still necessary.
- A linear inverse cannot repair non-linear differences between the spaces.
- The best number and choice of anchors remain open.

<div class="insight-box"><strong>Key Insight:</strong> Similarities to shared anchors contain enough information to rebuild a vector in another network's coordinates, provided the anchors point in clearly different directions.</div>

## References

1. Maiorca, V., Moschella, L., Fumero, M., Locatello, F., & Rodolà, E. [Latent Space Translation via Inverse Relative Projection](https://arxiv.org/abs/2406.15057). *arXiv preprint, 2024*.
