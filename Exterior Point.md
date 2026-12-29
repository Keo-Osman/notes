---
tags:
  - Maths
aliases:
  - Exterior
  - Exterior Points
  - Exterior of a Set
---
# Definition
A point is an exterior point of a set if you can find a small open neighbourhood around it that lies entirely ***outside*** inside the set. Note exterior point $\implies$ ***NOT*** in the set. However the converse is not necessarily true.

Under a [[Metric Space]] $(X, d)$ a point $x \in A$ is an exterior point of $A$ *iff*
$$
\exists \delta >0, \text{ s.t }  B(x, \delta) \cap A = \varnothing
$$

Generalising to a [[Topological Space]] $(X, \tau)$ a point $x \in A$ is an exterior point of $A$ *iff*
$$
\exists N \in \mathcal{N}(x) \text{ s.t } N \cap A = \varnothing
$$
That is there is a [[Neighbourhood]] around $x$ contained entirely outside $A$.