# Open Sets
Under a metric space $(M, d)$ a set $U \subseteq M$ is said to be ***open*** *iff*
$$
\forall x \in U,  \exists \varepsilon \text{ s.t } d(x, y) < \varepsilon \implies y \in U
$$
This effectively means that the set does not contain **any** boundary points. The idea is that for any point in the set you can construct a *"ball"* with small enough radius centred at that point such that the ball is entirely contained in $M$.

## Key Properties
The union of any number of open sets (finite or infinite) is itself open.

**Proof**:
Let $X, Y$ be open sets    