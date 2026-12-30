---
tags:
  - Maths
aliases:
  - Open
  - Open Sets
---
# Defintition
Under a [[Metric Space]] $(M, d)$ a set $U \subseteq M$ is said to be ***open*** *iff*
$$
\forall x \in U,  \exists \varepsilon > 0 \text{ s.t } d(x, y) < \varepsilon \implies y \in U
$$
This effectively means that the set does not contain **any** [[Boundary Point|Boundary Points]]. The idea is that for any point in the set you can construct a *"ball"* with small enough radius centred at that point such that the ball is entirely contained in $M$.

We can make an equivalent definition using an [[Ball#Open Ball |Open Ball]].
Under a metric space $(M, d)$ a set $U \subseteq M$ is said to be ***open*** *iff*
$$
\forall x \in U, \exists \varepsilon > 0 \text{ s.t } B(x, \varepsilon) \subseteq U
$$

Under a [[Topological Space]] $(X, \tau)$ a set $U \subseteq X$ is said to be open simply *iff* $U \in \tau$.
***
# Key Properties
## Arbitrary Unions
##### Theorem - Arbitrary Unions
The union of any number of open sets (finite or infinite) is itself open.
Let $A_{i} \subseteq M$ be open $\forall i \in I$. Then $\bigcup_{i \in I} A_{i}$ is open

###### Proof
For any $x \in \bigcup_{i \in I} A_{i}$, by definition of the union, $\exists j \in I$ such that $x \in A_{j}$. 
Since $A_{j}$ is open $\exists\varepsilon > 0$ such that $B(x, \varepsilon) \subseteq A_{j}$ and by properties of the union $A_{j} \subseteq \bigcup_{i \in I} A_{i}$ hence $B(x, \varepsilon) \subseteq \bigcup_{i \in I} A_{i}$ which is our definition of open $\quad \square$.

## Finite Intersections
##### Theorem - Finite Intersections
The intersection of any finite number of open sets is itself open.
Let $A_{1},A_{2},\dots ,A_{N}$ be a collection of $N \in \mathbb{N}$ open sets, then $\bigcap_{i = 1}^{N}A_{i}$ is open.

###### Proof
Let $x \in \bigcap_{i = 1}^{N}A_{i}$ then we must have that $x$ is in all the sets that is $x \in A_{i}$ for all $i = 1, 2, \dots, n$. Since each $A_{i}$ is open every single one of the must have some $\varepsilon_{i} > 0 \text{ s.t } B(x, \varepsilon_{i}) \subseteq A_{i}$. 

Therefore we have finitely many balls centred at $x$. Then we take the minimum of these
$$
\varepsilon = \operatorname{min} \{\varepsilon_{1},\varepsilon_{2},\dots ,\varepsilon_{N}\}
$$
Since it is the minimum for any $\varepsilon_{i}$ if $d(x, y) < \varepsilon$ then $d(x, y) < \varepsilon_{i}$ so any point in the ball $B(x, \varepsilon)$ is in $B(x, \varepsilon_{i})$ hence we have for every $i$
$$
B(x, \varepsilon) \subseteq B(x, \varepsilon_{i}) \subseteq A_{i}
$$
Consequently 
$$
B(x, \varepsilon) \subseteq \bigcap_{i = 1}^{N}A_{i}
$$
So we have shown that 
$$
\forall x \in A, \exists \varepsilon > 0 \text{ s.t } B(x, \varepsilon) \subseteq A
$$
Precisely our definition of on open set $\quad \square$.

**Remark**
The key part of this proof that makes it only work with *finite* intersections is where we take the minimum radius. If we had an infinite amount of sets there is not necessarily a minimum.

A common counter example is the set 
$$
\bigcap_{k = 1}^{\infty}\left( -\frac{1}{n}, \frac{1}{n} \right) = \{0\}
$$
