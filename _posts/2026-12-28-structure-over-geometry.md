---
layout: single
title: 'Structure over Geometry: Same Links, Different Lengths'
date: 2026-12-28
categories:
- representation-learning
book: representation-learning
subsection: platonic
tags:
- topology
- Platonic Representation Hypothesis
- minimum-spanning-tree
- geometry
published: true
excerpt: Is convergence local, or have we compared two different things? Models agree on which samples are linked at both scales, and much less on how long the links are.
author_profile: true
read_time: true
is_overview: false
icon: 🌲
read_mins: 3
permalink: /blog/representation-learning/structure-over-geometry/
toc: true
toc_label: Contents
---

<div class="tldr-box"><strong>TL;DR:</strong> Earlier work concluded that only local structure converges. This paper points out that the local test compared links while the global tests compared distances. With matched tests at both scales, links agree locally and globally. Once distances also have to match, agreement drops at both scales.</div>

{% include paper-preview.html paper="arxiv-2609-27252" %}

## Two metro maps

**Intuition first.** A schematic metro map and a true street map connect the same stations. The connections agree and the distances do not. If someone says "the maps differ", you should ask: in links or in lengths?

[You et al.](https://arxiv.org/abs/2609.27252) apply this question to the [Aristotelian view](/blog/representation-learning/aristotelian-view/), which contrasted *local* neighbours with *global* similarity. That comparison changed two things at once.

## A two-by-two test

| | Which samples are linked? | Do the lengths agree too? |
|---|---|---|
| **Local** | Shared nearest neighbours | Neighbours with matching distances |
| **Global** | Shared spanning-tree edges | Edges with matching distances |

The missing piece was the lower-left cell. The authors use the **minimum spanning tree**: the cheapest set of links that connects all samples. It is closely related to topology, where these links record when separate clusters merge. With $$n$$ samples the tree has exactly $$n-1$$ links, which gives the score its denominator.

<div class="formula-box">
\[
s_{\text{tree}}=\frac{|T_A\cap T_B|}{n-1}
\]
</div>

Here $$T_A$$ and $$T_B$$ are the trees of the two models over the same $$n$$ samples.

## Worked example

Model A sees three samples at distances $$AB=1$$, $$BC=2$$, $$AC=2.5$$. Model B sees $$AB=1$$, $$BC=4$$, $$AC=4.5$$.

Both spanning trees consist of $$AB$$ and $$BC$$, so the overlap is $$2/2=1$$. If you also require equal lengths, only $$AB$$ passes and the agreement falls to $$1/2$$. The skeleton is the same and the geometry is not.

The link $$AC$$ is left out of both trees because $$A$$ and $$C$$ are already connected through $$B$$ by shorter links.

## Turning the strictness dial

A tolerance $$\tau$$ controls how closely the lengths must match. A smaller value is stricter.

<div class="blog-figure"><figure>
<svg role="img" aria-labelledby="structure-over-geometry-f1-title structure-over-geometry-f1-desc" viewBox="0 0 640 258" style="width:100%;max-width:640px;height:auto">
<title id="structure-over-geometry-f1-title">Agreement left as lengths must match</title>
<desc id="structure-over-geometry-f1-desc">Local, tolerant: 85.6%; Global, tolerant: 83%; Local, medium: 39.2%; Global, medium: 34.9%; Local, strict: 5.8%; Global, strict: 5.5%</desc>
<rect width="640" height="258" rx="10" fill="#f8fafc"/>
<g font-family="sans-serif" fill="#334155"><text x="320" y="28" text-anchor="middle" font-size="16" font-weight="600">Agreement left as lengths must match</text>
<text x="235" y="63" text-anchor="end" font-size="14">Local, tolerant</text><rect x="245" y="46" width="300" height="24" rx="4" fill="#0f766e"/><text x="552" y="63" font-size="14">85.6%</text>
<text x="235" y="97" text-anchor="end" font-size="14">Global, tolerant</text><rect x="245" y="80" width="291" height="24" rx="4" fill="#2563eb"/><text x="543" y="97" font-size="14">83%</text>
<text x="235" y="131" text-anchor="end" font-size="14">Local, medium</text><rect x="245" y="114" width="137" height="24" rx="4" fill="#7c3aed"/><text x="389" y="131" font-size="14">39.2%</text>
<text x="235" y="165" text-anchor="end" font-size="14">Global, medium</text><rect x="245" y="148" width="122" height="24" rx="4" fill="#b45309"/><text x="374" y="165" font-size="14">34.9%</text>
<text x="235" y="199" text-anchor="end" font-size="14">Local, strict</text><rect x="245" y="182" width="20" height="24" rx="4" fill="#be123c"/><text x="272" y="199" font-size="14">5.8%</text>
<text x="235" y="233" text-anchor="end" font-size="14">Global, strict</text><rect x="245" y="216" width="19" height="24" rx="4" fill="#0f766e"/><text x="271" y="233" font-size="14">5.5%</text></g>
</svg>
<figcaption>Percentage of the link-only score that remains. Local uses neighbours, global uses spanning trees.</figcaption>
</figure></div>

(Tolerant, medium and strict stand for $$\tau=1$$, $$10^{-1}$$ and $$10^{-2}$$.) Local and global scores fall together. The strong contrast is between links and lengths, and scale becomes important only for the strictest settings. Video–text models show a similar pattern.

## Is the tree really global?

A spanning tree connects the entire dataset, but it is built from short links. A [later analysis](/blog/representation-learning/lattice-representation-hypothesis/) shows that about 88% of the shared edges on its vision–language pairs are nearest-neighbour links. The global score therefore overlaps strongly with the local one. The finding about lengths does not depend on this point. The claim that *global* structure converges does, and should be read with care.

## Limits worth remembering

- The tree is one kind of global structure. Loops and higher-order shapes were not tested.
- Matching distances needs a normalisation and a tolerance, and other choices are possible.
- As elsewhere, agreement rising with capability is a correlation.

<div class="insight-box"><strong>Key Insight:</strong> Separate the question of scale from the question of what is compared. The current evidence for shared links is much stronger than the evidence for shared distances.</div>

## References

1. You, J., Jang, M., Mo, S., & Jung, J.-H. [What Converges in the Platonic Representation Hypothesis? Structure over Geometry](https://arxiv.org/abs/2609.27252). *arXiv preprint, 2026*.
