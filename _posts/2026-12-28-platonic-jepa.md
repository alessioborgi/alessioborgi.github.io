---
layout: single
title: 'Platonic JEPAs: When Convergence Becomes a Theorem'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: alignment
tags:
- JEPA
- Platonic Representation Hypothesis
- theory
- positive-pairs
published: true
excerpt: Two separately trained JEPAs learn the same representation up to a rotation if their positive pairs show the same scenes. The choice of views matters more than scale.
author_profile: true
read_time: true
is_overview: false
icon: 📜
read_mins: 3
permalink: /blog/representation-learning/platonic-jepa/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> The Platonic hypothesis is an observation. This paper gives conditions under which convergence can be proved for JEPAs. Positive pairs must be two observations of one scene, such as two captions of one photograph, rather than two damaged copies of one caption. A 109-million-parameter text model trained this way aligns with DINOv2 better than a 72-billion-parameter language model.</div>

{% include paper-preview.html paper="arxiv-2610-39302" %}

## What do you call "the same"?

**Intuition first.** Show a child two photographs of the same dog and say "same". The child learns about dogs. Show one photograph and a torn copy of it, and the child learns how photographs look when torn.

A [JEPA](/blog/jepa/overview/) learns from such "same" pairs, called positive pairs or views. [Balestriero and LeCun](https://arxiv.org/abs/2610.39302) show that this choice decides whether models of different modalities can agree.

- **Good views:** two observations of one scene, such as two captions by different people.
- **Bad views:** two corruptions of one observation, such as a sentence with different words masked.

## The theorem in words

Assume that images and texts are one-to-one renderings of the same finite set of world states. Assume that the positive pairs of both modalities connect the same states with the same probabilities, and that the best solution is unique up to rotation. Then the optimal encoders $$f_m$$, trained separately, satisfy

<div class="formula-box">
\[
f_m^\star(\text{rendering of }z)=Q_m\,h^\star(z),\qquad Q_m^\top Q_m=I .
\]
</div>

There is one embedding $$h^\star$$ of the world, and each modality learns a rotated copy.

The proof idea is short. A one-to-one rendering only renames the inputs, so both modalities solve the same optimisation problem with different names. The same problem has the same solution, except for the rotation that the loss cannot detect.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="platonic-jepa-f1-title platonic-jepa-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="platonic-jepa-f1-title">Good views remove the modality</title>
<desc id="platonic-jepa-f1-desc">One scene leads to Two independent observations leads to Match their embeddings leads to Keep what is shared.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Good views remove the modality</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="84" text-anchor="middle" font-size="15">One scene</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Two independent</text>
<text x="242" y="93" text-anchor="middle" font-size="15">observations</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Match their</text>
<text x="398" y="93" text-anchor="middle" font-size="15">embeddings</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Keep what is</text>
<text x="555" y="93" text-anchor="middle" font-size="15">shared</text></g>
</svg>
<figcaption>What remains constant across two captions by different people is the scene. What remains across two masked copies includes the wording.</figcaption>
</figure></div>

## Why language models align only partly

The paper shows that next-token prediction can be written as a JEPA whose positive pair is a text and its continuation. Both come from one document and share its style and wording. By the definition above, these are bad views. The encoder spends some of its dimensions on properties of the text, and no rotation can align those with images.

## Worked example: the sample budget

On the same corpus of web image texts, two ways of training reach similar alignment with DINOv2, a vision model that never saw text:

- good views, 21.6 million samples: 0.109
- next-token prediction, 900 million samples: 0.111

The ratio is $$900/21.6\approx42$$. Counted in text tokens it is about 14, because good-view samples are longer. Both numbers appear in the paper, and the second is the fairer measure of reading effort.

## Results

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="platonic-jepa-f2-title platonic-jepa-f2-desc" viewBox="0 0 640 190" style="width:100%;max-width:640px;height:auto">
<title id="platonic-jepa-f2-title">Alignment with DINOv2 on 1,024 Wikipedia pairs</title>
<desc id="platonic-jepa-f2-desc">Next-token, same corpus: 0.111; CLIP text encoder: 0.124; Qwen2.5-72B: 0.154; Good-view text JEPA: 0.184</desc>
<rect width="640" height="190" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Alignment with DINOv2 on 1,024 Wikipedia pairs</text>
<text x="235" y="63" text-anchor="end" font-size="14">Next-token, same corpus</text><rect x="245" y="46" width="181" height="24" rx="4" fill="#0f766e"/><text x="433" y="63" font-size="14">0.111</text>
<text x="235" y="97" text-anchor="end" font-size="14">CLIP text encoder</text><rect x="245" y="80" width="202" height="24" rx="4" fill="#2563eb"/><text x="454" y="97" font-size="14">0.124</text>
<text x="235" y="131" text-anchor="end" font-size="14">Qwen2.5-72B</text><rect x="245" y="114" width="251" height="24" rx="4" fill="#7c3aed"/><text x="503" y="131" font-size="14">0.154</text>
<text x="235" y="165" text-anchor="end" font-size="14">Good-view text JEPA</text><rect x="245" y="148" width="300" height="24" rx="4" fill="#b45309"/><text x="552" y="165" font-size="14">0.184</text></g>
</svg>
<figcaption>Overlap of 10 nearest neighbours. The JEPA has 109 million parameters. Values reported in the paper.</figcaption>
</figure></div>

After fitting one rotation-like map on pairs, separately trained models can also be connected into an image captioner.

## Where do the good views come from?

This is the main caveat, and the authors state it openly. Someone must know which texts describe the same scene. In the large-scale runs, two of the three texts for each image were written by an image captioning model. Its knowledge came from paired data. Without those captions, alignment was 0.060 instead of 0.107 in a matched comparison.

The theorem also describes an ideal world: a finite set of states, no information lost, and perfect optimisation. The experiments do not satisfy its assumptions exactly. "Proved" applies to the idealised setting, while the experiments show that its advice is useful beyond it.

[Platonic Reasoning](/blog/jepa/platonic-reasoning/) uses the same principle to answer questions about scientific data.

<div class="insight-box"><strong>Key Insight:</strong> Models converge when their training pairs vary everything except the scene. Choosing better pairs can achieve what is otherwise bought with scale.</div>

## References

1. Balestriero, R., & LeCun, Y. [Proving and Improving the Platonic Representation Hypothesis with JEPAs](https://arxiv.org/abs/2610.39302). *arXiv preprint, 2026*.
