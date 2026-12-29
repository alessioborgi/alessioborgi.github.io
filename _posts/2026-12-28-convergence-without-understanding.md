---
layout: single
title: Convergence Without Understanding
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: domains
tags:
- LLM
- reasoning
- CKA
- causal-analysis
published: true
excerpt: Language models look most alike on problems they fail and diverge once they start to decide. Similar representations need not mean similar reasoning.
author_profile: true
read_time: true
is_overview: false
icon: 🎭
read_mins: 3
permalink: /blog/representation-learning/convergence-without-understanding/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> If language models converge on reality, they should agree most on problems they solve. This study of 16 models finds the opposite in three of four domains. Similarity is high while models read a question and low after the decision begins. Information about correctness is shared, but removing it rarely changes the answer.</div>

{% include paper-preview.html paper="arxiv-2605-23315" %}

## The same puzzled face

**Intuition first.** Look around during a difficult exam. The students who are lost all have the same expression. Those who know what to do are busy with different approaches. Similar appearance can be a sign of shared confusion.

[Usama and Chang](https://arxiv.org/abs/2605.23315) find a comparable effect in 16 language models on 800 reasoning problems.

## Three gaps

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="convergence-without-understanding-f2-title convergence-without-understanding-f2-desc" viewBox="0 0 640 190" style="width:100%;max-width:640px;height:auto">
<title id="convergence-without-understanding-f2-title">Similarity between language models</title>
<desc id="convergence-without-understanding-f2-desc">Problems most models solve: 0.83; Problems most models fail: 0.897; Before the decision: 0.875; After the decision: 0.274</desc>
<rect width="640" height="190" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Similarity between language models</text>
<text x="235" y="63" text-anchor="end" font-size="14">Problems most models solve</text><rect x="245" y="46" width="278" height="24" rx="4" fill="#0f766e"/><text x="530" y="63" font-size="14">0.83</text>
<text x="235" y="97" text-anchor="end" font-size="14">Problems most models fail</text><rect x="245" y="80" width="300" height="24" rx="4" fill="#2563eb"/><text x="552" y="97" font-size="14">0.897</text>
<text x="235" y="131" text-anchor="end" font-size="14">Before the decision</text><rect x="245" y="114" width="293" height="24" rx="4" fill="#7c3aed"/><text x="545" y="131" font-size="14">0.875</text>
<text x="235" y="165" text-anchor="end" font-size="14">After the decision</text><rect x="245" y="148" width="92" height="24" rx="4" fill="#b45309"/><text x="344" y="165" font-size="14">0.274</text></g>
</svg>
<figcaption>Mean CKA over 91 pairs of models. The two comparisons come from different ways of splitting the data.</figcaption>
</figure></div>

**1. Difficulty.** Models are *more* alike on problems they fail. Mathematics is the exception. There, success goes together with similarity, perhaps because few methods lead to a correct result.

**2. Stage.** Layers are divided at the point where a simple classifier can first read from the activations whether the answer will be correct. Before it, models are similar. After it, much less so.

**3. Use.** A probe trained on one model predicts the correctness of another with 66% accuracy, against 55% with shuffled labels. So some of the information is shared. But deleting the corresponding directions changes few answers.

## Worked example: read versus used

Take 200 answers and remove the "correctness" directions. A flip rate of 1.5% to 5.5% means that only 3 to 11 answers change.

A thermometer on the wall tells you the room temperature. Removing it does not cool the room. In the same way, a probe may read information that the model does not rely on. The paper calls it *epiphenomenal*.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="convergence-without-understanding-f1-title convergence-without-understanding-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="convergence-without-understanding-f1-title">Two different questions</title>
<desc id="convergence-without-understanding-f1-desc">Can a probe read it? leads to Remove that information leads to Does the answer change?.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Two different questions</text>
<rect x="20" y="44" width="183" height="70" rx="8" fill="#ccfbf1"/>
<text x="111" y="84" text-anchor="middle" font-size="15">Can a probe read it?</text>
<path d="M206 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="229" y="44" width="183" height="70" rx="8" fill="#dbeafe"/>
<text x="320" y="75" text-anchor="middle" font-size="15">Remove that</text>
<text x="320" y="93" text-anchor="middle" font-size="15">information</text>
<path d="M414 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="437" y="44" width="183" height="70" rx="8" fill="#ede9fe"/>
<text x="529" y="75" text-anchor="middle" font-size="15">Does the answer</text>
<text x="529" y="93" text-anchor="middle" font-size="15">change?</text></g>
</svg>
<figcaption>A successful probe answers the first question only. The second needs an intervention.</figcaption>
</figure></div>

## Why would failure look alike?

The authors link it to attention. On hard problems, attention is spread more evenly over the input. Spread-out attention mixes tokens in similar ways in every model, which makes representations more uniform. This is a correlation, and the paper presents it as such.

## An important control

Randomly initialised models showed *higher* CKA than trained ones: 0.864 against 0.612. Part of the measured similarity comes from architecture and input, before any learning. As in the [Aristotelian view](/blog/representation-learning/aristotelian-view/), a high raw score needs a baseline. This finding also means that the exact values above should not be read as amounts of shared knowledge.

## Limits worth remembering

- The removal step assumes that correctness lies in a linear subspace. The model could use it in another form.
- Difficulty is defined by the same models that are compared.
- Similarity is measured at the last input token, mainly with CKA. Other positions could behave differently.
- The study speaks about these reasoning tasks. It does not show that representations never support reasoning.

For practice, this argues for caution when several models are combined or used to check one another. Doing so helps only if they make different mistakes, and high representational similarity says little about whether they do.

<div class="insight-box"><strong>Key Insight:</strong> Similar representations can come from a shared input, a shared architecture or shared confusion. To claim shared reasoning, test what the model actually uses.</div>

## References

1. Usama, M., & Chang, D. E. [Convergence Without Understanding: When Language Models Agree on Representations but Disagree on Reasoning](https://arxiv.org/abs/2605.23315). *arXiv preprint, 2026*.
