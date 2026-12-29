---
tags:
  - Maths
aliases:
  - Boundary Set
  - Boundary
  - Boundary Points
---
# Definition
A **Boundary Point** of a set is a point where every neighbourhood of that point intersects both the set and it's complement. 
In other words, no matter how small a neighbourhood you take around the point, you'll always find:
1. At least one point belonging to the set.
2. At least one point not belonging to the set.

Note that a boundary point of a set does ***NOT*** need to be in the set itself.

If we have a set $A \subseteq X$ with a [[Metric Space]] $(X, d)$ the a point $x \in X$ is a boundary point of $A$ *iff*
$$
\forall \varepsilon > 0, \  B(x, \varepsilon) \cap X \neq \varnothing \text{ and } B \cap (M \setminus X) \neq \varnothing
$$
That is for every [[Ball#Open Ball |Open Ball]] centred at $x$ part of it is contained in the set and part of it is contained out of the set.

We can abstract this definition to a [[Topological Space]].
Under a topological space $(X, \tau)$ a point $x \in X$ is a boundary point of $A \subseteq X$ *iff* for every [[Neighbourhood]] $N$ of $x$
$$
N \cap A \neq \varnothing \text{ and } N \cap (X \setminus A) \neq \varnothing
$$
The set of all boundary points of $A$ is denoted as $\partial A$.
***
# Relation to Other Topological Points
Relations to [[Closure Point|Closure Points]], [[Limit Point|Limit Points]], [[Isolated Point|Isolated Points]]

| Example                  | Closure | Limit | Isolated | Boundary |
| ------------------------ | ------- | ----- | -------- | -------- |
| $A=(0,1),\ x=0.5$        | Yes     | Yes   | No       | No       |
| $A=(0,1),\ x=0$          | Yes     | Yes   | No       | Yes      |
| $A = \{ 0 \}, \ x = 0$   | Yes     | No    | Yes      | Yes      |
| $A = \{ 0 \}, \ x = 1$   | No      | No    | No       | No       |
