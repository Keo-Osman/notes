---
tags:
  - Maths
aliases:
  - Open
---
# Defintition
Under a [[Metric Space]] $(M, d)$ a set $U \subseteq M$ is said to be ***open*** *iff*
$$
\forall x \in U,  \exists \varepsilon > 0 \text{ s.t } d(x, y) < \varepsilon \implies y \in U
$$
This effectively means that the set does not contain **any** boundary points. The idea is that for any point in the set you can construct a *"ball"* with small enough radius centred at that point such that the ball is entirely contained in $M$.

We can make an equivalent definition using an [[Ball#Open Ball |Open Ball]].
Under a metric space $(M, d)$ a set $U \subseteq M$ is said to be ***open*** *iff*
$$
\forall x \in U, \exists \varepsilon > 0 \text{ s.t } B(x, \varepsilon) \subseteq U
$$
***
# Key Properties
## Arbitrary Unions
**Theorem**
The union of any number of open sets (finite or infinite) is itself open.

**Proof**:
Let $A_{1},A_{2},\dots ,A_{n}$ be open sets. We aim to prove that $\bigcup_{i=1}^{n} A_{i}$ is open. We will first prove that the union of two open sets is open.

Let $X, Y$ be open then we want to prove that $X \cup Y$ is open. For any element $a \in X \cup Y$ we have must either $a \in X$ and/or $a \in Y$. 

If $a \in X$ then by definition there exits $\varepsilon_{a}$ s.t $d(a, b) < \varepsilon_{a} \implies b \in X$ since $X \subseteq (X \cup Y)$ we must have $b \in X \cup Y$.
We can make the same argument for any $a \in Y$. Therefore we have for every element $a \in X \cup Y$ there exists, $\varepsilon \text{ s.t } d(a, b) < \varepsilon \implies b \in X \cup Y$ which is precisely the definition of an open set

For any collection of sets $\{A_{k}\}$ we can prove that $\bigcap_{i=1}^{n} A_{i}$ is open by repeatedly applying our result with two open sets e.g. $A_{1} \cup A_{2}$ is open so $(A_{1} \cup A_{2}) \cup A_{3}$ is open and so on off to infinity $\quad \square$.

## Finite Intersections
**Theorem**
The union of any finite number of open sets is itself open.

**Proof**
Let $\{A_{k}\}$ be a collection of open sets we aim to prove that with $N < \infty$, the set $A := \bigcap_{k = 1}^{N}A_{k}$ is open.

Let $x \in \bigcap_{k = 1}^{N}A_{k}$ then we must have that $x$ is in all the sets that is $x \in A_{i}$ for all $i = 1, 2, \dots, n$. Since each $A_{i}$ is open every single one of the must have some $\varepsilon_{i} > 0 \text{ s.t } B(x, \varepsilon_{i}) \subseteq A_{i}$. 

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
B(x, \varepsilon) \subseteq \bigcap_{k = 1}^{N}A_{k} = A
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
