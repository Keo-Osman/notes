---
tags:
  - Maths
aliases:
  - Neighbourhoods
---
# Definition
Loosely speaking a neighbourhood of a point is a set of points around $x$ and including $x$.

Formally under a [[Metric Space]] $(X, d)$ a set $N \subseteq X$ is a neighbourhood of $x \in X$ if $\exists \varepsilon > 0$ such that $B(x, \varepsilon) \subseteq N$. That is we can fit some [[Ball#Open Ball|Open Ball]] centred at $x$ in the set $N$.

Generalising this to a [[Topological Space]] $(X, \tau)$ a set $N \subseteq X$ is a neighbourhood of $x \in X$ if there exists some [[Open Set]] $U \in \tau$ such that $x \in U \subseteq N$.

Note that a neighbourhood does not need to be open itself. Although in many definitions/proofs we only talk about open neighbourhoods which is simply an open set containing $x$.

The set of all neighbourhoods of $x$ is denoted as $\mathcal{N}(x)$.

