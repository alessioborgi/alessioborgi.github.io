---
layout: single
title: 'Feature Suppression in JEPA: Recovering What Prediction Ignores'
date: 2026-12-28
categories:
- jepa
book: jepa
subsection: theory
tags:
- feature-suppression
- JEPA
- video
- representation-learning
published: true
excerpt: A JEPA can avoid collapse and still ignore a robot's gripper. Two auxiliary classification tasks encourage the encoder to keep slow, subtle or hard-to-predict features.
author_profile: true
read_time: true
is_overview: false
icon: 🔦
read_mins: 3
permalink: /blog/jepa/feature-suppression/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Low latent prediction error does not mean that the useful information was kept. This paper adds two self-supervised tasks. Temporal discrimination asks whether two frames are neighbours, and CARE asks whether a prediction was easy or hard. On robot video, they cut the error of decoding the gripper state by 45% relative to MotionJEPA with an MLP probe.</div>

{% include paper-preview.html paper="arxiv-2612-16728" %}

## A quieter failure than collapse

**Intuition first.** You ask a student to predict the next frame of a kitchen video. They answer, correctly, that the kitchen will look the same. Their prediction error is tiny, and they never noticed that the robot opened its gripper.

This is **feature suppression**. The representation varies between inputs, so it has not collapsed, but easy features crowd out useful ones. [Kappiyath, Zhu and Yin](https://arxiv.org/abs/2612.16728) add small auxiliary tasks whose labels come for free.

## Temporal discrimination: are these frames neighbours?

For a frame $$x_t$$, form an adjacent pair $$(x_t,x_{t+1})$$ and a distant pair $$(x_t,x_s)$$ with $$\vert s-t\vert \ge G$$. A classifier sees the two embeddings and predicts which kind of pair it received.

Both pairs come from the **same video**. If distant pairs came from another video, the classifier could rely on the background, which is the shortcut the method wants to remove. If all frames of a video had the same embedding, the two kinds of pair would be indistinguishable. The encoder therefore gains from representing change.

For example, with $$G=10$$, frames 40 and 41 form an adjacent pair and frames 40 and 55 a distant one. In a kitchen where only the gripper moves, the gripper is the best available clue. (The value of $$G$$ is illustrative.)

## CARE: was this prediction hard?

Unordered images have no time axis. CARE (Corrective Attribute Recovery via Error) uses the model's own alignment errors instead. Errors are thresholded into *low* and *high*, and a classifier predicts the label from the latent prediction.

The idea rests on an assumption: errors carry information about features that are only weakly encoded. The authors test it with I-JEPA on Colored MNIST. Colour is easy to decode (96%) and digit identity is not (60%). The error correlates with digit directions at 0.387 on average, but with colour directions at only 0.051.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="feature-suppression-f1-title feature-suppression-f1-desc" viewBox="0 0 640 222" style="width:100%;max-width:640px;height:auto">
<title id="feature-suppression-f1-title">Two free sources of supervision</title>
<desc id="feature-suppression-f1-desc">Two frames, one video leads to Adjacent or distant? leads to Keep what changes. Alignment error leads to Easy or hard? leads to Keep weak features.</desc>
<rect width="640" height="222" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Two free sources of supervision</text>
<rect x="20" y="44" width="183" height="70" rx="8" fill="#ccfbf1"/>
<text x="111" y="84" text-anchor="middle" font-size="15">Two frames, one video</text>
<path d="M206 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="229" y="44" width="183" height="70" rx="8" fill="#dbeafe"/>
<text x="320" y="84" text-anchor="middle" font-size="15">Adjacent or distant?</text>
<path d="M414 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="437" y="44" width="183" height="70" rx="8" fill="#ede9fe"/>
<text x="529" y="84" text-anchor="middle" font-size="15">Keep what changes</text>
<rect x="20" y="132" width="183" height="70" rx="8" fill="#ccfbf1"/>
<text x="111" y="172" text-anchor="middle" font-size="15">Alignment error</text>
<path d="M206 167 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="229" y="132" width="183" height="70" rx="8" fill="#dbeafe"/>
<text x="320" y="172" text-anchor="middle" font-size="15">Easy or hard?</text>
<path d="M414 167 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="437" y="132" width="183" height="70" rx="8" fill="#ede9fe"/>
<text x="529" y="172" text-anchor="middle" font-size="15">Keep weak features</text></g>
</svg>
<figcaption>Both classifiers are used only in training. Their gradients update the shared encoder alongside the original JEPA loss.</figcaption>
</figure></div>

## Results on robot video

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="feature-suppression-f2-title feature-suppression-f2-desc" viewBox="0 0 640 156" style="width:100%;max-width:640px;height:auto">
<title id="feature-suppression-f2-title">Decoding error for gripper state, MLP probe</title>
<desc id="feature-suppression-f2-desc">LeWM: 0.871; MotionJEPA: 0.764; LeWM + TD + CARE: 0.422</desc>
<rect width="640" height="156" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Decoding error for gripper state, MLP probe</text>
<text x="235" y="63" text-anchor="end" font-size="14">LeWM</text><rect x="245" y="46" width="300" height="24" rx="4" fill="#0f766e"/><text x="552" y="63" font-size="14">0.871</text>
<text x="235" y="97" text-anchor="end" font-size="14">MotionJEPA</text><rect x="245" y="80" width="263" height="24" rx="4" fill="#2563eb"/><text x="515" y="97" font-size="14">0.764</text>
<text x="235" y="131" text-anchor="end" font-size="14">LeWM + TD + CARE</text><rect x="245" y="114" width="145" height="24" rx="4" fill="#7c3aed"/><text x="397" y="131" font-size="14">0.422</text></g>
</svg>
<figcaption>Normalised mean squared error on BridgeData V2; lower is better. Values from Table 1 of the paper.</figcaption>
</figure></div>

The gripper explains why this works. Opening or closing takes about five frames and changes few pixels. MotionJEPA learns from differences between consecutive images, which are weak here. Temporal discrimination uses frame indices, so its signal does not depend on how many pixels changed.

## Worked example: reading the improvement

Relative to MotionJEPA, the gripper error falls by

<div class="formula-box">
\[
\frac{0.764-0.422}{0.764}\approx 0.448,
\]
</div>

or about 45%. Averaged over position, orientation and gripper, it falls from $$0.354$$ to $$0.292$$, which is about 18%. With a *linear* probe the average improves by only 4%, and orientation gets slightly worse ($$0.786$$ to $$0.820$$).

A linear probe can only read information that lies along a direction of the feature space. An MLP probe, a small network, can also decode information that is stored in a more tangled form. The two results therefore answer different questions. The method helps most where the baseline was weakest, and part of the recovered information is not linearly accessible.

## Limits worth remembering

- CARE's incentive is conditional. Difficulty can also be predicted from noise or from features the model already has.
- In the ablation, adding CARE to temporal discrimination improves position decoding but slightly worsens the gripper.
- Probes show that information is present. They do not show that a controller would use it well.
- The work is a recent preprint, and the ablations use a single training seed.

<div class="insight-box"><strong>Key Insight:</strong> "Not collapsed" is a low bar. Check each factor your task needs with its own probe, because a good average can hide a feature that the encoder dropped.</div>

## References

1. Kappiyath, A., Zhu, X., & Yin, L. [Mitigating Feature Suppression in JEPA through Temporal Discrimination and Difficulty Prediction](https://arxiv.org/abs/2612.16728). *arXiv preprint, 2026*.
