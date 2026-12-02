---
tags:
  - linear-algebra
  - concept
---
---
## Core Idea

The rank of a matrix is the dimension of its row space, which equals the dimension of its column space.

## Key Equation

$$
\mathrm{rank}(A)=\dim R(A)=\dim C(A)
$$

**Derived From:** definition, for $A\in M_{m\times n}(\mathbb{F})$; the [dimension](../11%20-%20Linear%20Algebra/Dimension.md) of either the row space or the column space (see [Matrix Subspaces](../11%20-%20Linear%20Algebra/Matrix%20Subspaces.md)).

## Supporting Formulas

- $\mathrm{rank}(A)+\dim N(A)=n$ — see [Rank-Nullity Theorem](../11%20-%20Linear%20Algebra/Rank-Nullity%20Theorem.md).
- $$ \mathrm{rank}(A+B)\le\mathrm{rank}(A)+\mathrm{rank}(B) $$ — for $A,B\in M_{m\times n}(\mathbb{F})$.
- $$ \mathrm{rank}(A)\le\min\{m,n\} $$
- $Ax=b$ has a solution $\iff b\in C(A)$.

## Derivation Outline

## Physical Intuition

## Isomorphisms

-

## Open Questions

- [ ]

---

## Links

**Related:** [Matrix Subspaces](../11%20-%20Linear%20Algebra/Matrix%20Subspaces.md), [Rank-Nullity Theorem](../11%20-%20Linear%20Algebra/Rank-Nullity%20Theorem.md), [Dimension](../11%20-%20Linear%20Algebra/Dimension.md), [Matrices](../11%20-%20Linear%20Algebra/Matrices.md), [Linear Systems](../11%20-%20Linear%20Algebra/Linear%20Systems.md)
**Full Derivation:** 
