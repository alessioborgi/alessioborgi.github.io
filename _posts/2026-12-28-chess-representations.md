---
layout: single
title: All Strong Chess AIs Are Alike
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: domains
tags:
- chess
- Platonic Representation Hypothesis
- model-stitching
- interpretability
published: true
excerpt: Chess engines trained on human games, self-play or a stronger engine still build similar internal boards. Even halves of different networks can play together.
author_profile: true
read_time: true
is_overview: false
icon: ♟️
read_mins: 3
permalink: /blog/representation-learning/chess-representations/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Chess offers something that images and text lack, a precise measure of ability. The authors compare seven networks with different data, objectives and architectures. Their middle layers share neighbours, their halves can be joined by a linear map, and similar attention heads appear. Networks trained on self-play converge with each other and later drift from a human-imitating one.</div>

{% include paper-preview.html paper="arxiv-2612-09309" %}

## A small world with a correct answer

**Intuition first.** To test whether good cooks end up with the same recipes, you would like a dish that can be scored objectively. For intelligence, chess is close to such a dish. Every position has a true value, and strong engines can estimate it.

[Litman and Sejnowski](https://arxiv.org/abs/2612.09309) use this to test the [Platonic Representation Hypothesis](/blog/representation-learning/platonic-representation-hypothesis/) in a controlled setting. Their networks imitate human games, learn from self-play, or copy a strong engine. Some are transformers over squares, one is convolutional, and one reads the position as text.

## A failed prediction came first

The authors expected that networks trained on game outcomes would recognise tempting mistakes better than networks that imitate people. This was wrong. How clearly a blunder can be read from the activations followed **playing strength**, not the type of training. The surprise led to the main question: do all strong networks see the same board?

## Four tests

1. **Shared neighbours.** In middle layers, two networks tend to consider the same positions similar.
2. **Stitching.** The first layers of one network are joined to the last layers of another by one linear map. If the hybrid plays well, the second network can read what the first one wrote.
3. **Matching parts.** Similar attention heads, for example for queen lines, appear in networks trained separately.
4. **Training over time.** Two self-play networks of different architecture become more similar as they train.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="chess-representations-f1-title chess-representations-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="chess-representations-f1-title">A stitched chess player</title>
<desc id="chess-representations-f1-desc">Chess position leads to First half of network one leads to Learned linear map leads to Second half of network two.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">A stitched chess player</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="84" text-anchor="middle" font-size="15">Chess position</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">First half of</text>
<text x="242" y="93" text-anchor="middle" font-size="15">network one</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Learned linear</text>
<text x="398" y="93" text-anchor="middle" font-size="15">map</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Second half of</text>
<text x="555" y="93" text-anchor="middle" font-size="15">network two</text></g>
</svg>
<figcaption>The comparison with the raw board shows whether the first half contributed anything useful.</figcaption>
</figure></div>

## Worked example: how good are the hybrids?

Strength is measured in points lost per move, where one point is roughly a pawn. The typical hybrid loses only $$0.05$$ points per move more than the weaker of its parents. Feeding the raw board into the late layers costs at least $$0.84$$ more.

Over 30 moves this would be roughly $$30\times0.05=1.5$$ points against $$30\times0.84\approx25$$. The multiplication is only illustrative, since losses in a real game are not independent. It shows that the first half delivers something the second half can truly use.

This is [model stitching](/blog/representation-learning/model-stitching/) with an unusually meaningful unit.

## Convergence towards what?

The most interesting result is a divergence. At similar strength, a self-play network and the human-imitating Maia are well aligned, with a neighbour-based score of $$0.64$$. As the self-play network becomes superhuman, the score falls to $$0.48$$, while its similarity to another self-play network rises from $$0.42$$ to $$0.53$$.

The authors suggest that each model converges to the process that generated its data. For self-play that is the game. For Maia it is *people playing* the game, including their habits and errors. This refines the Platonic picture: models trained on human data may converge on a human view of the world.

## Limits worth remembering

- All networks read the same board, which creates similarity on its own. The raw board is included as a baseline for this reason.
- Seven networks are a small sample, and strength, size and data are partly mixed.
- Chess has fixed rules and full information. Agreement there does not guarantee it for language.
- The link to human brains is a proposal supported by other studies, and was not tested here.

<div class="insight-box"><strong>Key Insight:</strong> When a task has strong objective structure, very different training routes can lead to compatible representations. They converge on what generated the data, which may be the game or its players.</div>

## References

1. Litman, D., & Sejnowski, T. J. [All Strong Chess AIs Are Alike: Evidence for the Platonic Representation Hypothesis](https://arxiv.org/abs/2612.09309). *arXiv preprint, 2026*.
