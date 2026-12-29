---
tags:
  - Maths
aliases:
  - Closure Points
  - Points of Closure
  - Points of Closure
---
# Definition
A point of closure is a point that is in the set or arbitrarily close to a set. Points of closure are closely related to [[Boundary Point|Boundary Points]]. The difference being that a point of closure needs to only be arbitrarily close to the set where as a boundary point needs to be both arbitrarily close to the set as well as the complement. This means that every boundary point of a set is also a closure point of that set. 

An example of a point of closure that is not a boundary point is the point $\frac{1}{2} \in [0, 1]$ as it is arbitrarily close the set (being in the set itself) but it is not on the boundary.

For any subset $A$ of a [[Metric Space]] $(X, d)$ a point $x \in X$ is a *closure* of $A$ *iff*
$$
\forall \varepsilon > 0, \ \exists a \in A \text{ s.t } d(x, a) < \varepsilon
$$

Importantly this point we can have $a = x$.

Generalising to a [[Topological Space]] $(X, \tau)$ a point $x \in X$ is a closure of $A \subseteq X$ *iff*
$$
\forall N \in \mathcal{N}(x), \quad N \cap A \neq \varnothing
$$
That is, every [[Neighbourhood]] of $x$ intersects $A$.

***
# Relation to Other Topological Points
Relations to [[Boundary Point|Boundary Points]], [[Limit Point|Limit Points]], [[Isolated Point|Isolated Points]]

| Example                  | Closure | Limit | Isolated | Boundary |
| ------------------------ | ------- | ----- | -------- | -------- |
| $A=(0,1),\ x=0.5$        | Yes     | Yes   | No       | No       |
| $A=(0,1),\ x=0$          | Yes     | Yes   | No       | Yes      |
| $A = \{ 0 \}, \ x = 0$   | Yes     | No    | Yes      | Yes      |
| $A = \{ 0 \}, \ x = 1$   | No      | No    | No       | No       |


