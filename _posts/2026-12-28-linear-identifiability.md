---
layout: single
title: 'Linear Identifiability: Why Retraining Finds the Same Features'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: contrastive
tags:
- identifiability
- theory
- softmax
- representation-learning
published: true
excerpt: Many models predict with a dot product and a softmax. If two of them make identical predictions, their representations can differ only by a linear map.
author_profile: true
read_time: true
is_overview: false
icon: 🧷
read_mins: 3
permalink: /blog/representation-learning/linear-identifiability/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Network weights are never unique, but the learned representation may nearly be. For a broad family of models, including contrastive learners and language models, equal predictions imply equal representations up to an invertible linear map. The result needs diverse data and holds in an ideal limit. Experiments approach it as data and capacity grow.</div>

{% include paper-preview.html paper="arxiv-2007-00810" %}

## Can the answers reveal the notes?

**Intuition first.** Two students give the same probability for every possible answer to every possible question. If their answers come from a simple rule applied to their notes, then the notes must contain the same information, perhaps in a different notation.

[Roeder, Metz and Kingma](https://arxiv.org/abs/2007.00810) turn this into a theorem about networks.

## A very common form

Many models score a pair by a dot product and apply a softmax over a set $$S$$ of candidates:

<div class="formula-box">
\[
p(y\mid x,S)=\frac{\exp\bigl(f(x)^\top g(y)\bigr)}{\sum_{y'\in S}\exp\bigl(f(x)^\top g(y')\bigr)}.
\]
</div>

In supervised learning, $$g(y)$$ is the weight vector of a class. In contrastive learning, it is another encoded example. In a language model, it is the output vector of a token. The theory covers all three.

## The argument in three steps

1. Two models make the same predictions. Take the ratio of the probabilities of candidates $$a$$ and $$b$$. The complicated denominator cancels, because it is the same for every candidate.
2. After a logarithm, one linear equation remains: $$f'(x)^\top[g'(a)-g'(b)]=f^*(x)^\top[g^*(a)-g^*(b)]$$.
3. Collect as many independent equations as the representation has dimensions. Solving them gives $$f'(x)=A\,f^*(x)$$ with an invertible matrix $$A$$.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="linear-identifiability-f1-title linear-identifiability-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="linear-identifiability-f1-title">From equal predictions to equal features</title>
<desc id="linear-identifiability-f1-desc">Equal probabilities leads to Ratios cancel the sum leads to Linear equations leads to One matrix relates both.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">From equal predictions to equal features</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Equal</text>
<text x="85" y="93" text-anchor="middle" font-size="15">probabilities</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Ratios cancel</text>
<text x="242" y="93" text-anchor="middle" font-size="15">the sum</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Linear</text>
<text x="398" y="93" text-anchor="middle" font-size="15">equations</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">One matrix</text>
<text x="555" y="93" text-anchor="middle" font-size="15">relates both</text></g>
</svg>
<figcaption>The last step requires candidates that differ in sufficiently many directions.</figcaption>
</figure></div>

## Worked example: why not exactly equal?

Model one has $$f=(1,1)$$ and $$g=(3,1)$$, with score $$3+1=4$$.

Model two doubles the first feature and halves the first weight: $$f'=(2,1)$$ and $$g'=(1.5,1)$$. The score is again $$3+1=4$$. No prediction can distinguish the two, so a linear ambiguity is unavoidable. The theorem says that nothing worse than this can happen: no bending, no folding, only a linear change of coordinates.

## What diversity means

The candidates must vary in enough independent directions. With two classes there is only one difference vector. If the representation has 100 dimensions, 99 of them remain undetermined. Tasks with many varied targets, such as predicting the next token, constrain a representation much more.

## In practice

No two trained networks make exactly equal predictions. The authors therefore test whether representations from separate runs become closer to linearly related. This happens as datasets, networks and training time grow, in simulations and in real models for images and text.

## Consequences

- Methods that fit a linear map between networks, as in [stitching](/blog/representation-learning/model-stitching/), have a theoretical motivation.
- The matrix $$A$$ need not be a rotation. Distances and [CKA](/blog/representation-learning/cka/) may differ even when the theorem applies.
- The models must be trained for the same prediction problem and the same data distribution. The theorem does not say that vision and language models converge.

[Contrastive learning inverts the data generating process](/blog/representation-learning/contrastive-learning-inverts/) adds assumptions about the data and obtains a stronger result.

<div class="insight-box"><strong>Key Insight:</strong> When predictions depend on a dot product and the task is diverse enough, the predictions determine the representation up to a linear change of coordinates.</div>

## References

1. Roeder, G., Metz, L., & Kingma, D. P. [On Linear Identifiability of Learned Representations](https://arxiv.org/abs/2007.00810). *ICML 2021 (PMLR 139)*.
