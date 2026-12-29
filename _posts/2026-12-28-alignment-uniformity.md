---
layout: single
title: 'Alignment and Uniformity: What Contrastive Learning Wants'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: contrastive
tags:
- contrastive-learning
- InfoNCE
- hypersphere
- theory
published: true
excerpt: Contrastive learning balances two simple goals. Matching pairs should be close, and all features together should spread evenly over a sphere.
author_profile: true
read_time: true
is_overview: false
icon: 🌐
read_mins: 3
permalink: /blog/representation-learning/alignment-uniformity/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> The contrastive loss looks complicated, but with many negatives it splits into two parts. Alignment pulls matching pairs together. Uniformity spreads all features over the unit sphere, so that they keep as much information as possible. Both can be measured, both predict downstream accuracy, and optimising them directly works at least as well.</div>

{% include paper-preview.html paper="arxiv-2005-10242" %}

## Seating guests at a party

**Intuition first.** You are placing guests around a large round table. Friends should sit together. If that were the only rule, everyone could share one chair. So you add a second rule: use the whole table.

[Wang and Isola](https://arxiv.org/abs/2005.10242) show that contrastive learning follows these two rules.

## Two quantities you can compute

Features $$f(x)$$ have unit length, so they lie on a sphere.

<div class="formula-box">
\[
\begin{aligned}
\mathcal L_{\text{align}}&=\mathbb E_{(x,y)\sim p_{\text{pos}}}\,\|f(x)-f(y)\|_2^2\\
\mathcal L_{\text{uniform}}&=\log\,\mathbb E_{x,y\sim p_{\text{data}}}\,e^{-t\|f(x)-f(y)\|_2^2}
\end{aligned}
\]
</div>

**Alignment** is the average distance between matching pairs. **Uniformity** is lowest, which is best, when points are spread evenly, because the exponential penalises points that are close to each other. The number $$t$$ sets how local this penalty is and is often 2.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="alignment-uniformity-f1-title alignment-uniformity-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="alignment-uniformity-f1-title">Two forces on the sphere</title>
<desc id="alignment-uniformity-f1-desc">Contrastive loss leads to Pull positive pairs together leads to Push all features apart leads to Informative, stable features.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Two forces on the sphere</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Contrastive</text>
<text x="85" y="93" text-anchor="middle" font-size="15">loss</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="75" text-anchor="middle" font-size="15">Pull positive</text>
<text x="242" y="93" text-anchor="middle" font-size="15">pairs together</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Push all</text>
<text x="398" y="93" text-anchor="middle" font-size="15">features apart</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Informative,</text>
<text x="555" y="93" text-anchor="middle" font-size="15">stable features</text></g>
</svg>
<figcaption>The main theorem describes the limit of infinitely many negative examples.</figcaption>
</figure></div>

## Worked example: detecting collapse

**Everything at one point.** All distances are zero. Alignment is $$0$$, which is perfect. Uniformity is $$\log 1=0$$, its worst value.

**Two groups at opposite poles,** with matching pairs always in the same group. Alignment is still $$0$$. Two random points are in the same group half of the time. Otherwise their squared distance is $$4$$. With $$t=2$$,

<div class="formula-box">
\[
\mathcal L_{\text{uniform}}=\log\bigl(\tfrac12+\tfrac12e^{-8}\bigr)\approx-0.69 .
\]
</div>

The second solution is better, because it can distinguish two things. Alignment alone could not see any difference.

Both quantities take a few lines of code and need no labels. If your loss falls while uniformity stays near $$0$$, the features are collapsing.

## The theorem, briefly

As the number of negatives grows, the contrastive loss approaches a sum of two terms. One is smallest when pairs are perfectly aligned. The other is smallest when features are perfectly uniform. Both may be impossible to achieve at once with finite data and networks, so training finds a compromise.

## Does this predict quality?

Across many encoders for images and text, those with low values on both measures performed best. The authors then replaced the contrastive loss with the two terms:

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="alignment-uniformity-f2-title alignment-uniformity-f2-desc" viewBox="0 0 640 122" style="width:100%;max-width:640px;height:auto">
<title id="alignment-uniformity-f2-title">ImageNet-100 linear classification</title>
<desc id="alignment-uniformity-f2-desc">Contrastive loss: 72.8%; Alignment plus uniformity: 74.6%</desc>
<rect width="640" height="122" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">ImageNet-100 linear classification</text>
<text x="235" y="63" text-anchor="end" font-size="14">Contrastive loss</text><rect x="245" y="46" width="293" height="24" rx="4" fill="#0f766e"/><text x="545" y="63" font-size="14">72.8%</text>
<text x="235" y="97" text-anchor="end" font-size="14">Alignment plus uniformity</text><rect x="245" y="80" width="300" height="24" rx="4" fill="#2563eb"/><text x="552" y="97" font-size="14">74.6%</text></g>
</svg>
<figcaption>Best model of each kind, trained with a MoCo-based method. Values from Table 3 of the paper.</figcaption>
</figure></div>

The bars differ by less than two points. The message is that two simple terms are *sufficient*, more than that they win.

## Limits worth remembering

- Alignment is only as good as the pairs. Two crops of an image teach invariance to cropping, whether or not your task wants it.
- Perfect uniformity ignores that real data has categories of different size and structure.
- The analysis assumes normalised features.

The same balance appears elsewhere in this blog. [VICReg](/blog/jepa/vicreg/) prevents collapse with variance and covariance, and SIGReg in [LeJEPA](/blog/jepa/lejepa/) uses a Gaussian target instead of a sphere.

<div class="insight-box"><strong>Key Insight:</strong> A useful representation keeps related inputs close and still uses the available space. Contrastive learning is one way of asking for both.</div>

## References

1. Wang, T., & Isola, P. [Understanding Contrastive Representation Learning through Alignment and Uniformity on the Hypersphere](https://arxiv.org/abs/2005.10242). *ICML 2020 (PMLR 119)*.
