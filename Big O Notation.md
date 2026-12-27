---
tags:
  - Maths
---
# Idea
The idea behind big O notation is to compare *growth rates* and *asymptotic* behaviour of [[Functions]]. This is done by comparing the behaviour of one function to another often the comparison function will be much simpler than the original.

It is often used to compare how functions behave as their input tends to $\infty$. 

It is also often used with [[Taylor Series]] to describe the error term as $x\to0$ or some other finite point.  

# Formal Definition
A function $f:D\to \mathbb{C}$ is said to be $O(g(x))$ where $g:D\to \mathbb{R}_{\geq0}$ iff $\exists M \in \mathbb{R}^{+} \text{ s.t }$
$$
|f(x)| \leq Mg(x) \quad \forall x \in D
$$

Equivalently if the comparison function $g$ is never zero than an equivalent definition is that 
$$
\left|\frac{f(x)}{g(x)}\right| \leq M
$$

Although $g$ is not required by definition to be increasing in practice it almost always is.
# Uses
The application of big O notation is often not rigorous with details left implied.

## Asymptotic Behaviour
For functions defined on $\mathbb{R}^{+}$ often the statement 
$$
f(x) = O(g(x)) \quad \text{as } x \to \infty
$$
means that for some number $a \in \mathbb{R}$, $f(x) = O(g(x))$ on the domain $[a, \infty)$. 
*Often this $\text{as } x \to \infty$ is omitted and implied by context*

## Error Term
Likewise the statement 
$$
f(x) = O(g(x)) \quad \text{as } x \to a
$$
Means that for some $c > 0$, $f(x) = O(g(x))$ on the domain $[a -c, a +c]$ that is, within a small neighbourhood of $a$

### Addition Notation
This finite version gives rise to using the addition notation to describe the error term in a [[Taylor Series]] approximation of $f$. 

We can write 
$$
f(x) = h(x) + O(g(x))
$$
This means that $f(x) - h(x) = O(g(x))$

For example with the Taylor series for $e^{x}$ we can write 
$$
e^{x} = 1 + x + \frac{x^{2}}{2} + O(|x^{3}|) \quad \text{as } x \to 0
$$
Or we can specify a specific domain
$$
e^{x} = 1 + x + \frac{x^{2}}{2} + O(|x^{3}|) \quad \forall |x| \leq 1
$$
*Again often the domain or limit where this applies is implicit. For Taylor series we usually mean as the input approaches the centre of the series*
***
# Domain
## Infinite vs Finite
The domain on which the function is being compared on can change the behaviour. 
For example:
$$
(x+1)^{8} = x^{8} + O(x^{7}) \quad x \geq 1
$$
Whilst 
$$
(x+1)^{8} = 1+ 8x + O(x^{2}) \quad |x| \leq 1
$$
## Multivariate
Big O notation works perfectly fine if the domain is multivariate for both $f$ and $g$ *(as long as the range is $\subseteq \mathbb{C}$)*
A few examples are
1. $x\sin y = O(x) \quad x\geq1, y \in \mathbb{R}$
2. $3a^{2} + 7ab + 2b^{2} + a + 3b = O(a^{2} + b^{2}) \quad a \geq b \geq 1$
3. $x^{it} = O(1) \quad x \neq 0, t \in \mathbb{R}$

With multivariate domains sometimes one variable is more important than the other and we can express that the implied constant $M$ depends on one variable written like
$$
(1+x)^{b} = O_{b}(x) \quad |x| \leq 1, b \in \mathbb{R}
$$
Or often the constant depends on the domain so
$$
e^{x} = 1 + x + O_{r}(x^{2}) |x| \leq r, r \in \mathbb{R}^{+}
$$
***
# Properties
## Product
If $f_{1}=O(g_{1})$ and $f_{2} = O(g_{2})$ then $f_{1}\cdot f_{2}=O(g_{1} \cdot g_{2})$

## Sum
If $f_{1}=O(g_{1})$ and $f_{2} = O(g_{2})$ then $f_{1} + f_{2}=O(\operatorname{max}({}g_{1}, g_{2})$
## Transitivity
If $f = O(g)$ and $g = O(h)$ then $f = O(h)$
***
# Big O Expressions
With more complicated use $O(\cdot)$ can appear in different places in a equation.
For example
$$
(n + O(n^{1/2}))\cdot(n + O(\log n))^{2} = n^{3} + O(n^{5/2})
$$
The meaning of such statements is that *for all* functions that satisfy each $O(\cdot)$ on the left, *there exists* some functions satisfying each on the right.

This does mean these equations are ***NOT*** necessarily symmetric.
***
# Other Notations
## Little o
## Vinogradov's $\ll$ and Knuth's Big $\Omega$
## Hardy's $\asymp$ and Knuth's Big $\Theta$
## Asymptotic Notation
## Hardy-Littlewood $\Omega$
