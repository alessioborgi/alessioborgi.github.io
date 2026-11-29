---
layout: single
title: 'Chain of Operators: Adapting Frozen ICONs with Numerical Programs'
date: '2026-11-29'
categories:
- icon
book: icon
subsection: inference
tags:
- operator-learning
- in-context-learning
published: true
excerpt: CHOP combines explicit transformations, held-out prompt checks, and model calls while keeping the underlying ICON weights fixed.
author_profile: true
read_time: true
icon: 🔗
read_mins: 4
permalink: /blog/icon/chain-of-operators/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>Core idea:</strong> a pretrained operator model can be one component of a numerical algorithm. Transforming prompts, checking predictions against known examples, and combining routes can change performance without changing its weights.</div>

**Paper:** Minghui Yang, Chenghan Wu, Ling Guo, and Liu Yang, *Chain of Operators: An Inference-Time Harness for In-Context Operator Learning*. [Preprint v3, November 20, 2026](https://arxiv.org/abs/2606.12318v3) · [Full text](https://arxiv.org/html/2606.12318v3).

{% include paper-preview.html paper="arxiv-2606-12318v3" %}

## What the paper actually composes

CHOP wraps frozen ICON calls in explicit numerical programs. Its components include invertible prompt transformations, corrections estimated from held-out demonstrations, candidate combinations, and physical operations. Task-specific programs are selected on separate data and fixed before evaluation. The revision studies conservation laws, mean-field control, and air-quality prediction; benefits vary, and some complete-program transfers do not improve performance even when a component transfers successfully. [Methods and transfer analysis](https://arxiv.org/html/2606.12318v3).

This is programmable inference, not a claim that a longer chain always improves a predictor.

## Worked example: an equivalent problem can be easier numerically

Take an unknown scalar affine map $$T(u)=3u+1000$$. Suppose inputs and outputs are large compared with the scale a frozen model handles comfortably. Define

$$F(u)=u/10,\qquad G(v)=(v-1000)/30.$$

For $$z=F(u)$$, the transformed map is

$$\widetilde T(z)=G(T(F^{-1}(z)))=z.$$

A transformed prediction $$\widehat z$$ can be returned to output units as $$G^{-1}(\widehat z)=30\widehat z+1000$$. The arithmetic is exact for this toy problem. Whether a neural approximation improves depends on its error in the new coordinates; an output error $$\delta$$ there becomes $$30\delta$$ after inversion.

The point is not that the correct transformation is always known. It is that “equivalent equations” and “equally accurate neural evaluations” are different statements. Scaling changes what the model sees and how its errors translate back into physical units.

## Using examples as a validation set

A prompt already contains known outputs. Withhold pair $$h$$, predict its output from the remaining pairs, and calculate

$$r_h=v_h-\widehat v_h^{(-h)}.$$

For an illustrative correction rule, average these residuals and add the result to the query prediction. If withheld errors are consistently $$+0.2$$, a positive offset may help. If they alternate between $$+0.2$$ and $$-0.2$$ because the error depends on the input, a global correction may accomplish little or make the query worse.

This simple rule is a teaching example, not the paper's complete correction algorithm. It shows why a correction needs evidence of transfer from the held-out examples to the query. The query's true output must never be used to tune the rule.

## The budget moves from weights to computation

Compare two pipelines: one network call versus ten calls plus selection and interpolation. Both can keep the weights frozen, but they have different inference costs. Program search also consumes a development budget.

A useful report records model evaluations, elapsed time, context size, and the data used to choose the program. Separate the process of designing a program from applying the final fixed program to new queries. Otherwise, repeated testing can disguise adaptation to the evaluation set.

## When composition can fail

An invertible transform preserves the mathematical target, but an interpolation step may discard information. A physical projection can enforce one constraint while increasing another error. A correction estimated from unrelated examples can introduce bias. Each module therefore needs an ablation, and the full chain needs an evaluation under the intended shift.

CHOP suggests a productive interface between learned surrogates and numerical reasoning. [UNICON](/blog/icon/unicon/) explores a broader shared model and agent-assisted use of context, making the distinction between the model and its inference procedure especially useful.
