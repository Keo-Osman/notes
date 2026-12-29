---
tags:
  - Maths
aliases:
  - Interior of a Set
  - Interior
  - Interior Points
---
# Definition
A point is an interior point of a set if you can find a small open neighbourhood around it that lies entirely inside the set. Note interior point $\implies$ in the set. However the converse is not necessarily true.

Under a [[Metric Space]] $(X, d)$ a point $x \in A$ is an interior point of $A$ *iff*
$$
\exists \delta >0, \text{ s.t }  B(x, \delta) \subseteq A
$$

Generalising to a [[Topological Space]] $(X, \tau)$ a point $x \in A$ is an interior point of $A$ *iff*
$$
\exists N \in \mathcal{N}(x) \text{ s.t } N \subseteq A
$$
That is there is a [[Neighbourhood]] around $x$ contained entirely in $A$.
