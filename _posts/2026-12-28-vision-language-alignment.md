---
layout: single
title: 'Seeing Through Words: What Do Vision and Language Models Share?'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: platonic
tags:
- vision-language
- alignment
- semantics
- linear-predictivity
published: true
excerpt: Vision and language models agree most in their middle and late layers. The agreement survives a change of colour or style and falls when the meaning changes.
author_profile: true
read_time: true
is_overview: false
icon: 🖼️
read_mins: 3
permalink: /blog/representation-learning/vision-language-alignment/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> This study asks where the agreement between separately trained vision and language models comes from. It peaks in middle-to-late layers, falls when meaning is altered, and follows human preferences between images. Averaging several captions of one image strengthens it, which suggests that a shared core sits beneath the wording.</div>

{% include paper-preview.html paper="paper-vision-language-alignment" %}

## Which part of the message is shared?

**Intuition first.** Describe a photograph to a friend over the phone. They will not know the exact shade of the sky, but they will know that a dog is chasing a ball. Some of the image crosses into language and some does not.

[He, Trott and Khosla](https://aclanthology.org/2025.emnlp-main.1806/) study what crosses between DINOv2, a family of vision models trained without text, and language models such as BLOOM and OpenLLaMA. The models were never trained together.

## Measuring by prediction

They fit a regularised linear map from one representation to the other and test it on held-out examples:

<div class="formula-box">
\[
W=\arg\min_{W}\|XW-Y\|_2^2+\lambda\|W\|_F^2 .
\]
</div>

The score is the average correlation between predicted and actual activations. The penalty $$\lambda$$ keeps the map from memorising the training pairs. The score has a direction: predicting vision from language can succeed more easily than the reverse. This differs from [CKA](/blog/representation-learning/cka/), which is symmetric. The authors repeat their core analyses with CKA as a check.

## Four findings

1. **Depth.** Early layers predict the other modality poorly. Alignment grows towards the middle and late layers.
2. **Meaning.** Changing only the appearance of an image has little effect. Removing objects or scrambling the word order lowers alignment strongly.
3. **Preference.** When people choose between two generated images for a prompt, the preferred image tends to align better with the text.
4. **Averaging.** Combining several captions of one image, or several images for one caption, increases alignment.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="vision-language-alignment-f1-title vision-language-alignment-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="vision-language-alignment-f1-title">A test for meaning</title>
<desc id="vision-language-alignment-f1-desc">Take an aligned pair leads to Edit style or edit content leads to Measure alignment again leads to Content edits hurt most.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">A test for meaning</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Take an aligned</text>
<text x="85" y="93" text-anchor="middle" font-size="15">pair</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Edit style or</text>
<text x="242" y="93" text-anchor="middle" font-size="15">edit content</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Measure</text>
<text x="398" y="93" text-anchor="middle" font-size="15">alignment again</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Content edits</text>
<text x="555" y="93" text-anchor="middle" font-size="15">hurt most</text></g>
</svg>
<figcaption>If alignment were driven by low-level regularities, both kinds of edit would have a similar effect.</figcaption>
</figure></div>

## Worked example: why averaging helps

Suppose a caption embedding is a shared scene signal plus a quirk of that caption. Let both have variance 1. The correlation between one caption and the scene is

<div class="formula-box">
\[
\frac{1}{\sqrt{1+1}}\approx0.71 .
\]
</div>

Average five captions with independent quirks. The signal stays and the variance of the quirks falls to $$1/5$$, so the correlation becomes $$1/\sqrt{1.2}\approx0.91$$.

One might have expected averaging to blur the details. Here it removes what is specific to a phrase. This simple model is my illustration. A later paper on [lossy observations](/blog/representation-learning/lossy-observations/) develops the idea into a full measurement method.

## Limits worth remembering

- Linear prediction is one view of similarity. The authors suggest testing stricter alignments and neighbourhood measures.
- Some images come from a diffusion model and may not match their text perfectly.
- The study does not identify which features carry the alignment. A later [decomposition by content](/blog/representation-learning/shared-content/) points to object nouns.
- Similarity is descriptive. It does not prove that the two models process meaning in the same way.

<div class="insight-box"><strong>Key Insight:</strong> Agreement between modalities appears after the early, sensory layers and depends on content. It is stronger for a scene than for any one way of describing it.</div>

## References

1. He, Z. W., Trott, S., & Khosla, M. [Seeing Through Words, Speaking Through Pixels: Deep Representational Alignment Between Vision and Language Models](https://aclanthology.org/2025.emnlp-main.1806/). *EMNLP 2025*.
