---
layout: single
title: 'Lossy Observations: One Caption Is a Noisy Measurement'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: platonic
tags:
- measurement-error
- reliability
- CKA
- Platonic Representation Hypothesis
published: true
excerpt: A caption mentions only part of a scene. Using several captions per image, this paper separates true alignment from the noise of a single description.
author_profile: true
read_time: true
is_overview: false
icon: 🌫️
read_mins: 3
permalink: /blog/representation-learning/lossy-observations/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Alignment is usually measured with one caption per image, although each caption leaves out most of the scene. This paper treats captions as repeated noisy measurements. It splits measured CKA into the alignment of the underlying scenes and a reliability factor for each modality. Correcting for reliability changes which language model appears best aligned.</div>

{% include paper-preview.html paper="arxiv-2611-37526" %}

## Weighing a moving cat

**Intuition first.** You want to weigh a cat that will not sit still. One reading may be off by half a kilo. Ten readings, averaged, are much better. You would not conclude from one reading that the scale and the cat disagree.

One caption is one reading. "A man is playing a guitar" and "A band playing at a concert" may describe the same clip. [Kutlu](https://arxiv.org/abs/2611.37526) asks how much of the apparent gap between vision and language is this kind of noise.

## Splitting the score

Write each representation as a scene part, common to all captions, plus a part specific to one caption. Let $$B$$ and $$W$$ be their covariances. When $$r$$ observations are averaged, linear [CKA](/blog/representation-learning/cka/) factorises:

<div class="formula-box">
\[
\operatorname{CKA}_{\text{measured}}=\operatorname{CKA}^{*}\,A_x(r_x)\,A_y(r_y),
\qquad
A(r)=\frac{\|B\|_F}{\|B+W/r\|_F}.
\]
</div>

$$\operatorname{CKA}^*$$ compares the scenes themselves. The factors $$A$$ lie between 0 and 1 and approach 1 as more observations are averaged. If $$\operatorname{CKA}^*=0.6$$ and the reliabilities are $$0.9$$ and $$0.5$$, the measured score is only $$0.27$$. (These numbers are illustrative.)

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="lossy-observations-f1-title lossy-observations-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="lossy-observations-f1-title">Two captions are enough to start</title>
<desc id="lossy-observations-f1-desc">Several captions per scene leads to Separate shared from specific leads to Estimate reliability leads to Corrected alignment.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Two captions are enough to start</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="66" text-anchor="middle" font-size="15">Several</text>
<text x="85" y="84" text-anchor="middle" font-size="15">captions per</text>
<text x="85" y="102" text-anchor="middle" font-size="15">scene</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Separate shared</text>
<text x="242" y="93" text-anchor="middle" font-size="15">from specific</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Estimate</text>
<text x="398" y="93" text-anchor="middle" font-size="15">reliability</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Corrected</text>
<text x="555" y="93" text-anchor="middle" font-size="15">alignment</text></g>
</svg>
<figcaption>With at least two observations per scene, the shared part and the caption-specific part can be estimated separately.</figcaption>
</figure></div>

## Worked example

Let the scene vary in one direction and caption noise in two:

$$B=\begin{pmatrix}1&0\\0&0\end{pmatrix}$$ and $$W=\begin{pmatrix}1&0\\0&1\end{pmatrix}$$.

- One caption: $$A(1)=1/\sqrt{2^2+1^2}\approx0.45$$. More than half of the alignment is hidden.
- Four captions: $$A(4)=1/\sqrt{1.25^2+0.25^2}\approx0.78$$.

The classical Spearman–Brown formula, which knows only the value 0.45, would predict 0.76. It falls short because the noise has a different shape from the signal. The paper proves that this error always goes in the same direction.

## Does the prediction hold?

On 5,000 video clips, a prediction from two captions matched the alignment measured with 6, 12 and 18 averaged captions within an average error of 0.004. The classical formula was about 0.01 too low. The analysis plan was fixed before the main experiments.

The single-caption reliability of the 16 language models ranged from 0.20 to 0.58 on these videos. With such different reliabilities, raw rankings are fragile. A small sentence encoder with 22 million parameters beat every 7-billion-parameter model on raw scores. After correction, it fell behind the Pythia family on this dataset.

## What the correction cannot do

- It recovers the alignment with the *average caption* that annotators would write. Details that nobody mentions remain invisible.
- Findings about model families differ between the two datasets.
- The method is developed for linear CKA. Neighbour-based scores would need their own theory.
- Pre-registration was recorded locally, without an independent timestamp, as the author states.

The practical advice is simple: collect at least two captions per image, and report the reliability next to the score. The correction does not settle whether representations converge. It makes the comparison fairer, which has to come first.

<div class="insight-box"><strong>Key Insight:</strong> Low alignment can mean that two models differ, or that one description says too little. Repeated descriptions of the same scene tell the two apart.</div>

## References

1. Kutlu, F. [Platonic Representations under Lossy Observations: Reliability-Corrected Estimation of Cross-Modal Alignment](https://arxiv.org/abs/2611.37526). *arXiv preprint, 2026*.
