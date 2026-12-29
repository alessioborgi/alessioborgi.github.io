---
layout: single
title: Shared Structure Does Not Prove a Platonic World
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: domains
tags:
- philosophy
- symbol-grounding
- semantics
- Platonic Representation Hypothesis
published: true
excerpt: Text, images, sounds and brain signals can share a geometry. What does that tell us about meaning, and does it reveal reality itself? A philosophical reading.
author_profile: true
read_time: true
is_overview: false
icon: 🌍
read_mins: 3
permalink: /blog/representation-learning/representational-alignment-hypothesis/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> This paper reviews evidence that separately trained representations of text, images, sound and brain activity share relational structure. It accepts the pattern and questions a popular interpretation. Shared structure may come from human bodies, human culture and life on Earth. It does not have to be a direct view of fundamental reality.</div>

{% include paper-preview.html paper="arxiv-2602-16584" %}

## A pattern and its explanation

**Intuition first.** Travellers from many countries draw similar maps of a coast. You could conclude that they captured the coast as it is. But if all of them sailed on the same ship along the same route, the similarity has another explanation.

[Ramidi and Scharp](https://arxiv.org/abs/2602.16584) separate these two steps. Their **Representational Alignment Hypothesis** states that independent representations share an underlying geometry. Why they do so is a further question.

## Two kinds of evidence

- **Comparing internal structure.** For each modality, compute how similar items are to one another, then compare the patterns. No mapping is learned.
- **Learning a simple map.** If a linear map or a rotation connects two spaces well, their organisation was already similar.

The review covers language, vision, sound and recordings of brain activity.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="representational-alignment-hypothesis-f1-title representational-alignment-hypothesis-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="representational-alignment-hypothesis-f1-title">From observation to interpretation</title>
<desc id="representational-alignment-hypothesis-f1-desc">Separate representations leads to Similar relations leads to Common cause? leads to Claim about reality.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">From observation to interpretation</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Separate</text>
<text x="85" y="93" text-anchor="middle" font-size="15">representations</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Similar</text>
<text x="242" y="93" text-anchor="middle" font-size="15">relations</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="84" text-anchor="middle" font-size="15">Common cause?</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Claim about</text>
<text x="555" y="93" text-anchor="middle" font-size="15">reality</text></g>
</svg>
<figcaption>The paper supports the first steps and argues that the last one does not follow automatically.</figcaption>
</figure></div>

## Worked example: comparing relations

Take three concepts: cat, dog and truck. A text model and an image model give these similarities.

| Pair | Text | Image |
|---|---:|---:|
| cat–dog | 0.9 | 0.8 |
| cat–truck | 0.2 | 0.1 |
| dog–truck | 0.3 | 0.4 |

The numbers differ, but the order is the same: cat–dog first, dog–truck second, cat–truck last. The rank correlation

<div class="formula-box">
\[
\rho=1-\frac{6\sum_i d_i^2}{n(n^2-1)}
\]
</div>

equals $$1$$, because all rank differences $$d_i$$ are zero. This is the principle of representational similarity analysis. Three pairs are of course far too few for a real conclusion: by chance alone, one of the six possible orders matches perfectly.

## What does it mean for a symbol to mean something?

The **symbol grounding problem** asks how symbols acquire meaning. Bender and Koller imagined an octopus that intercepts messages between two people. It learns to continue their conversations and has never seen what they talk about. Does it understand?

If text alone leads to relations that match those of vision, the octopus has more to work with than one might think: the *structure* of the world as reflected in language. Whether structure is sufficient for meaning remains disputed. The authors connect the finding to theories in which relations play a central role in meaning.

## Three alternative explanations

1. **Methods.** Similar training algorithms and preprocessing may produce similar geometry.
2. **Brains.** Texts, photographs and sound recordings are selected by people. They pass through human attention and interests.
3. **Earth.** All data comes from one planet with its light, gravity and living beings. An intelligence from a very different environment might organise meaning in another way.

Consider colour. Text and photographs may agree that orange lies between red and yellow. This reflects light, but also the three types of cone cells in human eyes, for which cameras and words were made.

None of these explanations excludes a role for the real world. They show that alignment alone cannot decide between "this is reality" and "this is reality as experienced here by us".

## How could we find out?

The authors suggest artificial worlds with known hidden structure, comparisons across cultures and species, and methods that show *which* properties drive the alignment. One study in this book takes a step in the last direction by [decomposing alignment into content](/blog/representation-learning/shared-content/).

## Limits worth remembering

This is a review and a philosophical argument, without new experiments. The studies it collects use different measures, so their scores cannot simply be added up. Its value lies in making the inference explicit.

<div class="insight-box"><strong>Key Insight:</strong> Agreement between representations is evidence of a common cause. Whether that cause is reality, our biology, our culture or our methods has to be tested separately.</div>

## References

1. Ramidi, A., & Scharp, K. [The Representational Alignment Hypothesis: Evidence for and Consequences of Invariant Semantic Structure Across Embedding Modalities](https://arxiv.org/abs/2602.16584). *arXiv preprint, 2026*.
