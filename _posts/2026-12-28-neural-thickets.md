---
layout: single
title: 'Neural Thickets: Experts Hidden Around Pretrained Weights'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: domains
tags:
- weight-space
- post-training
- ensembles
- LLM
published: true
excerpt: Add random noise to a large pretrained model and there is a good chance that it improves on your task. In small models, this almost never happens.
author_profile: true
read_time: true
is_overview: false
icon: 🌳
read_mins: 3
permalink: /blog/representation-learning/neural-thickets/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Around the weights of a large pretrained model lie many slightly different models, and a surprising share of them is better at a particular task. They are specialists that lose elsewhere. A method that tries random changes, keeps the best and lets them vote can compete with standard post-training. Pretraining is what makes this possible.</div>

{% include paper-preview.html paper="arxiv-2603-12228" %}

## A needle or a thicket?

**Intuition first.** Looking for a needle in a haystack, you need a good search strategy. Looking for a branch in a dense thicket, you simply reach out your hand.

Finding a better model has always been treated as the first case. [Gan and Isola](https://arxiv.org/abs/2603.12228) show that large pretrained models have moved to the second.

## How dense are good solutions?

Take the pretrained weights $$\theta$$, add a small random change, and test the result. The **solution density** is the probability that the score improves by at least $$m$$:

<div class="formula-box">
\[
\delta(m)=\Pr_{\epsilon\sim\mathcal N(0,\sigma^2I)}\bigl[s(\theta+\epsilon)\ge s(\theta)+m\bigr].
\]
</div>

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="neural-thickets-f2-title neural-thickets-f2-desc" viewBox="0 0 640 190" style="width:100%;max-width:640px;height:auto">
<title id="neural-thickets-f2-title">Random changes that keep or improve GSM8K</title>
<desc id="neural-thickets-f2-desc">Qwen2.5, 0.5B: 0%; Qwen2.5, 1.5B: 18%; Qwen2.5, 3B: 37%; Qwen2.5, 32B: 64%</desc>
<rect width="640" height="190" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Random changes that keep or improve GSM8K</text>
<text x="235" y="63" text-anchor="end" font-size="14">Qwen2.5, 0.5B</text><rect x="245" y="46" width="0" height="24" rx="4" fill="#0f766e"/><text x="252" y="63" font-size="14">0%</text>
<text x="235" y="97" text-anchor="end" font-size="14">Qwen2.5, 1.5B</text><rect x="245" y="80" width="84" height="24" rx="4" fill="#2563eb"/><text x="336" y="97" font-size="14">18%</text>
<text x="235" y="131" text-anchor="end" font-size="14">Qwen2.5, 3B</text><rect x="245" y="114" width="173" height="24" rx="4" fill="#7c3aed"/><text x="425" y="131" font-size="14">37%</text>
<text x="235" y="165" text-anchor="end" font-size="14">Qwen2.5, 32B</text><rect x="245" y="148" width="300" height="24" rx="4" fill="#b45309"/><text x="552" y="165" font-size="14">64%</text></g>
</svg>
<figcaption>Share of 500 random perturbations reaching at least the score of the original model. Values from Figure 12 of the paper.</figcaption>
</figure></div>

In the smallest model no change helped. In the largest, most did not hurt, and many improved the result.

## Specialists, not better generalists

A change that helps with mathematics often harms chemistry or writing. If the same changes helped everywhere, the original model would simply have been badly trained. Instead, it sits in the middle of many different experts. This also explains why voting helps: experts that differ tend to make different mistakes.

## RandOpt: guess, check, vote

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="neural-thickets-f1-title neural-thickets-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="neural-thickets-f1-title">Random search with an ensemble</title>
<desc id="neural-thickets-f1-desc">Add random noise 5,000 times leads to Test every version leads to Keep the best 50 leads to Majority vote.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Random search with an ensemble</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="66" text-anchor="middle" font-size="15">Add random</text>
<text x="85" y="84" text-anchor="middle" font-size="15">noise 5,000</text>
<text x="85" y="102" text-anchor="middle" font-size="15">times</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Test every</text>
<text x="242" y="93" text-anchor="middle" font-size="15">version</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Keep the best</text>
<text x="398" y="93" text-anchor="middle" font-size="15">50</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="84" text-anchor="middle" font-size="15">Majority vote</text></g>
</svg>
<figcaption>All candidates can be tested in parallel, because no step depends on an earlier one.</figcaption>
</figure></div>

On a visual question benchmark (GQA), this raised a 3-billion-parameter model from 56.6% to 69.0%. On language tasks it was competitive with established reinforcement-learning methods.

## Worked example: when does guessing work?

Try $$N=5000$$ random changes. The chance of finding at least one good version is $$1-(1-\delta)^N$$.

- If one in a thousand is good, the chance is $$1-0.999^{5000}\approx99\%$$.
- If one in a million is good, it is about $$0.5\%$$.

A change of density turns a hopeless method into a reliable one. The algorithm is the same in both cases, and the landscape is different.

## What kind of improvement is it?

The authors examine this openly. Some gains are better reasoning. Others are **format**: the model already knew the answer and now writes it in the form the test expects. The same happens with standard methods. The comparison also gives RandOpt 50 votes per question, while some baselines answer once. A fair test gives every method the same number of votes. Against baselines that also vote, it is competitive rather than dominant.

## Why it belongs in this book

Representation learning usually asks what a model encodes. This paper suggests another view of a *good* representation: many useful abilities are only a small step away. The authors use random search as a probe for this property and do not recommend it as the best training method.

## Limits worth remembering

- It fails from scratch and in small models. Pretraining does the essential work.
- Fifty models at test time are expensive. The paper shows that they can be distilled into one.
- Voting suits short answers and is less natural for essays or images.
- Why thickets form is still unknown. Training on many different tasks seems to matter.

<div class="insight-box"><strong>Key Insight:</strong> Pretraining does more than provide a starting point. At sufficient scale, it places the model in a neighbourhood where useful specialists are common.</div>

## References

1. Gan, Y., & Isola, P. [Neural Thickets: Diverse Task Experts Are Dense Around Pretrained Weights](https://arxiv.org/abs/2603.12228). *arXiv preprint, 2026*.
