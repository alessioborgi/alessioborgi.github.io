---
layout: single
title: 'In-Context Operator Networks: A Guide to the ICON Family'
date: '2026-11-29'
categories:
- icon
book: icon
subsection: foundations
tags:
- operator-learning
- in-context-learning
published: true
excerpt: 'From function-to-function maps to numerical prompts: a reading path through ICON, ICON-LM, VICON, GICON, CHOP, UNICON, and control applications.'
author_profile: true
read_time: true
icon: 🧮
read_mins: 5
permalink: /blog/icon/overview/
toc: true
toc_label: Contents
is_overview: true
---

<div class="tldr-box"><strong>The central idea:</strong> show a model several input–output functions from one system, then ask it to predict the output for a new input. The examples specify the task; the network weights stay fixed during that prediction.</div>

{% include paper-preview.html paper="arxiv-2304-07993v3" %}

## From functions to operators

A function maps an input to a value: $$u(x)$$ might give temperature at position $$x$$. An **operator** maps an entire function to another function. A heat-evolution operator takes an initial temperature profile and returns the profile after a specified duration:

$$
\mathcal{G}_{\kappa,\tau}:u_0(\cdot)\mapsto u(\tau,\cdot).
$$

Changing the initial temperature changes the input. Changing diffusivity $$\kappa$$ or the prediction interval $$\tau$$ changes the operator. This distinction is the starting point for reading every paper in this book.

An in-context model receives a prompt

$$
\mathcal{D}_{\mathcal{G}}=\{(u_i,v_i):v_i=\mathcal{G}(u_i)\}_{i=1}^{m}
$$

and a query $$u_*$$. Its output is $$\widehat v_*=F_\theta(\mathcal{D}_{\mathcal{G}},u_*)$$. Learning at deployment means changing the **activations through the context**, while $$\theta$$ remains fixed. This is the formulation introduced by [Yang, Liu, Meng, and Osher in ICON (PNAS, 2023)](https://doi.org/10.1073/pnas.2310142120).

<div class="blog-figure">
<figure>
<svg viewBox="0 0 720 180" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="icon-flow-title icon-flow-desc" style="width:100%;height:auto;font-family:sans-serif">
<title id="icon-flow-title">How an operator prompt produces a prediction</title>
<desc id="icon-flow-desc">Observed function pairs and a new input enter one frozen model. Its output is the predicted function for the new input. Only the examples change between tasks.</desc>
<rect width="720" height="180" rx="12" fill="#f0f9ff"/>
<rect x="18" y="25" width="210" height="62" rx="8" fill="#cffafe" stroke="#0891b2"/>
<text x="123" y="50" text-anchor="middle" font-size="14" fill="#164e63">Observed pairs</text>
<text x="123" y="72" text-anchor="middle" font-size="13" fill="#164e63">(input₁, output₁), …</text>
<rect x="18" y="104" width="210" height="45" rx="8" fill="#dbeafe" stroke="#2563eb"/>
<text x="123" y="132" text-anchor="middle" font-size="14" fill="#1e3a8a">New input: query</text>
<path d="M228 56 L283 84 M228 127 L283 102" stroke="#475569" stroke-width="2"/>
<rect x="285" y="49" width="170" height="84" rx="8" fill="#e0e7ff" stroke="#4f46e5"/>
<text x="370" y="82" text-anchor="middle" font-size="15" fill="#312e81">Frozen ICON</text>
<text x="370" y="108" text-anchor="middle" font-size="13" fill="#312e81">Weights stay fixed</text>
<path d="M455 91 L492 91" stroke="#475569" stroke-width="2"/>
<polygon points="492,86 501,91 492,96" fill="#475569"/>
<rect x="504" y="60" width="198" height="62" rx="8" fill="#dcfce7" stroke="#16a34a"/>
<text x="603" y="86" text-anchor="middle" font-size="14" fill="#14532d">Predicted output</text>
<text x="603" y="107" text-anchor="middle" font-size="12" fill="#14532d">A function, field, or trajectory</text>
</svg>
<figcaption>Conceptual diagram for this guide. Demonstrations belong to the same target mapping as the query; they are more than extra observations of an unrelated system.</figcaption>
</figure>
</div>

## A small example you can solve exactly

Consider the family $$\mathcal{G}_a[u](x)=a\,u(x)$$. The value of $$a$$ is hidden. If an example is $$u_1=[1,2]$$ and $$v_1=[3,6]$$, the implied multiplier is three. For $$u_*=[2,-1]$$, the answer is $$[6,-3]$$.

The same query paired with the demonstration $$[1,2]\mapsto[5,10]$$ instead asks for $$[10,-5]$$. The query alone does not determine the answer. A model that ignores context must fail on at least one of these tasks.

This is an illustrative identification problem, not a description of ICON's internal algorithm. Real differential operators need richer examples, and a finite prompt can leave several candidate operators indistinguishable.

## Reading path

| Chapter | Question to carry into the paper |
|---|---|
| [ICON](/blog/icon/icon-paper/) | How can examples specify an unfamiliar function-to-function mapping? |
| [ICON-LM](/blog/icon/icon-lm/) | How do captions and a leakage-safe prediction mask change training? |
| [PDE generalization](/blog/icon/icon-pde-generalization/) | Does success survive a change in the equation's flux? |
| [VICON](/blog/icon/vicon/) | How do image patches make dense 2D prompts tractable? |
| [GICON](/blog/icon/gicon/) | How do we represent irregular sensor networks and longer contexts? |
| [Chain of Operators](/blog/icon/chain-of-operators/) | What can numerical transformations add around a frozen network? |
| [UNICON](/blog/icon/unicon/) | Can one context interface support different scientific disciplines? |
| [Linear propagators](/blog/icon/icon-linear-propagators/) | What changes when an optimizer uses the inferred operator? |
| [VICX](/blog/icon/vicx/) | How can visual demonstrations ground a robot's motion? |

These are a curated route through the core papers and major extensions, rather than a claim to cover every paper using the acronym. The [authors' publication list](https://scaling-group.github.io/publications/) is a useful index for further reading. Paper chapters identify the versions they discuss; preprints are labelled separately from journal publications.

## How to read a generalization claim

Keep four axes separate: new **input functions**, new **operator parameters**, new **equation families**, and new **domains or disciplines**. A model can succeed on one and fail on another. Also distinguish generalization to new sampling locations from generalization to more demonstrations: these stress different parts of a model.

A useful evaluation starts with a context budget. Hold out the query target, choose demonstrations whose outputs were actually available at prediction time, and compare against the same model with missing or mismatched context. Then compare with a suitably trained specialist under a stated training and inference budget. A frozen model can still consume substantial data and compute through retrieval or repeated calls.

For time evolution, measure both one-step error and rollout error. If a one-step approximation has error at most $$\varepsilon$$ and the true update is $$L$$-Lipschitz in the relevant norm, a simple bound is

$$e_{k+1}\leq L e_k+\varepsilon.$$

Even a modest one-step error can accumulate. A visually plausible prediction is also not automatically conservative, stable, or correct at a shock.

## Prerequisites and connections

The [Transformers book](/blog/transformers/overview/) explains attention; the [Graph Neural Networks book](/blog/gnn/overview/) provides background for graph representations. This book develops the operator-specific notation as it goes. The worked examples are explanatory constructions, and the reported experiments are attributed to the corresponding papers.
