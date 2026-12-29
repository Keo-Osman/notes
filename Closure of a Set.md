---
tags:
  - Maths
aliases:
  - Closure
---
# Definition
The closure of a subset $A$ (denoted $\operatorname{cl}_{(X, \tau)}A$ of a [[Topological Space]] $(X, \tau)$ is the smallest [[Closed Set]] containing $A$ it is defined as
$$
\operatorname{cl}_{(X, \tau)}A  := \bigcap_{F \supseteq A \\ F \text{ closed}}F
$$
Often the $_{(X, \tau)}$ is dropped instead opting for just $\operatorname{cl} A$. It can also be denoted as $\overline{A}$, $A^{-}$

It can also be defined using any of the equivalent definitions
1. It is the smallest [[Closed Set]] containing $A$
2. The set of all [[Closure Point|Closure Points]] of $A$
3. The union of $A$ and it's [[Boundary Point|Boundary]] e.g. $A \cup \partial A$
4. The union of $A$ and it's [[Limit Point|Limit Points]] e.g. $A \cup A'$
5. The intersection of all [[Closed Set|Closed Sets]] containing $A$
***
# Properties
**Theorem**
$\operatorname{cl}A$ is a closed superset of $A$, that is $\operatorname{cl}A \supseteq A$

**Theorem**
$A$ is closed *iff* $A = \operatorname{cl}A$

**Theorem**
If $A \subseteq B$, then $\operatorname{cl} A \subseteq \operatorname{cl} B$

**Theorem**
If $A$ is closed, then $A$ contains $B$ *iff* $A$ contains $\operatorname{cl} B$
