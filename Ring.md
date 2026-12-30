---
tags:
  - Maths
aliases:
  - Rings
---
# Definition
A ***ring*** is a set $R$ with two binary operations written as addition and multiplication. A ring is generally denoted as $(R, +, \cdot)$ although it is often referred to by just the set $R$ when it is understood what the operations are. Generally multiplication is written implicitly e.g. $a\cdot b$ is written as just $ab$.

To form a ring the following axioms must be satisfied
1. $(R, +)$ is an [[Group#Abelian Group|Abelian Group]]
2. $a, b \in R \implies ab \in R$ *(closure under multiplication)*
3. $a, b, c \in R \implies (ab)c = a(bc)$ *(associativity of multiplication)*
4. $a, b, c \in R \implies a(b + c) = ab + ac$ and $(a + b)c = ac + bc$ *(distributive laws)*

Note that the multiplication operation does ***NOT*** need to be commutative. If it is then the ring is simply called a *commutative ring*.

A ring does ***NOT*** need to have a multiplicative identity. A ring $R$ is said to be a *ring with identity* if it has a multiplicative identity that is there exists an element $1 \in R$ such that $a \cdot 1 = 1 \cdot a = a$. Generally if we refer to the "identity of a ring" we are talking about the multiplicative identity.

A ring does ***NOT*** need to have multiplicative inverses. Even if it is a ring with identity this does not mean nor require it to have multiplicative inverses. For example $\mathbb{Z}$ has identity $1$ but every other element does not have an inverse.

A ring ***CAN*** have zero divisors.
***
# Basic Properties
## Identity Uniqueness
##### Theorem - Unique Additive Identity
Let $R$ be a ring, then the additive identity $0$ is unique
###### Proof
As $(R, +)$ is a group we see by [[Group#Corollary Proofs]] the identity $0$ must be unique.
##### Theorem - Unique Multiplicative Identity
Let $R$ be a ring with identity, then the multiplicative inverse $1$ is unique
###### Proof
Suppose that $a, b \in R$ are both identities then we must have that $ab = a$ and $ab = b$ thus $a = b$.
## Key Operation Properties
##### Theorem - Ring Properties
Let $R$ be a ring. If $a, b \in R$ then:
1. $0a = a0 = 0$
2. $(-a)b = a(-b) = -(ab)$
3. $(-a)(-b) = ab$

Further if $R$ has identity then $(-1)a = -a, \ \forall a \in R$
###### Proof
For (1) we have $0 = 0 + 0$ hence $0a = (0 + 0)a = 0a + 0a$. Adding $-0a$ to both sides $0 = 0a$. For $a0 = 0$ change to order of multiplication.

For (2) we have $ab + (-a)b = (a + (-a))b = 0b = 0$ since $ab + x = 0 \implies x = (-ab)$ we conclude that $(-a)b = -(ab)$. The proof for $a(-b) = -(ab)$ is similar.

For (3) we have by by (2) $(-a)(-b) = -(a(-b)) = -(-ab)$ and since $R$ is a group under addition the inverse of an inverse is the original element hence $(-a)(-b) = ab$.

For (4) we simply apply (2) with $b = 1$.
## Zero Divisors and Cancellation
In a ring $R$ we do not necessarily have the cancellation property with multiplication that is $a, b, c \in R$ with $a \neq 0$
$$
ab = ac \centernot\implies b = c
$$
That is we can have zero divisors e.g. $a, b \in R\setminus \{ 0 \}$ and $ab = 0$. A nice example is $\mathbb{Z}_{12}$ where $3 \cdot 4 = 0$.
This also applies to the identity meaning $ab = b \centernot\implies a = 1$. An example being in $\mathbb{Z}_{12}$ where $5 \cdot 3 = 3$. To prove an element is identity we must prove that $ab = b = ba, \ \forall b \in R$ not just one element. 
***
# Direct Sum
The ***direct sum*** of two rings $R, S$, denoted as $R \oplus S$, is the [[Cartesian Product]] $R \times S$ with the operations of addition and multiplication defined component wise as 
$$
(r_{1}, s_{1}) + (r_{2}, s_{2}) = (r_{1} + r_{2}, s_{1} + s_{2}) \quad \text{and} \quad (r_{1}, s_{1})(r_{2}, s_{2}) = (r_{1}r_{2}, s_{1}s_{2})
$$
## Direct Sum of Rings with Identity
##### Theorem - Direct Sum of Rings with Identity
$$
R \oplus S \text{ is a ring with identity} \iff \text{Both } R \text{ and } \text{S} \text{ have identity}
$$
###### Proof
...
###### Remark - Transferring Properties with Direct Sum
It is often the case with a direct sum that if both $R$ and $S$ have some property then $R \oplus S$ does because the operations on each element of the pair are "independent" of each other so the don't interfere. Although this is not always true for example $R, S$ being [[Field|Fields]] doesn't imply $R \oplus S$ is.
## Direct Sum of Commutative Rings
##### Theorem - Direct Sum of Commutative Rings
$$
R \oplus S \text{ is a commutative ring} \iff \text{Both } R \text{ and } \text{S} \text{ are commutative}
$$
###### Proof
...
***
# Subrings
Let $R$ be a ring then a subset $S \subseteq R$ is said to be a ***subring*** if it is a ring under the same addition and multiplication as $R$.
## Centre of a Ring
The centre of ring $R$, denoted $Z(R)$, is the set of all elements in $R$ that commute with everything in $R$. That is 
$$
Z(R) := \{ z \in R \ | \ az = za, \ \forall a \in R \}
$$
##### Theorem - The Centre of a Ring is a Subring
The centre of any ring $R$ is a subring of $R$. For example  
###### Proof
...
## Unital Subring
A subring $S$ is said to be a ***unital*** subring if $1 \in S$.