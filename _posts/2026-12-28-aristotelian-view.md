---
layout: single
title: 'The Aristotelian View: Only the Neighbourhoods Converge'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: platonic
tags:
- Aristotelian Representation Hypothesis
- calibration
- CKA
- permutation-test
published: true
excerpt: Wide and deep networks can look similar by chance. After correcting for this, global convergence largely disappears while local neighbourhoods still agree.
author_profile: true
read_time: true
is_overview: false
icon: 🏺
read_mins: 3
permalink: /blog/representation-learning/aristotelian-view/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Raw similarity scores rise with network width and with the number of layer pairs searched, even when representations are unrelated. The authors calibrate every score against shuffled data. The trend in global measures then largely fades, while agreement about nearest neighbours remains. They conclude that models converge on who is near whom.</div>

{% include paper-preview.html paper="arxiv-2602-14486" %}

## How similar are two strangers?

**Intuition first.** Two strangers discover that they share a birthday month and a favourite colour. It feels meaningful, until you ask how many such coincidences two random people would have. A similarity needs a baseline.

[Gröger, Wen and Brbić](https://arxiv.org/abs/2602.14486) ask this question about networks. Larger networks turn out to have a higher baseline.

## Two hidden confounders

**Width.** With $$n$$ examples and representations of dimension $$d_x$$ and $$d_y$$, independent data still produces a non-zero cross-covariance:

<div class="formula-box">
\[
\mathbb E\,\|\tilde C\|_F^2=\frac{d_xd_y}{n-1}.
\]
</div>

**Depth.** Papers often report the best score over all pairs of layers. More layers give more attempts, and the maximum of many noisy numbers is large even when nothing is there.

## Worked example: similarity from nothing

Take two unrelated Gaussian representations of equal width $$d$$. With $$r=d/(n-1)$$, linear CKA is approximately $$r/(1+r)$$. This estimate is mine and follows from the expectation above.

| Width $$d$$ | Examples $$n$$ | CKA of unrelated data |
|---:|---:|---:|
| 128 | 1,025 | about 0.11 |
| 1,024 | 1,025 | about 0.50 |
| 4,096 | 1,025 | about 0.80 |

A score of $$0.5$$ may mean nothing. A growing score may only mean growing models.

The cause is simple. With as many dimensions as examples, each representation has enough freedom for its random similarities to overlap by accident.

## The correction

Shuffle the pairing between images and captions, and recompute the *same statistic you plan to report*, including any search over layers. Repeat many times. The calibrated score is zero when the observed value does not exceed the threshold from shuffled data, and still equals one for a perfect match.

<div class="formula-box">
\[
s_{\text{cal}}=\max\!\left(0,\;\frac{s-\tau}{1-\tau}\right)
\]
</div>

Here $$\tau$$ is the chance threshold and the maximum score is 1. If the threshold is $$0.5$$, a raw score of $$0.6$$ becomes $$0.2$$ and a raw score of $$0.5$$ becomes $$0$$.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="aristotelian-view-f1-title aristotelian-view-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="aristotelian-view-f1-title">Calibrating a similarity score</title>
<desc id="aristotelian-view-f1-desc">Compute the score leads to Shuffle pairs and repeat leads to Find the chance threshold leads to Rescale above it.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Calibrating a similarity score</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Compute the</text>
<text x="85" y="93" text-anchor="middle" font-size="15">score</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Shuffle pairs</text>
<text x="242" y="93" text-anchor="middle" font-size="15">and repeat</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Find the chance</text>
<text x="398" y="93" text-anchor="middle" font-size="15">threshold</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Rescale above</text>
<text x="555" y="93" text-anchor="middle" font-size="15">it</text></g>
</svg>
<figcaption>Shuffling destroys the true pairing but keeps widths, depths and marginal distributions.</figcaption>
</figure></div>

## What survives

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="aristotelian-view-f2-title aristotelian-view-f2-desc" viewBox="0 0 640 224" style="width:100%;max-width:640px;height:auto">
<title id="aristotelian-view-f2-title">Trend with language-model capability</title>
<desc id="aristotelian-view-f2-desc">CKA, raw: 0.86; CKA, calibrated: 0.45; Procrustes, raw: 0.89; Procrustes, calibrated: 0.39; Neighbours, calibrated: 0.85</desc>
<rect width="640" height="224" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Trend with language-model capability</text>
<text x="235" y="63" text-anchor="end" font-size="14">CKA, raw</text><rect x="245" y="46" width="290" height="24" rx="4" fill="#0f766e"/><text x="542" y="63" font-size="14">0.86</text>
<text x="235" y="97" text-anchor="end" font-size="14">CKA, calibrated</text><rect x="245" y="80" width="152" height="24" rx="4" fill="#2563eb"/><text x="404" y="97" font-size="14">0.45</text>
<text x="235" y="131" text-anchor="end" font-size="14">Procrustes, raw</text><rect x="245" y="114" width="300" height="24" rx="4" fill="#7c3aed"/><text x="552" y="131" font-size="14">0.89</text>
<text x="235" y="165" text-anchor="end" font-size="14">Procrustes, calibrated</text><rect x="245" y="148" width="131" height="24" rx="4" fill="#b45309"/><text x="383" y="165" font-size="14">0.39</text>
<text x="235" y="199" text-anchor="end" font-size="14">Neighbours, calibrated</text><rect x="245" y="182" width="287" height="24" rx="4" fill="#be123c"/><text x="539" y="199" font-size="14">0.85</text></g>
</svg>
<figcaption>Correlation between alignment and the ranking of language models. Raw and calibrated values as reported in the paper.</figcaption>
</figure></div>

Neighbour overlap keeps its trend, at about 0.85. Local *distances* do not show the same agreement. Models agree on which examples are near, and less on how near.

The authors therefore propose the **Aristotelian Representation Hypothesis**: networks converge to shared local neighbourhood relationships. Aristotle, Plato's student, put more weight on relations among things.

## Refinement, not refutation

Full agreement in geometry would imply agreement in neighbourhoods, but not the reverse. The new hypothesis is weaker and better supported by this evidence. The authors do not claim to have disproved global convergence.

Its interpretation is still debated. One study finds that [global relational structure](/blog/representation-learning/structure-over-geometry/) also converges. Another argues that [calibrating a maximum over layers](/blog/representation-learning/lattice-representation-hypothesis/) can itself remove a trend.

<div class="insight-box"><strong>Key Insight:</strong> A similarity score should be compared with what unrelated models of the same size would obtain. The search over layers has to be part of that comparison.</div>

## References

1. Gröger, F., Wen, S., & Brbić, M. [Revisiting the Platonic Representation Hypothesis: An Aristotelian View](https://arxiv.org/abs/2602.14486). *ICML 2026 (PMLR 306)*.
