---
tags:
  - linear-algebra
  - concept
---
---
## Core Idea

A basis of a vector space is a linearly independent set that spans the whole space.

## Key Equation

$$
B=\{v_1,\dots,v_n\}\subseteq V\ \text{is a basis of }V\iff v_1,\dots,v_n\ \text{are linearly independent and}\ \mathrm{Span}(B)=V
$$

**Derived From:** definition, for $V$ a [vector space](../11%20-%20Linear%20Algebra/Vector%20Spaces.md) over $\mathbb{F}$; combines [linear independence](../11%20-%20Linear%20Algebra/Linear%20Independence.md) with [span](../11%20-%20Linear%20Algebra/Span.md).

## Supporting Formulas

- If $B_1$ is a basis of $V$ with $|B_1|=n$, then every other basis $B_2$ of $V$ also has size $n$ (see [Dimension](../11%20-%20Linear%20Algebra/Dimension.md)).
- For a set $B\subseteq V$, the following are equivalent: (1) $B$ is a basis; (2) $B$ is a maximal linearly independent set; (3) $B$ is a minimal spanning set.
- $V=\mathbb{R}^3$ over $\mathbb{R}$: $B=\{(1,0,0)^t,(0,1,0)^t,(0,0,1)^t\}$ — generalizes to $\mathbb{R}^n$.
- $V=\mathbb{C}^{2\times3}$ over $\mathbb{C}$: the six matrices with a single $1$ and zeros elsewhere.
- $V=\mathbb{R}_2[x]$ (polynomials of degree $\le 2$) over $\mathbb{R}$: $B=\{1,x,x^2\}$.
- $V=\mathbb{F}[x]$ (all polynomials): $B=\{1,x,x^2,x^3,x^4,\dots\}$ — an infinite basis.

## Derivation Outline

1. Take a set $B\subseteq V$.
2. Check that $B$ is linearly independent.
3. Check that $\mathrm{Span}(B)=V$.

## Physical Intuition

## Isomorphisms

-

## Open Questions

- [ ]

---

## Links

**Related:** [Dimension](../11%20-%20Linear%20Algebra/Dimension.md), [Two-of-Three Basis Test](../11%20-%20Linear%20Algebra/Two-of-Three%20Basis%20Test.md), [Linear Independence](../11%20-%20Linear%20Algebra/Linear%20Independence.md), [Span](../11%20-%20Linear%20Algebra/Span.md), [Vector Spaces](../11%20-%20Linear%20Algebra/Vector%20Spaces.md)
**Full Derivation:** 
