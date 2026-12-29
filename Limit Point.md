---
tags:
  - Maths
aliases:
  - Limit Points
  - Accumulation Point
  - Accumulation Points
  - Cluster Point
  - Cluster Points
  - Derived Set
---
# Definition
A limit point is a point that has other points of the set arbitrarily close to it. This is very similar to a [[Closure Point|Closure Point]] with the subtle distinction that ***other*** points get close to it. The point itself doesn't can't count meaning just being in the set doesn't make a point a limit point whilst it does make it a closure point.

For any subset $A$ of a [[Metric Space]] $(X, d)$ a point $x \in X$ is a *limit point* of $A$ *iff*
$$
\forall \varepsilon > 0, \ \exists a \in A, a \neq x \text{ s.t } d(x, a) < \varepsilon
$$

This differs from a [[Closure Point|Closure Point]] by the fact we can ***NOT*** have $a = x$.

Generalising to a [[Topological Space]] $(X, \tau)$ a point $x \in X$ is a *limit point* of $A \subseteq X$ *iff*
$$
\forall N \in \mathcal{N}(x), \quad N \cap (A \setminus \{ x \}) \neq \varnothing
$$
That is, every [[Neighbourhood]] of $x$ intersects $A$ at some point other than $x$.

The set of all limit points of $A$ is called the **derived set** of $A$ usually denoted $A'$.
***
# Relation to Other Topological Points
Relations to [[Boundary Point|Boundary Points]], [[Closure Point|Closure Points]], [[Isolated Point|Isolated Points]]

| Example                  | Closure | Limit | Isolated | Boundary |
| ------------------------ | ------- | ----- | -------- | -------- |
| $A=(0,1),\ x=0.5$        | Yes     | Yes   | No       | No       |
| $A=(0,1),\ x=0$          | Yes     | Yes   | No       | Yes      |
| $A = \{ 0 \}, \ x = 0$   | Yes     | No    | Yes      | Yes      |
| $A = \{ 0 \}, \ x = 1$   | No      | No    | No       | No       |
