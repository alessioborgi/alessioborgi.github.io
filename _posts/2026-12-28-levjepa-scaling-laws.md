---
layout: single
title: 'Scaling Laws for LeVJEPA: Bigger Model or More Video?'
date: 2026-12-28
categories:
- jepa
book: jepa
subsection: video
tags:
- scaling-laws
- LeVJEPA
- video
- compute
published: true
excerpt: How should extra compute be divided between model size and video? For LeVJEPA, the fitted laws favour larger models far more than Chinchilla does for text.
author_profile: true
read_time: true
is_overview: false
icon: 📐
read_mins: 3
permalink: /blog/jepa/levjepa-scaling-laws/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> The authors train video encoders from 5.5 million to 1.01 billion parameters and fit how test loss falls with model size and data. Loss follows a predictable power law and correlates strongly with downstream performance. Compared with language models, a compute-optimal LeVJEPA should grow its model much faster than its dataset.</div>

{% include paper-preview.html paper="arxiv-2612-06223" %}

## The question behind a scaling law

**Intuition first.** You are given ten times more compute. You could train a larger network, or show the same network more video. Spend everything on one and the other becomes the bottleneck. A scaling law estimates the best split before you pay for the experiment.

For text, the Chinchilla study found that parameters and data should grow at similar rates. [Liu et al.](https://arxiv.org/abs/2612.06223) ask whether this also holds for [LeVJEPA](/blog/jepa/levjepa/), which learns by matching video embeddings.

## The fitted law

The authors train six model sizes on about 170,000 hours of video. Training to convergence gives

<div class="formula-box">
\[
\ell(N,D)=0.110+7.969\,N_{\text{eff}}^{-0.264}+25.483\,D_{\text{eff}}^{-0.326} .
\]
</div>

$$N$$ is the number of parameters and $$D$$ the number of clips. The constant $$0.110$$ is the loss that remains even with unlimited resources. Everything above it is called the reducible loss. "Effective" values account for limits of finite data and models, such as clips that are seen repeatedly.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="levjepa-scaling-laws-f1-title levjepa-scaling-laws-f1-desc" viewBox="0 0 640 134" style="width:100%;max-width:640px;height:auto">
<title id="levjepa-scaling-laws-f1-title">How the study is built</title>
<desc id="levjepa-scaling-laws-f1-desc">Train six model sizes leads to Fit a power law leads to Predict held-out runs leads to Check downstream tasks.</desc>
<rect width="640" height="134" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">How the study is built</text>
<rect x="20" y="44" width="130" height="70" rx="8" fill="#ccfbf1"/>
<text x="85" y="75" text-anchor="middle" font-size="15">Train six model</text>
<text x="85" y="93" text-anchor="middle" font-size="15">sizes</text>
<path d="M154 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="176" y="44" width="130" height="70" rx="8" fill="#dbeafe"/>
<text x="242" y="84" text-anchor="middle" font-size="15">Fit a power law</text>
<path d="M310 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="333" y="44" width="130" height="70" rx="8" fill="#ede9fe"/>
<text x="398" y="75" text-anchor="middle" font-size="15">Predict held-</text>
<text x="398" y="93" text-anchor="middle" font-size="15">out runs</text>
<path d="M466 79 h20 m-6 -6 l6 6 l-6 6" fill="none" stroke="#64748b" stroke-width="2"/>
<rect x="490" y="44" width="130" height="70" rx="8" fill="#fef3c7"/>
<text x="555" y="66" text-anchor="middle" font-size="15">Check</text>
<text x="555" y="84" text-anchor="middle" font-size="15">downstream</text>
<text x="555" y="102" text-anchor="middle" font-size="15">tasks</text></g>
</svg>
<figcaption>The last step matters: a lower latent loss is only useful if the features also improve.</figcaption>
</figure></div>

## Worked example: using the formula

Take $$N_{\text{eff}}=10^8$$ and $$D_{\text{eff}}=10^7$$. The model term is about $$0.062$$ and the data term about $$0.133$$, so the predicted loss is

<div class="formula-box">
\[
\ell\approx0.110+0.062+0.133=0.305 .
\]
</div>

Here the data term is larger. Doubling the effective data multiplies it by $$2^{-0.326}\approx0.80$$, removing about $$0.027$$. Doubling the effective model size multiplies the model term by $$2^{-0.264}\approx0.83$$, removing about $$0.010$$.

This comparison ignores cost. The best split also depends on how much compute each doubling needs, which the paper's compute-optimal analysis includes.

## The surprising exponent

For the limit of fresh data, the optimal amounts of data and parameters are related by a power law:

| Method | Optimal data grows as | Data needed for a 4× larger model |
|---|---|---:|
| LeVJEPA, fresh data | $$N^{0.49}$$ | about 2× |
| Chinchilla, text | $$N^{1.19}$$ | about 5.2× |

The table reads as follows. If your next encoder has four times as many parameters, plan for about twice as many clips. For a language model, you would need about five times as much text.

If this holds at larger scales, limited video could still support much larger encoders. The reducible loss falls with compute as $$C^{-0.176}$$, against $$C^{-0.154}$$ for Chinchilla. These exponents describe different losses on different data, so they compare *rates of improvement*. They do not show that one kind of model is better.

## Does lower loss mean better features?

For a JEPA this is a real question, since the loss lives in a space the model itself defines. The authors find correlations between 0.87 and 0.99 in absolute value across image recognition, video understanding and robotic manipulation tasks. Within this recipe, test loss is a useful early signal.

## Limits worth remembering

- The "fresh data" run is not entirely fresh. About 73% of clip draws visit new segments.
- The data is a fixed mixture in which small datasets repeat more often than large ones.
- The authors estimate roughly 30% uncertainty in predicted compute when extrapolating over two orders of magnitude.
- The recipe was tuned on ViT-B and then transferred to the other sizes.

<div class="insight-box"><strong>Key Insight:</strong> Scaling rules belong to an objective and its data. The balance found for next-token prediction in text should not be assumed for latent prediction in video.</div>

## References

1. Liu, A. Z., Sun, H., Devre, Y., Kuhn, L., Li, M., Maes, L., Baker, L., Balestriero, R., & Sous, J. [Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223). *arXiv preprint, 2026*.
