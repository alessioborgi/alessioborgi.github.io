---
layout: single
title: 'ICON for Linear Propagators: From Operator Inference to Control'
date: '2026-11-29'
categories:
- icon
book: icon
subsection: applications
tags:
- operator-learning
- in-context-learning
published: true
excerpt: 'Using an inferred response operator inside an optimizer reveals a second problem: a controller can exploit surrogate errors.'
author_profile: true
read_time: true
icon: 📈
read_mins: 4
permalink: /blog/icon/icon-linear-propagators/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>Core idea:</strong> infer a system's response from demonstrations, then use that response model inside a control problem. Freezing the operator model does not mean that the control policy is never optimized.</div>

**Paper:** Tingwei Meng, Moritz Voß, Nils Detering, Giulio Farolfi, Stanley Osher, and Georg Menz, *In-Context Operator Learning for Linear Propagator Models*. [Preprint](https://arxiv.org/abs/2501.15106) · [Full text, v1](https://arxiv.org/html/2501.15106v1).

{% include paper-preview.html paper="arxiv-2501-15106v1" %}

## The paper's application

The work studies transient price-impact models. ICON learns the mapping from a trading-rate function to its induced impact; demonstrations identify a particular response regime at inference. The resulting surrogate is then used to optimize a neural control policy, called OCnet. Experiments compare with known optimal solutions and test kernels outside the training set. This is a controlled study of surrogate-based optimization, not evidence of profitable live trading. [Formulation and experiments](https://arxiv.org/html/2501.15106v1).

## The operator is a memory kernel

A useful mathematical template is the causal convolution

$$I(t)=(\mathcal{K}q)(t)=\int_0^t K(t-s)q(s)\,ds.$$

The input $$q$$ describes an action over time. The kernel $$K$$ specifies how past actions continue to affect the current response. A demonstration is an entire action/response pair, not a single observation of $$q(t)$$.

This structure also appears in elementary linear systems: an impulse response determines how a system reacts to a general input. The application here is a particular use of that broader idea.

## Worked example: exponential memory

For the illustrative kernel $$K(r)=e^{-\beta r}$$ and a constant input $$q(s)=q_0$$,

$$I(t)=q_0\frac{1-e^{-\beta t}}{\beta}.$$

At very short times, $$I(t)\approx q_0t$$ regardless of $$\beta$$. Short records can therefore make different decay rates hard to distinguish. Longer records expose the different saturation levels and provide more information about memory.

This example shows why “a few demonstrations” must still excite informative behavior. Many nearly identical short sequences may identify the response less well than a small, diverse collection of longer ones.

## Prediction error and decision error differ

Suppose an optimizer selects $$q$$ using a learned operator $$\widehat{\mathcal{K}}$$. A generic objective might contain

$$\widehat J(q)=\langle q,\widehat{\mathcal{K}}q\rangle+R(q),$$

subject to a constraint on the integrated action. This is an illustrative objective, not the paper's full stochastic formulation. The optimizer searches for inputs with low predicted cost. If the surrogate understates the response in one region, the optimizer may deliberately choose that region.

A small average prediction error on random inputs does not exclude that failure. For the quadratic component, the discrepancy is

$$J(q)-\widehat J(q)=\langle q,(\mathcal{K}-\widehat{\mathcal{K}})q\rangle.$$

If the operator error has a large direction that ordinary test inputs seldom explore, the optimized action can amplify it. In a bounded linear setting, an operator-norm bound controls this term by $$\|\mathcal{K}-\widehat{\mathcal{K}}\|\,\|q\|^2$$, which explains why evaluation on selected actions matters.

## A useful validation sequence

First test response predictions on held-out input functions. Then optimize against the surrogate and evaluate the selected controls using the trusted simulator or known solution. Report both gaps. Keep policy optimization, operator pretraining, and context-based inference distinct in the compute accounting.

This separation is useful well beyond the motivating application. A learned dynamics model can be accurate as a predictor yet misleading inside a planner. [VICX](/blog/icon/vicx/) introduces a related separation in robotics: a visual plan still needs a reliable mechanism that turns it into executable motion.
