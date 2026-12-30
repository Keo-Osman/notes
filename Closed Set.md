---
tags:
  - Maths
aliases:
  - Closed
  - Closed Sets
---
# Definition
Under a [[Metric Space]] $(M, d)$ a set $U \subseteq M$ is said to be ***closed*** *iff* it's complement $M\setminus U$ is [[Open Set|Open]]. The idea is that a closed set contains *some* of it's [[Boundary Point|Boundary Points]].

Similarly, under a [[Topological Space]] $(X, \tau)$ a set $U \subseteq X$ is said to be closed simply *iff* $X \setminus U$ is open under $\tau$.
***
# Key Properties
## Arbitrary Intersections
##### Theorem - Arbitrary Intersections
The intersection of any number of closed sets (finite or infinite) is itself closed.
Let $A_{i} \subseteq M$ be closed $\forall i \in I$. Then $\bigcap_{i \in I} A_{i}$ is closed.

###### Proof
$\bigcap_{i \in I} A_{i}$ is closed *iff* it's complement $M \setminus \bigcap_{i \in I} A_{i}$ is open.

Applying [[DeMorgan's Laws]], $M \setminus \bigcap_{i \in I} A_{i} = \bigcup_{i \in I} M \setminus A_{i}$. Since $\forall i \in I$, $A_{i}$ is closed it's complement $M \setminus A_{i}$ is open. This means we have an [[Open Set#Arbitrary Unions|Arbitrary Union of Open Sets]] which we know is open $\quad \square$.

## Finite Unions
##### Theorem - Finite Unions
The union of any finite number of closed sets is itself closed.
Let $A_{1},A_{2},\dots ,A_{N}$ be a collection of $N$ closed sets. Then $\bigcup_{i = 1}^{N} A_{i}$ is closed. 

###### Proof
$\bigcup_{i = 1}^{N} A_{i}$ is closed *iff* its complement $M \setminus \bigcup_{i = 1}^{N} A_{i}$ is open.

Applying [[DeMorgan's Laws]], $M \setminus \bigcup_{i = 1}^{N} A_{i} = \bigcap_{i = 1}^{N} M \setminus A_{i}$. Since every $A_{i}$ is closed, their complements $M \setminus A_{i}$ are open meaning we have a [[Open Set#Finite Intersections| Finite Intersection of Open Sets]] which we know is open $\quad \square$.

