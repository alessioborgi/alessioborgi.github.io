---
layout: single
title: 'Platonic Reasoning: Asking Questions About Data With Ten Pairs'
date: 2026-12-28
categories:
- jepa
book: jepa
subsection: multimodal
tags:
- Platonic Reasoning
- multimodal
- JEPA
- alignment
published: true
excerpt: Most scientific data has no captions. Platonic Reasoning trains a text JEPA to resemble a frozen encoder, then connects the two with one linear map fitted on ten pairs.
author_profile: true
read_time: true
is_overview: false
icon: 🔭
read_mins: 3
permalink: /blog/jepa/platonic-reasoning/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Many scientific instruments produce data with almost no matching text. This paper keeps an existing encoder frozen, trains a text-only JEPA whose geometry matches it, and links the two with one linear map. A language model can then answer questions about a simulation from ten labelled pairs. Its best results are on modalities that current vision–language models read poorly.</div>

{% include paper-preview.html paper="arxiv-2611-41696" %}

## A translator with a very small dictionary

**Intuition first.** Two people drew maps of the same city from memory, in different orientations. If the maps have the same shape, matching a few landmarks is enough to rotate one onto the other. You do not need to compare every street.

[Balestriero and LeCun](https://arxiv.org/abs/2611.41696) apply this idea to a frozen encoder of, say, physics simulations and an encoder of text. The hard part is making sure the two maps have the same shape. The method builds on the [Platonic theorem for JEPAs](/blog/representation-learning/platonic-jepa/) covered in the representation learning book.

## The recipe

1. Take a frozen encoder of the source modality, called the **anchor**.
2. Collect unpaired text about that modality.
3. Train a small text JEPA for each of several ways of rewriting text. Keep the one that aligns best with the anchor. This is **Platonic View Search**.
4. Train the winner at scale, then fit one linear map on a few pairs.
5. Retrieve the nearest text descriptions and pass them to a language model as hypotheses.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="platonic-reasoning-f1-title platonic-reasoning-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="platonic-reasoning-f1-title">From a simulation to an answer</title>
<desc id="platonic-reasoning-f1-desc">Frozen anchor leads to Linear map, ten pairs leads to Retrieve similar texts leads to Language model answers.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">From a simulation to an answer</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="84" text-anchor="middle" font-size="15">Frozen anchor</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Linear map, ten</text>
<text x="242" y="93" text-anchor="middle" font-size="15">pairs</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Retrieve</text>
<text x="398" y="93" text-anchor="middle" font-size="15">similar texts</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Language model</text>
<text x="555" y="93" text-anchor="middle" font-size="15">answers</text></g>
</svg>
<figcaption>Only the linear map is fitted on the ten pairs. No network is trained on paired data.</figcaption>
</figure></div>

Views are the pairs of texts that the JEPA learns to treat as equal. They matter because they define what it should ignore. Masking a sentence leaves its wording intact. The best views asked a language model to *imagine the scene* behind a caption and describe it anew.

## A ceiling set by the anchor

Text cannot express everything an image encoder records. Let $$\rho_1\ge\rho_2\ge\dots$$ be the best correlations that any function of the text can reach with the anchor's directions. With $$k$$ text dimensions, alignment is bounded by the mean of the $$k$$ largest:

<div class="formula-box">
\[
\rho=\frac1k\sum_{i\le k}\rho_i .
\]
</div>

The paper proves that no text encoder can exceed this bound and that a JEPA trained with suitable "Platonic" views reaches it.

## Worked example: reading the bound

Suppose the reachable correlations are $$0.9$$, $$0.6$$ and $$0.1$$. Using two dimensions, the ceiling is $$(0.9+0.6)/2=0.75$$. With three it falls to $$1.6/3\approx0.53$$.

The third dimension has not damaged the first two. It is simply something the text barely mentions, such as the exact lighting of a photograph. More training cannot raise this ceiling. A more informative kind of text might.

## Results on physics simulations

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="platonic-reasoning-f2-title platonic-reasoning-f2-desc" viewBox="0 0 640 190" style="width:100%;max-width:640px;height:auto">
<title id="platonic-reasoning-f2-title">Blind open questions with ten pairs</title>
<desc id="platonic-reasoning-f2-desc">Random descriptions: 36.4; Decoder with no input: 51.9; Best fine-tuned VLM: 51.3; Platonic Reasoning: 66.2</desc>
<rect width="640" height="190" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Blind open questions with ten pairs</text>
<text x="235" y="63" text-anchor="end" font-size="14">Random descriptions</text><rect x="245" y="46" width="165" height="24" rx="4" fill="#0f766e"/><text x="417" y="63" font-size="14">36.4</text>
<text x="235" y="97" text-anchor="end" font-size="14">Decoder with no input</text><rect x="245" y="80" width="235" height="24" rx="4" fill="#2563eb"/><text x="487" y="97" font-size="14">51.9</text>
<text x="235" y="131" text-anchor="end" font-size="14">Best fine-tuned VLM</text><rect x="245" y="114" width="232" height="24" rx="4" fill="#7c3aed"/><text x="484" y="131" font-size="14">51.3</text>
<text x="235" y="165" text-anchor="end" font-size="14">Platonic Reasoning</text><rect x="245" y="148" width="300" height="24" rx="4" fill="#b45309"/><text x="552" y="165" font-size="14">66.2</text></g>
</svg>
<figcaption>Judge scores. Methods that use pairs are averaged over three draws. The controls show how much comes from general knowledge.</figcaption>
</figure></div>

The controls deserve attention. A decoder that never sees the input scores 51.9, about the same as the best fine-tuned vision–language model. So part of any score reflects general knowledge about physics. The margin above that level is what the input contributes.

The authors trace most of the gain to **recognising which physical system is shown**. The map barely reads transport coefficients or initial conditions.

This limit is practical. The method can tell a user *which kind of flow* a simulation shows. It should not be trusted to report a measured coefficient.

## "Without training on paired data" needs a footnote

- No *network* is trained on pairs, but the linear map is fitted on ten.
- A few hundred additional held-out pairs choose the views and settings.
- On the simulations, an ordinary sentence encoder with the same map scored slightly higher (69.0). The descriptions there are templated, so the special text JEPA matters mostly for free text.
- For photographs and sounds, models that already read the modality stay ahead.

<div class="insight-box"><strong>Key Insight:</strong> If two representations already have compatible geometry, paired data is only needed to find the map between them. Most of the work moves into choosing views that create that geometry.</div>

## References

1. Balestriero, R., & LeCun, Y. [Platonic Reasoning: Open-World Multimodal Reasoning Without Training on Paired Data](https://arxiv.org/abs/2611.41696). *arXiv preprint, 2026*.
