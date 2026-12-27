---
tags:
  - Maths
---
# Open Ball
This definition of an open set gives very natural rise to the idea of an ***open ball***.

An *open ball* $B(x, \varepsilon)$ under a [[Metric Space]] $(M, d)$ is defined as the set
$$
B(x, \varepsilon) := \{y \in M\ |\ d(x, y) < \varepsilon\}
$$

This can give us an equivalent way of defining an open set.
Under a metric space $(M, d)$ a set $U \subseteq M$ is said to be ***open*** *iff*
$$
\forall x \in U, \exists \varepsilon > 0 \text{ s.t } B(x, \varepsilon) \subseteq U
$$
***
# Closed Ball
Similarly we can define a ***closed ball*** as 
$$
\overline{B}(x, \varepsilon) := \{y \in M \ | \ d(x, y) \leq \varepsilon \}
$$