---
layout: single
title: '"A Path Towards Autonomous Machine Intelligence": The Proposal Behind JEPA'
date: 2026-12-28
categories:
- jepa
book: jepa
subsection: foundations
tags:
- JEPA
- world-models
- energy-based-models
- planning
published: true
excerpt: LeCun's 2022 position paper combines world models, intrinsic costs and hierarchical latent prediction into one agent architecture. It explains why JEPA predicts representations.
author_profile: true
read_time: true
is_overview: false
icon: 🗺️
read_mins: 4
permalink: /blog/jepa/path-towards-autonomous-machine-intelligence/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> This position paper proposes an agent built from differentiable modules, with a predictive world model at its centre. JEPA is its answer to one specific problem: how to predict an uncertain world without having to predict every detail of it. Most later JEPA papers implement one piece of this plan.</div>

## Why begin with a position paper?

**Intuition first.** A teenager can learn to drive in about 20 hours of practice. LeCun's explanation is that they already know how the world behaves, and only need to learn how a car fits into it. The paper asks how a machine could acquire that background knowledge mostly by watching.

[LeCun (2022)](https://openreview.net/forum?id=BZ5a1r-kVsf) says plainly that the document is "not a technical nor scholarly paper in the traditional sense". There are no experiments. Read it as a design argument whose parts were tested later, by papers such as [I-JEPA](/blog/jepa/i-jepa/) and [V-JEPA 2](/blog/jepa/v-jepa-2/).

## Six modules around one world model

| Module | Role in the proposal |
|---|---|
| Configurator | Sets up the other modules for the current task |
| Perception | Estimates the current state of the world |
| World model | Fills in missing state and predicts the effect of imagined actions |
| Cost | Adds a fixed intrinsic cost to a trainable critic that predicts future cost |
| Actor | Proposes action sequences and optimises them against the cost |
| Short-term memory | Stores past, current and predicted states with their costs |

Two modes of behaviour follow. In **Mode-1**, a policy maps the perceived state directly to an action. In **Mode-2**, the actor searches over actions using the world model, much like model-predictive control. The paper compares them with Kahneman's System 1 and System 2.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="path-towards-autonomous-machine-intelligence-f1-title path-towards-autonomous-machine-intelligence-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="path-towards-autonomous-machine-intelligence-f1-title">Mode-2: plan by imagining consequences</title>
<desc id="path-towards-autonomous-machine-intelligence-f1-desc">Perceive current state leads to Propose action sequence leads to Predict future states leads to Score with the cost.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Mode-2: plan by imagining consequences</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Perceive</text>
<text x="85" y="93" text-anchor="middle" font-size="15">current state</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Propose action</text>
<text x="242" y="93" text-anchor="middle" font-size="15">sequence</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Predict future</text>
<text x="398" y="93" text-anchor="middle" font-size="15">states</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Score with the</text>
<text x="555" y="93" text-anchor="middle" font-size="15">cost</text></g>
</svg>
<figcaption>The loop is repeated after each executed action, as in model-predictive control.</figcaption>
</figure></div>

## Why predict representations?

Many futures are compatible with one present. A generative model has to account for all of them in input space, including the movement of every leaf. JEPA encodes the target as well, so the encoder may discard what cannot be predicted. It assigns each pair $$(x,y)$$ an **energy**, a number that is low when $$y$$ is a plausible companion of $$x$$. Here the energy is the prediction error in latent space:

<div class="formula-box">
\[
E(x,y,z)=D\bigl(s_y,\operatorname{Pred}(s_x,z)\bigr),\qquad
s_x=\operatorname{Enc}(x),\; s_y=\operatorname{Enc}(y).
\]
</div>

The latent variable $$z$$ represents what the context cannot determine, such as which way a car turns at a fork.

This freedom creates a risk. If both encoders output a constant, the energy is zero everywhere and nothing has been learned. The paper lists four training criteria: make $$s_x$$ informative about $$x$$, make $$s_y$$ informative about $$y$$, make $$s_y$$ predictable from $$s_x$$, and give $$z$$ as little information as possible. It names [VICReg](/blog/jepa/vicreg/) as one way to enforce the first two.

## Worked example: why the latent variable needs a budget

Suppose the target representation is a single number and $$z$$ can take three values, giving predictions $$0$$, $$1$$ and $$2$$. With squared error, inferring the best $$z$$ gives the energy

<div class="formula-box">
\[
F(s_y)=\min_{k\in\{0,1,2\}}(s_y-k)^2 .
\]
</div>

A target at $$1$$ has energy $$0$$, while a target at $$1.4$$ has energy $$0.16$$. The model still separates plausible outcomes from implausible ones.

Now let $$z$$ be any real number that the predictor simply copies to its output. Every target then has zero energy. This is a second form of collapse, and it occurs even with informative encoders. A budget on $$z$$, such as a few discrete values or added noise, prevents it.

## Hierarchy: longer horizons need coarser states

A driver can predict the car's exact path for a few seconds. Over a longer trip only the approximate route and arrival time are predictable. H-JEPA stacks predictors so that lower levels make short, detailed predictions and higher levels make long, abstract ones. A high-level plan then supplies sub-goals for the level below.

This is the least developed part of the plan in the papers covered in this book. Most of them learn one level of representation, and planning usually happens at a single time scale.

## How the plan maps onto later papers

| Idea in the proposal | A chapter that tests it |
|---|---|
| Predict latent targets in images | [I-JEPA](/blog/jepa/i-jepa/) |
| Prevent collapse without negatives | [VICReg](/blog/jepa/vicreg/), [LeJEPA](/blog/jepa/lejepa/) |
| Plan by imagining consequences | [DINO-WM](/blog/jepa/dino-wm/), [V-JEPA 2](/blog/jepa/v-jepa-2/) |
| Ask what another action would have done | [Counterfactual world models](/blog/jepa/counterfactual-world-models/) |

## What to keep in mind

The paper lists open problems itself, including how to train the configurator and whether energy minimisation covers all forms of reasoning. Its criticism of generative models is an argument for a research direction. Whether latent prediction wins on a given task still has to be measured.

<div class="insight-box"><strong>Key Insight:</strong> JEPA was proposed as the world-model component of an agent. That origin explains its two recurring questions: which details may be ignored, and what stops the model from ignoring everything?</div>

Next, read [I-JEPA](/blog/jepa/i-jepa/) for the first large-scale image version, or the [overview](/blog/jepa/overview/) for the complete map.

## References

1. LeCun, Y. [A Path Towards Autonomous Machine Intelligence, Version 0.9.2](https://openreview.net/forum?id=BZ5a1r-kVsf). 27 June 2022.
