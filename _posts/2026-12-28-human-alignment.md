---
layout: single
title: Should Machines See the World as We Do?
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: domains
tags:
- human-alignment
- few-shot-learning
- robustness
- cognitive-science
published: true
excerpt: Models that organise images as people do learn well from a few examples. Models that clearly disagree with people can also do well. The middle is the worst.
author_profile: true
read_time: true
is_overview: false
icon: 🧑‍🤝‍🧑
read_mins: 3
permalink: /blog/representation-learning/human-alignment/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Representational alignment asks whether a model judges similarity as people do. A theoretical argument predicts a U-shaped relationship between this alignment and learning from few examples. A study of 491 vision models supports it. High alignment also goes together with robustness, but it is not the only route to good performance.</div>

{% include paper-preview.html paper="arxiv-2301-11990" %}

## The alchemist and the chemist

**Intuition first.** A 16th-century alchemist watches a modern chemist perform an experiment. Both see the same liquids. The chemist sees acids and bases, the alchemist sees spirits and essences. One demonstration teaches the alchemist very little, because their categories do not match.

This is the opening image of [Sucholutsky and Griffiths](https://arxiv.org/abs/2301.11990). Learning from a teacher's examples depends on seeing the world in a compatible way.

## Measuring agreement with triplets

Ask both a person and a model: *is A closer to B or to C?* For $$n$$ objects there are $$n(n-1)(n-2)/2$$ such questions. Alignment is the share of equal answers.

With four objects there are $$4\cdot3\cdot2/2=12$$ questions. If the model agrees on 9, its alignment is $$9/12=0.75$$. Coordinates, dimensions and architectures do not matter.

## Where the U-shape comes from

Suppose a teacher locates a new object for a student by answering triplet questions. If the two disagree on a fraction $$\epsilon$$ of triplets, each answer carries this much information:

<div class="formula-box">
\[
I(\epsilon)=1+\epsilon\log_2\epsilon+(1-\epsilon)\log_2(1-\epsilon)\ \text{bits}.
\]
</div>

| Disagreement $$\epsilon$$ | Useful information per answer |
|---:|---:|
| 0% | 1 bit |
| 10% | 0.53 bits |
| 50% | 0 bits |
| 90% | 0.53 bits |
| 100% | 1 bit |

A friend who is *always* wrong is as useful as one who is always right: just do the opposite. A friend who is right half of the time is useless, since their answer is a coin toss. The number of examples needed is therefore highest in the middle.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="human-alignment-f1-title human-alignment-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="human-alignment-f1-title">From theory to test</title>
<desc id="human-alignment-f1-desc">Human similarity judgments leads to Alignment of 491 models leads to Few-shot and robustness tests leads to Look for a U-shape.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">From theory to test</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="66" text-anchor="middle" font-size="15">Human</text>
<text x="85" y="84" text-anchor="middle" font-size="15">similarity</text>
<text x="85" y="102" text-anchor="middle" font-size="15">judgments</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Alignment of</text>
<text x="242" y="93" text-anchor="middle" font-size="15">491 models</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="66" text-anchor="middle" font-size="15">Few-shot and</text>
<text x="398" y="84" text-anchor="middle" font-size="15">robustness</text>
<text x="398" y="102" text-anchor="middle" font-size="15">tests</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Look for a</text>
<text x="555" y="93" text-anchor="middle" font-size="15">U-shape</text></g>
</svg>
<figcaption>The study relates existing models to human judgments. It did not train models to be more or less aligned.</figcaption>
</figure></div>

## What the models show

The comparison uses over 425,000 judgments from about 1,200 people.

- **Few-shot learning:** models with high *or* low alignment do better than those in the middle, also after accounting for their original accuracy.
- **Robustness:** highly aligned models cope better with unusual images and with changes of domain.
- **Overall:** the most aligned models performed best in every experiment.

## Interpreting the low end

The theory explains why systematic disagreement could be informative. It does not prove that real low-alignment models exploit it. They may simply have found other good features. The authors' conclusion is careful: human alignment is often sufficient for these benefits, but not necessary.

## Limits worth remembering

- The relationship is correlational across existing models.
- The benefit was strongest when alignment was measured on images similar to those of the task.
- Judgments averaged over many people may represent nobody in particular.
- For protein folding or drug design, human intuition may be the wrong target. There the goal should be agreement with physical laws.

<div class="insight-box"><strong>Key Insight:</strong> Seeing the world as people do is a good way to learn from people, although it is not the only way to learn well. Partial agreement can be less useful than either extreme.</div>

## References

1. Sucholutsky, I., & Griffiths, T. L. [Alignment with human representations supports robust few-shot learning](https://arxiv.org/abs/2301.11990). *NeurIPS 2023*.
