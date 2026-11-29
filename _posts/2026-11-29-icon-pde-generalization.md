---
layout: single
title: 'PDE Generalization: What Changes When the Flux Changes?'
date: '2026-11-29'
categories:
- icon
book: icon
subsection: foundations
tags:
- operator-learning
- in-context-learning
published: true
excerpt: 'A careful reading of the conservation-law study: new inputs, new flux families, prompt stride, and the ambiguity of reverse prediction.'
author_profile: true
read_time: true
icon: 🌊
read_mins: 4
permalink: /blog/icon/icon-pde-generalization/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>Core idea:</strong> test whether a prompted solver transfers beyond the equation family used to train it. Changing the flux is a stronger test than changing only the initial condition.</div>

**Paper:** Liu Yang and Stanley J. Osher. *Journal of Computational Physics* 519, 113379, 2024. [Journal paper](https://doi.org/10.1016/j.jcp.2024.113379) · [Preprint](https://arxiv.org/abs/2401.07364) · [Code](https://github.com/LiuYangMage/in-context-operator-networks).

{% include paper-preview.html paper="arxiv-2401-07364v2" %}

## The experiment being asked

The study considers periodic one-dimensional scalar conservation laws,

$$\partial_tu+\partial_x f(u)=0.$$

It uses numerical-only ICON-LM and constructs prompts for forward and reverse evolution with different strides. Training uses cubic flux functions; evaluation includes other flux forms, with successful transfer in some settings. Function and equation transformations broaden the usable regime. The result is evidence of transfer beyond a training flux family, rather than universal PDE generalization. [Problem setup and methodology](https://doi.org/10.1016/j.jcp.2024.113379).

## Worked example: what a flux controls

Before characteristics intersect, the equation can be written

$$u_t+f'(u)u_x=0.$$

For linear advection, $$f(u)=cu$$, every characteristic travels at speed $$c$$. A smooth initial profile is translated:

$$u(t,x)=u_0(x-ct).$$

For inviscid Burgers, $$f(u)=u^2/2$$, characteristic speed is $$u$$ itself. Regions with larger values move faster. A descending profile can steepen until a shock forms; a rising jump can spread into a rarefaction.

This derivation is a teaching comparison. It shows why a solver trained to translate waves cannot be assumed to handle nonlinear steepening: the relationship between signal amplitude and transport speed has changed.

## The time interval belongs to the task

Let $$S^f_\tau$$ denote evolution over duration $$\tau$$ for flux $$f$$. Pairs

$$\big(u(t_i),u(t_i+\tau)\big)$$

demonstrate that operator. A query for duration $$2\tau$$ asks for another operator, even if the flux is unchanged. For an autonomous, well-posed evolution, the exact maps satisfy $$S^f_{2\tau}=S^f_\tau\circ S^f_\tau$$. Approximate neural maps need not satisfy this relation.

That gives a useful consistency experiment: compare one long prediction with two shorter predictions. Neither is automatically better. The longer step may be less familiar, while the two-step route feeds a predicted state back into the model.

## Why reverse prediction needs care

Reversing a demonstration swaps its input and output. This constructs a learning task, but does not prove that the underlying physical map is invertible. Shock formation can erase distinctions between earlier states. If two admissible initial profiles give indistinguishable later observations, no deterministic predictor can recover both uniquely from those observations.

For an inverse task, examine what information is retained by the measurement process and what distribution of initial states was used. An accurate predicted predecessor may reflect a useful learned prior without establishing unique recovery.

## An evaluation grid worth keeping

| Held-out change | What it establishes if successful |
|---|---|
| Initial profile, same flux and stride | Input generalization |
| Coefficients inside the training flux family | Parameter generalization |
| A flux outside that family | Structural operator transfer |
| Longer rollout or different stride | Temporal robustness |
| Different amplitude or sensor coverage | Robustness to measurement and scaling changes |

These tests should be reported separately. Near-zero reference solutions also make relative-error denominators fragile, so pair relative norms with absolute errors and inspect behavior around shocks.

The next bottleneck is representation cost: fine 2D fields contain many more samples than 1D profiles. [VICON](/blog/icon/vicon/) addresses that through patches.
