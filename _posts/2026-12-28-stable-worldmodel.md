---
layout: single
title: 'stable-worldmodel: Testing World Models Beyond Their Demo'
date: 2026-12-28
categories:
- jepa
book: jepa
subsection: tools
tags:
- stable-worldmodel
- benchmarking
- robustness
- world-models
published: true
excerpt: A shared library for world-model experiments exposes how fragile a strong benchmark score can be. DINO-WM falls from 94% to 12% when the goals change.
author_profile: true
read_time: true
is_overview: false
icon: 🧪
read_mins: 3
permalink: /blog/jepa/stable-worldmodel/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> World-model papers often come with their own environments and evaluation code, which makes results difficult to compare. stable-worldmodel provides common environments, data collection, planners and baselines. Its controllable factors of variation let you change one property at a time. The first case study finds that a strong planner is surprisingly brittle.</div>

{% include paper-preview.html paper="arxiv-2602-08968" %}

## Same name, different environment

**Intuition first.** Two runners report their 100-metre times, but each measured their own track. Even honest results cannot be compared.

[Maes et al.](https://arxiv.org/abs/2602.08968) found a concrete case. Two world-model papers both use an environment called Two-Room, yet their implementations differ by 81 deletions, 86 additions and 18 updates. The library offers one tested track for everyone.

## What the library standardises

- **Worlds.** Several environments run together behind one interface, and all data sits in one dictionary.
- **Policies.** An object chooses the actions, so an expert, a random policy or a planner can be swapped without changing the rest.
- **Data and evaluation.** The same loop records datasets and measures the success rate for reaching a goal.
- **Factors of variation.** Colour, size, shape, friction, mass and other properties can be changed separately.

A typical script is short:

```python
import stable_worldmodel as swm

world = swm.World("swm/PushT-v1", num_envs=8)
world.set_policy(YourExpertPolicy())
world.reset()
world.step()
```

Training is left to the user's own code. This keeps the library focused on what most needs to be shared: data and tests.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="stable-worldmodel-f1-title stable-worldmodel-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="stable-worldmodel-f1-title">A controlled robustness test</title>
<desc id="stable-worldmodel-f1-desc">Fix the trained model leads to Change one factor leads to Run the same planner leads to Compare success.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">A controlled robustness test</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Fix the trained</text>
<text x="85" y="93" text-anchor="middle" font-size="15">model</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Change one</text>
<text x="242" y="93" text-anchor="middle" font-size="15">factor</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Run the same</text>
<text x="398" y="93" text-anchor="middle" font-size="15">planner</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="84" text-anchor="middle" font-size="15">Compare success</text></g>
</svg>
<figcaption>Changing one factor at a time shows which assumption the model depends on.</figcaption>
</figure></div>

## The case study: DINO-WM on Push-T

The authors reproduce [DINO-WM](/blog/jepa/dino-wm/) and evaluate it without retraining.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="stable-worldmodel-f2-title stable-worldmodel-f2-desc" viewBox="0 0 640 224" style="width:100%;max-width:640px;height:auto">
<title id="stable-worldmodel-f2-title">Push-T success under changed conditions</title>
<desc id="stable-worldmodel-f2-desc">Expert goals, no change: 94%; Goals from random policy: 12%; Block colour: 18%; Background colour: 10%; Agent size: 4%</desc>
<rect width="640" height="224" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Push-T success under changed conditions</text>
<text x="235" y="63" text-anchor="end" font-size="14">Expert goals, no change</text><rect x="245" y="46" width="300" height="24" rx="4" fill="#0f766e"/><text x="552" y="63" font-size="14">94%</text>
<text x="235" y="97" text-anchor="end" font-size="14">Goals from random policy</text><rect x="245" y="80" width="38" height="24" rx="4" fill="#2563eb"/><text x="290" y="97" font-size="14">12%</text>
<text x="235" y="131" text-anchor="end" font-size="14">Block colour</text><rect x="245" y="114" width="57" height="24" rx="4" fill="#7c3aed"/><text x="309" y="131" font-size="14">18%</text>
<text x="235" y="165" text-anchor="end" font-size="14">Background colour</text><rect x="245" y="148" width="32" height="24" rx="4" fill="#b45309"/><text x="284" y="165" font-size="14">10%</text>
<text x="235" y="199" text-anchor="end" font-size="14">Agent size</text><rect x="245" y="182" width="13" height="24" rx="4" fill="#be123c"/><text x="265" y="199" font-size="14">4%</text></g>
</svg>
<figcaption>Success rate in percent, from the text and Table 2 of the paper. Each perturbation changes one property.</figcaption>
</figure></div>

Two different weaknesses appear. Changing the *goals* keeps the visuals and leads to states the expert rarely visited. Changing a *colour* keeps the physics and alters only the appearance. Both cause large drops, but they call for different remedies: broader trajectories for the first, and more varied visuals or better features for the second.

## Worked example: how sure can we be?

A success rate is an average of yes/no outcomes, so it has sampling noise. For illustration, suppose each condition used $$n=50$$ episodes. The standard error at 94% success is

<div class="formula-box">
\[
\sqrt{\frac{0.94\times0.06}{50}}\approx0.034,
\]
</div>

or about 3.4 points. At 18% it is about 5.4 points. The fall from 94% to 18% is far beyond the noise. The difference between 18% and 14% would not be.

A quick rule follows. A difference between two conditions is worth discussing only if it is clearly larger than the two standard errors combined.

So the robust conclusion is that performance drops sharply everywhere. Ranking the individual factors would need more episodes.

## Limits worth remembering

- The case study covers one model and one environment. It does not show that other world models fail in the same way.
- The model was not trained on varied colours or shapes. Training with variation is a natural next test, which the library supports.
- The environments are simulated, and real-world tasks are listed as future work.

<div class="insight-box"><strong>Key Insight:</strong> One success rate describes one test distribution. Change the goals and the appearance separately before concluding that a world model understands the task.</div>

## References

1. Maes, L., Le Lidec, Q., Haramati, D., Massaudi, N., Scieur, D., LeCun, Y., & Balestriero, R. [stable-worldmodel-v1: Reproducible World Modeling Research and Evaluation](https://arxiv.org/abs/2602.08968). *arXiv preprint, 2026*.
