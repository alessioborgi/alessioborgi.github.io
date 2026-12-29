---
layout: single
title: 'Comparing Neural Networks: A Map of Similarity Measures'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: measurement
tags:
- representational-similarity
- survey
- CKA
- evaluation
published: true
excerpt: Two networks can be similar in what they answer or in how they represent inputs. This survey organises 53 measures and shows why no single score settles the question.
author_profile: true
read_time: true
is_overview: false
icon: 📏
read_mins: 3
permalink: /blog/representation-learning/measuring-representational-similarity/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Networks can be compared through their outputs or their internal activations. The two views can disagree. This survey defines 53 measures and groups them by what they compare and which differences they ignore. The most useful habit it teaches is to choose the invariances first and the measure second.</div>

{% include paper-preview.html paper="arxiv-2305-06329" %}

## Similar in what sense?

**Intuition first.** Two students give the same answers in an exam. Did they reason in the same way? The answer sheets cannot tell you. Their notes might look different and still contain the same ideas in another order.

Neural networks raise the same two questions. [Klabunde et al.](https://arxiv.org/abs/2305.06329) call them **functional similarity** (the answers) and **representational similarity** (the notes).

## Functional similarity can surprise you

Suppose two classifiers each reach 90% accuracy on 100 images. How often do they disagree?

- If they make the same ten mistakes with the same wrong labels, never.
- If their mistakes do not overlap, on 20 images.

Equal accuracy is compatible with a disagreement between 0% and 20%. This is why ensembles of equally good models can still help.

## Representational similarity needs a choice

Collect the activations of $$N$$ inputs into matrices $$R$$ and $$R'$$. Neurons have no natural order, so comparing the matrices entry by entry makes little sense. First decide which transformations should count as "no change". A measure $$m$$ is invariant to a group $$\mathcal T$$ when

<div class="formula-box">
\[
m(R,R')=m\bigl(\varphi(R),\varphi'(R')\bigr)\quad\text{for all }\varphi,\varphi'\in\mathcal T .
\]
</div>

| Treated as equivalent | Typical measure |
|---|---|
| Reordered neurons | Matching-based scores |
| Rotations | Orthogonal Procrustes |
| Rotations and one global rescaling | [CKA](/blog/representation-learning/cka/) |
| Any invertible linear map | Canonical correlation analysis (CCA) |

A measure further down the table ignores more differences and therefore reports similarity more often. None of the rows is correct in general.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="measuring-representational-similarity-f1-title measuring-representational-similarity-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="measuring-representational-similarity-f1-title">Choosing a measure</title>
<desc id="measuring-representational-similarity-f1-desc">State the question leads to Choose what to ignore leads to Pick a measure leads to Compare with a baseline.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Choosing a measure</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">State the</text>
<text x="85" y="93" text-anchor="middle" font-size="15">question</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Choose what to</text>
<text x="242" y="93" text-anchor="middle" font-size="15">ignore</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="84" text-anchor="middle" font-size="15">Pick a measure</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Compare with a</text>
<text x="555" y="93" text-anchor="middle" font-size="15">baseline</text></g>
</svg>
<figcaption>Start from the scientific question. The formula comes last.</figcaption>
</figure></div>

## Families of measures

- **Alignment:** find the best rotation or linear map, then measure what remains.
- **Pairwise similarity:** compare the matrix of similarities between inputs. CKA and RSA belong here.
- **Neighbours:** check whether each input keeps the same nearest neighbours.
- **Topology and statistics:** compare the shape or summary properties of the point clouds.

[Model stitching](/blog/representation-learning/model-stitching/) sits between the two worlds: it tests an internal representation through its effect on performance.

## Worked example: a score is not a percentage

A cosine similarity of $$0.95$$ sounds almost perfect. The corresponding angle is $$\arccos(0.95)\approx18^\circ$$, which is clearly visible on paper. The scale is non-linear, so "95% similar" would be a misleading description.

The survey raises a second warning. Some scores of *random* representations change with dimension. A number has meaning only next to a suitable baseline, an issue that returns in the [Aristotelian view](/blog/representation-learning/aristotelian-view/).

## A checklist before you report a score

1. Use the same inputs, in the same order, for both models.
2. State which transformations the measure ignores.
3. Report the score of unrelated or shuffled representations.
4. Report the score of the same model trained twice, as a realistic upper reference.
5. Repeat with a measure from another family. If the two disagree, that is a finding.

## Limits worth remembering

The functional part of the survey focuses on classification, so text or image generation needs other tools. The authors also note that systematic evidence about which measure suits which application is still scarce. Their categories help you ask a precise question, and they do not nominate a winner.

<div class="insight-box"><strong>Key Insight:</strong> Before asking how similar two representations are, state which differences you are willing to ignore. That choice largely determines the answer.</div>

## References

1. Klabunde, M., Schumacher, T., Strohmaier, M., & Lemmerich, F. [Similarity of Neural Network Models: A Survey of Functional and Representational Measures](https://arxiv.org/abs/2305.06329). *ACM Computing Surveys, 2025*.
