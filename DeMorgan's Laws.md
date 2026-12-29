---
tags:
  - Maths
---
# Complement of Intersection
Loosely this law states that *"An element is not in the intersection if it is missing from at least one of the sets"*.

**Theorem**
Let $A_{i} \subseteq X,  \forall i \in I$ then
$$
X \setminus  \bigcap_{i \in I} A_{i} = \bigcup_{i \in I} X \setminus A_{i}
$$
**Proof**
To show that these sets are equal we have to show that $\forall a \in X$
$$
a \in X \setminus \bigcap_{i \in I}A_{i} \iff a \in \bigcup_{i \in I} X \setminus A_{i}
$$

First the forward direction. Let $a \in X \setminus \bigcap_{i \in I}A_{i}$ then $a \not\in \bigcap_{i \in I} A_{i}$ hence $\exists j \in I$ such that $a \not\in A_{j}$. We can take the complement to get that $a \in X \setminus A_{j} \subseteq \bigcup_{i \in I} X \setminus A_{i}$ hence $a \in \bigcup_{i \in I} X \setminus A_{i}$ as desired.

For the reverse direction, let $a \in \bigcup_{i \in I} X \setminus A_{i}$ then $\exists j \in I$ such that $a \in X \setminus A_{j}$ so taking the complement $a \not\in A_{j}$ and hence $a \not\in \bigcap_{i \in I} A_{i}$ since by definition $a \in X$ it follows that $a \in X \setminus \bigcap_{i \in I} A_{i}$ $\quad \square$.


**Remark**
Using an arbitrary index set $I$ here allows this to work for both a finite and an infinite (even uncountably) collection of sets.

Also this does hold with the unique edge case of $I = \varnothing$ taking the standard convention that $\bigcap_{i \in \varnothing} A_{i} = X$ and $\bigcup_{i \in \varnothing} A_{i} = \varnothing$.
The reasoning behind this convention is that the $x$ belongs in the intersection $\bigcap_{i \in I} A_{i}$ if it belongs to every set which with no sets to check is *vacuously true* as there is no condition to violate e.g. *"what set does $x$ not belong to?"* - none. 
For $x$ to belong in the union $\bigcup_{i \in I} A_{i}$ it has to belong to at least one set but $x$ belongs to no set as there aren't any so it can't be in the union.
***
# Complement of Union
Loosely this law states that *"An element is not in the union if it is missing from every one of the sets"*.

**Theorem**
Let $A_{i} \subseteq X,  \forall i \in I$ then
$$
X \setminus  \bigcup_{i \in I} A_{i} = \bigcap_{i \in I} X \setminus A_{i}
$$
**Proof**
To prove these sets are equal again we need to prove both directions of
$$
a \in X \setminus  \bigcup_{i \in I} A_{i} \iff a \in \bigcap_{i \in I} X \setminus A_{i}
$$

For the forward direction let $a \in X \setminus \bigcup_{i \in I} A_{i}$ so $a \not\in \bigcup_{i \in I} A_{i}$ which means that $\forall i \in I$, $a \not\in A_{i}$ which is equivalent to $a \in X \setminus A_{i}$ $\forall i \in I$ hence we can take the intersection across all of $I$ and we get $a \in \bigcap_{i \in I} X \setminus A_{i}$ as desired.

For the reverse direction let $a \in \bigcap_{i \in I} X \setminus A_{i}$ which means $\forall i \in I$, $a \in X \setminus A_{i}$ equivalently $\forall i \in I$, $a \not\in A_{i}$ which we can take the union over and get $a \not\in \bigcup_{i \in I} A_{i}$ which can be written as $a \in X \setminus \bigcup_{i \in I} A_{i}$ as desired $\quad \square$. 

**Remark**
Like the first law this works over an arbitrary amount of finite or infinite sets and also holds for the edge case $I = \varnothing$.