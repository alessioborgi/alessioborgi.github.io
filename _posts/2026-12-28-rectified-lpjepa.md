---
layout: single
title: 'Rectified LpJEPA: Choosing Sparse Features by Design'
date: 2026-12-28
categories:
- jepa
book: jepa
subsection: theory
tags:
- Rectified LpJEPA
- sparsity
- distribution-matching
- collapse
published: true
excerpt: LeJEPA pushes features towards a dense Gaussian. Rectified LpJEPA replaces the target with a rectified distribution, so the expected number of active features becomes a design choice.
author_profile: true
read_time: true
is_overview: false
icon: ✂️
read_mins: 3
permalink: /blog/jepa/rectified-lpjepa/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> A Gaussian target makes every feature active for every input. Rectified LpJEPA matches features to a rectified generalised Gaussian, which contains exact zeros. The target's parameters set the expected sparsity. On ImageNet-100, accuracy stays close to dense baselines until most features are switched off.</div>

{% include paper-preview.html paper="arxiv-2602-01456" %}

## Should every feature describe every image?

**Intuition first.** A zoologist's checklist might contain "has wings" and "has scales". For most animals, most boxes stay empty, and the empty boxes make the list easy to read. A dense code instead writes some non-zero number in every box.

[LeJEPA](/blog/jepa/lejepa/) prevents collapse by matching embeddings to an isotropic Gaussian, whose samples are almost never exactly zero. [Kuang et al.](https://arxiv.org/abs/2602.01456) keep the idea of matching a distribution and change the distribution.

## A target with a spike at zero

Sample from a generalised Gaussian with location $$\mu$$, scale $$\sigma$$ and shape $$p$$, then apply a ReLU. The result has a point mass at zero and a continuous positive part. Choosing $$p=2$$ gives a rectified Gaussian and $$p=1$$ a rectified Laplace.

The expected number of active coordinates follows directly:

<div class="formula-box">
\[
\mathbb E\|x\|_0=d\;\Phi_p\!\left(\frac{\mu}{\sigma}\right),
\]
</div>

where $$\Phi_p$$ is the cumulative distribution function of the standard generalised Gaussian. Lowering $$\mu$$ makes the target sparser. The positive part is a maximum-entropy distribution under a constraint on its expected $$\ell_p$$ norm, so the target stays as spread out as the constraint allows.

## Why LeJEPA's test cannot be reused unchanged

LeJEPA's regulariser, SIGReg, looks at embeddings along random directions. Every projection of an isotropic Gaussian is again Gaussian, so each one can be tested against a known formula. Projections of a rectified Gaussian change shape with the direction.

The new regulariser, RDMReg, therefore draws real samples from the target, projects features and samples along the same direction, sorts both, and compares them:

<div class="formula-box">
\[
\mathcal L_c=\frac1B\left\|(Zc)^{\uparrow}-(Yc)^{\uparrow}\right\|_2^2 .
\]
</div>

The arrow means sorted in ascending order. This is a sliced 2-Wasserstein distance: the cost of moving one set of points onto the other, computed on one-dimensional slices, where sorting already gives the best matching.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="rectified-lpjepa-f1-title rectified-lpjepa-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="rectified-lpjepa-f1-title">RDMReg on one random direction</title>
<desc id="rectified-lpjepa-f1-desc">Rectified features leads to Project onto c leads to Sort both samples leads to Match sorted values.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">RDMReg on one random direction</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Rectified</text>
<text x="85" y="93" text-anchor="middle" font-size="15">features</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="84" text-anchor="middle" font-size="15">Project onto c</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Sort both</text>
<text x="398" y="93" text-anchor="middle" font-size="15">samples</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="75" text-anchor="middle" font-size="15">Match sorted</text>
<text x="555" y="93" text-anchor="middle" font-size="15">values</text></g>
</svg>
<figcaption>The comparison is repeated over many directions and added to the usual invariance loss between views.</figcaption>
</figure></div>

## Worked example: setting the sparsity

Take a rectified Gaussian target with $$\sigma=1$$ and $$1{,}000$$ features.

- With $$\mu=0$$, $$\Phi(0)=0.5$$, so 500 features are active on average.
- With $$\mu=-1$$, $$\Phi(-1)\approx0.159$$, so about 159 are active.

Now match one projected batch. If the sorted features are $$(0,0,1)$$ and the sorted target samples are $$(0,0.3,1.2)$$, the loss is $$(0+0.09+0.04)/3\approx0.043$$. The regulariser pushes the second value away from zero and the third one slightly up.

The target sets the *expected* sparsity, and a trained network only approximates it. In the results below, the model with $$\mu=0$$ keeps about 73% of its features active, not 50%. The parameter is a dial rather than a guarantee.

## Accuracy against sparsity

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="rectified-lpjepa-f2-title rectified-lpjepa-f2-desc" viewBox="0 0 640 224" style="width:100%;max-width:640px;height:auto">
<title id="rectified-lpjepa-f2-title">ImageNet-100 linear probe on encoder features</title>
<desc id="rectified-lpjepa-f2-desc">SimCLR (L0 1.00): 83.44%; VICReg (L0 1.00): 84.18%; LeJEPA (L0 1.00): 84.8%; Rectified p=2, μ=0 (L0 0.73): 85.08%; Rectified p=1, μ=−3 (L0 0.01): 82.72%</desc>
<rect width="640" height="224" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">ImageNet-100 linear probe on encoder features</text>
<text x="235" y="63" text-anchor="end" font-size="14">SimCLR (L0 1.00)</text><rect x="245" y="46" width="294" height="24" rx="4" fill="#0f766e"/><text x="546" y="63" font-size="14">83.44%</text>
<text x="235" y="97" text-anchor="end" font-size="14">VICReg (L0 1.00)</text><rect x="245" y="80" width="297" height="24" rx="4" fill="#2563eb"/><text x="549" y="97" font-size="14">84.18%</text>
<text x="235" y="131" text-anchor="end" font-size="14">LeJEPA (L0 1.00)</text><rect x="245" y="114" width="299" height="24" rx="4" fill="#7c3aed"/><text x="551" y="131" font-size="14">84.8%</text>
<text x="235" y="165" text-anchor="end" font-size="14">Rectified p=2, μ=0 (L0 0.73)</text><rect x="245" y="148" width="300" height="24" rx="4" fill="#b45309"/><text x="552" y="165" font-size="14">85.08%</text>
<text x="235" y="199" text-anchor="end" font-size="14">Rectified p=1, μ=−3 (L0 0.01)</text><rect x="245" y="182" width="292" height="24" rx="4" fill="#be123c"/><text x="544" y="199" font-size="14">82.72%</text></g>
</svg>
<figcaption>Values from Table 1 of the paper. The L0 value is the fraction of non-zero projector features. The first three models are dense.</figcaption>
</figure></div>

The moderately sparse model matches or slightly exceeds the dense ones. With only about 1% of features active, encoder accuracy falls by roughly two points. The projector suffers more, dropping from 80.40% to 71.88% for the Laplace target. The authors report a sharp decline only beyond about 95% zeros.

## Limits worth remembering

The differences at the top of the chart are small, and ImageNet-100 is a modest benchmark. Sparse features are often easier to interpret, but the headline experiments measure sparsity, statistical dependence and accuracy, which are not the same as interpretability. Matching with finitely many directions and samples also only approximates the full distribution.

<div class="insight-box"><strong>Key Insight:</strong> The target distribution is part of the model design. LeJEPA asks for features that spread out evenly; Rectified LpJEPA asks for features that spread out while most of them stay silent.</div>

For another way to change the target, read [LocaLeJEPA](/blog/jepa/localejepa/), which adapts it to local geometry.

## References

1. Kuang, Y., Dagade, Y., Rudner, T. G. J., Balestriero, R., & LeCun, Y. [Rectified LpJEPA: Joint-Embedding Predictive Architectures with Sparse and Maximum-Entropy Representations](https://arxiv.org/abs/2602.01456). *ICML 2026*.
