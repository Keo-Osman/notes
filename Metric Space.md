---
tags:
  - Maths
aliases:
  - Metric Spaces
---
# Definition
A metric space serves to abstract the idea of distance.

Formally it is a set with a notion of distance denoted $(M, d)$ where $M$ is some set *(with elements of $M$ being called points)* and $d: M \times M \to \mathbb{R}_{\geq 0}$ is the distance function often called the **metric**. The distance function must obey the following four axioms:
1. Non-Negativity. $M, d(x, y) \geq 0$
2. Symmetry. $d(x, y) = d(y, x)$
3. Identity. $d(x, y) = 0 \iff x = y$.
4. Triangle inequality. $d(x, z) \leq d(x, y) + d(y, z)$ 

This is sometimes written differently with instead of axioms 1 and 3 we have
1. Positivity. $x \neq y \implies d(x, y) >0$
2. $d(x, x) = 0$
This is exactly equivalent to the formulation above.

The reasons for asserting axioms 1 and 2 are fairly obvious, distance is always non-negative and the distance between $x$ and $y$ is the distance between $y$ and $x$. 

For axiom 3 it makes sense that the distance between a point and itself is 0. The reason we assert positivity is that we lose structure if distinct points have zero distance and points become indistinguishable. Without axiom 3 a series could converge to multiple distinct points and it becomes impossible to construct open sets containing some points but not others.

For axiom 4 this is what enforces the idea that the metric is actually a *distance*. Without it the idea of *closeness* starts to break down.

***
# Open and Closed Sets
Under a metric space $(M, d)$ a set $U \subseteq M$ is said to be ***open*** *iff*
$$
\forall x \in M,  \exists \varepsilon \text{ s.t } d(x, y) < \varepsilon \implies y \in M
$$
This effectively means that the set does not contain any boundary points.
...
