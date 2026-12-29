---
layout: single
title: 'Counterfactual World Models: What Would Have Happened Instead?'
date: 2026-12-28
categories:
- jepa
book: jepa
subsection: video
tags:
- counterfactuals
- world-models
- causality
- planning
published: true
excerpt: After an unexpected outcome, a world model can reuse the surprise to estimate what another action would have done under the same hidden disturbance.
author_profile: true
read_time: true
is_overview: false
icon: 🔀
read_mins: 3
permalink: /blog/jepa/counterfactual-world-models/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> A world model predicts average outcomes. After an event, we often want something more specific: what would another action have done under the same wind or current? The paper adds the model's predicted difference between two actions to the outcome that was observed. This needs no retraining, and it is accurate when actions and disturbances act as separate forces over short times.</div>

{% include paper-preview.html paper="arxiv-2611-24778" %}

## Bad decision or bad luck?

**Intuition first.** You steer a boat north and end up east of your target. A hidden current pushed you. Would another heading have worked? You cannot replay the moment, but you know where the boat *actually* went, and that tells you something about the current.

An ordinary world model ignores this clue. Asked about another heading, it returns the average over all possible currents. [Balestriero, LeCun and Varaku](https://arxiv.org/abs/2611.24778) show how to use the clue.

## Three different questions

| Question | What it averages over |
|---|---|
| Prediction: what usually happens next? | Actions and disturbances in the data |
| Intervention: what happens if I choose this action? | Disturbances that might occur |
| Counterfactual: what would this action have done *in this event*? | Nothing: the disturbance is held fixed |

The paper proves that ordinary transitions cannot answer the third question by themselves. We never observe two actions under the same disturbance, and different worlds can produce identical training data while disagreeing on the counterfactual. More data or a larger model does not help. An assumption about the dynamics is required.

## One line of arithmetic

Let $$\mu(z,a)$$ be the world model's prediction. After observing $$z_{t+1}$$ under action $$a_t$$, estimate the result of action $$a'$$ as

<div class="formula-box">
\[
\hat z_{t+1}(a')=z_{t+1}+\mu(z_t,a')-\mu(z_t,a_t).
\]
</div>

Rearranged, this is the alternative prediction $$\mu(z_t,a')$$ plus the surprise $$z_{t+1}-\mu(z_t,a_t)$$. The observation carries the disturbance, and the model supplies only the effect of *changing* the action.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="counterfactual-world-models-f1-title counterfactual-world-models-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="counterfactual-world-models-f1-title">Reusing the surprise</title>
<desc id="counterfactual-world-models-f1-desc">Observe real outcome leads to Predict both actions leads to Take their difference leads to Shift the outcome.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Reusing the surprise</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Observe real</text>
<text x="85" y="93" text-anchor="middle" font-size="15">outcome</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Predict both</text>
<text x="242" y="93" text-anchor="middle" font-size="15">actions</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Take their</text>
<text x="398" y="93" text-anchor="middle" font-size="15">difference</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Shift the</text>
<text x="555" y="93" text-anchor="middle" font-size="15">outcome</text></g>
</svg>
<figcaption>No additional parameters, counterfactual data or retraining are needed.</figcaption>
</figure></div>

## Worked example: the boat

Position is one number. The model predicts $$+1$$ for the chosen heading and $$-1$$ for the alternative. The boat actually ends at $$+1.4$$.

- The model alone answers $$-1$$ for the alternative.
- The counterfactual estimate is $$1.4+(-1)-1=-0.6$$.

If the current simply added $$0.4$$, this is exactly right.

Now suppose the surprise came from a motor running 40% too strongly. The true alternative is $$1.4\times(-1)=-1.4$$, and the estimate $$-0.6$$ is *worse* than the uncorrected $$-1$$. The method depends on how the disturbance enters. Added forces suit it, and multiplied ones do not.

## Why it often works

*Natura non facit saltus*: nature makes no leaps. If an action and a disturbance act as separate forces for a short time $$h$$, each needs time to change the state before it can alter the effect of the other. Their interaction is second order in $$h$$. The paper bounds the error at order $$h^2$$ relative to the disturbance variance, and shows that no estimator with the same information can improve on that rate in general.

## Results

The tests use rendered simulators, frozen DINOv2 and MAE encoders, and predictors trained on factual data.

- On four environments, the explained variance of the true counterfactual rises from 38–46% to 86–96%.
- In **hindsight planning**, the method finds an action that would have reached the goal in 35–69% of events. A planner with the true simulator but no access to the outcome reaches 14–23%.

The second result is instructive. One observed outcome can be worth more than a perfect model of the average.

## Limits worth remembering

- Contacts, gain faults and coordinates that fold can break the assumption, and the authors demonstrate these failures.
- The correction covers one transition. It is not chained over long horizons.
- The best results apply the correction to physical quantities read out from features, which needs state labels.
- All environments are simulated.

<div class="insight-box"><strong>Key Insight:</strong> A prediction error is information about the specific event. If the hidden cause acts additively, that error can be carried over to actions that were never taken.</div>

## References

1. Balestriero, R., LeCun, Y., & Varaku, K. [Counterfactual World Models: JEPAs That Reason About "What If"](https://arxiv.org/abs/2611.24778). *arXiv preprint, 2026*.
