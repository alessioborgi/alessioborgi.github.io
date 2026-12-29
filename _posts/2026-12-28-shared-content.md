---
layout: single
title: What Do Converging Models Share? Mostly the Nouns
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: platonic
tags:
- content
- Shapley-values
- vision-language
- interpretability
published: true
excerpt: Remove colours, objects or positions from captions and see how alignment reacts. Object nouns explain most of the gain on natural images. Colour does not.
author_profile: true
read_time: true
is_overview: false
icon: 🧩
read_mins: 3
permalink: /blog/representation-learning/shared-content/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> A similarity score says how much two models agree, not about what. This paper removes types of words from captions, in every combination, and assigns credit for the alignment. On natural images, object nouns bring 71% of the gain. Colour is easy to read from both models and still contributes nothing to their alignment on controlled scenes.</div>

{% include paper-preview.html paper="arxiv-2612-08354" %}

## Agreeing about what?

**Intuition first.** Two friends say they loved the same film. One means the music and the other the plot. The ratings match, and the content of the ratings does not.

When a vision model and a language model align, we face the same uncertainty. [Kutlu](https://arxiv.org/abs/2612.08354) opens the score and asks which content it comes from.

## Remove words, watch the score

Keep the image fixed. Remove one type of content from the caption, such as object nouns, actions or spatial expressions, and measure alignment again. Because types interact, do this for every combination and compute each type's average contribution. This is its **Shapley value**:

<div class="formula-box">
\[
\phi_i=\sum_{S\subseteq N\setminus\{i\}}
\frac{|S|!\,(|N|-|S|-1)!}{|N|!}\,\bigl[v(S\cup\{i\})-v(S)\bigr].
\]
</div>

Here $$v(S)$$ is the alignment gain when only the types in $$S$$ are kept. The weights average over all orders in which the types could be added. With six content types there are $$2^6=64$$ combinations, few enough to test them all.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="shared-content-f1-title shared-content-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="shared-content-f1-title">Decomposing alignment</title>
<desc id="shared-content-f1-desc">Fix the image leads to Remove types of words leads to Measure every combination leads to Share out the credit.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Decomposing alignment</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="84" text-anchor="middle" font-size="15">Fix the image</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Remove types of</text>
<text x="242" y="93" text-anchor="middle" font-size="15">words</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Measure every</text>
<text x="398" y="93" text-anchor="middle" font-size="15">combination</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Share out the</text>
<text x="555" y="93" text-anchor="middle" font-size="15">credit</text></g>
</svg>
<figcaption>The models are never opened or retrained. Only the caption changes.</figcaption>
</figure></div>

## Worked example with two types

Suppose the gain in alignment over a content-free caption is:

- nouns only: $$0.06$$, colours only: $$0.01$$, both: $$0.08$$.

Nouns add $$0.06$$ when they come first and $$0.08-0.01=0.07$$ when they come second. Their average is $$0.065$$. For colours the average of $$0.01$$ and $$0.02$$ is $$0.015$$. The two shares add up to $$0.08$$, so all the credit is distributed. (These numbers are illustrative.)

## Findings

The study uses DINOv2 vision models, trained without text, and Qwen2.5 language models, on rendered scenes and on COCO photographs.

- **Natural images:** object nouns account for 71% of the gain over the caption skeleton.
- **Rendered scenes:** object *size* is the only one of six types that raises alignment.
- **Colour:** a simple classifier reads it well from both models, yet it does not add to their alignment on these scenes. SigLIP, trained on image–text pairs, does use it.
- **Colour in photographs:** the small effect of colour words persists when the photograph is grey. It cannot come from seeing the colour.

## Decodable is not shared

This is the most instructive point. A probe can find colour along some direction of each space. Alignment depends on whether colour shapes the *main* similarities between examples. A property can be present in both models and influence the geometry of neither. The paper supports this with a formal argument based on channel theory, a logic of how one system carries information about another.

## A practical trap: length

In a middle layer of one language model, five dimensions held 91% of the variance, and the largest closely tracked caption length. A study that lengthens captions to add detail may measure length instead. Control caption length, and report the layer.

## Limits worth remembering

Two model families and English captions cannot represent all models. Removing words from natural sentences can leave clues or damage the syntax. The results describe where alignment comes from in these datasets, and the author stresses that the answer depends on the data.

<div class="insight-box"><strong>Key Insight:</strong> Convergence is selective. Models meet in content that both modalities can express and that varies strongly in the data, and not in everything that each of them knows.</div>

## References

1. Kutlu, F. [What Do Converging Representations Share? A Channel-Theoretic Content Decomposition of Cross-Modal Alignment](https://arxiv.org/abs/2612.08354). *arXiv preprint, 2026*.
