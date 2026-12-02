---
tags:
  - linear-algebra
  - concept
---
---
## Core Idea

Every matrix defines three subspaces — its column space, row space and null space — and row reduction gives a basis for each.

## Key Equation

$$
A\in\mathbb{F}^{m\times n}:\qquad C(A)=\mathrm{span}\{C_i(A):1\le i\le n\}\le\mathbb{F}^m,\quad R(A)=\mathrm{span}\{(R_i(A))^t:1\le i\le m\}\le\mathbb{F}^n,\quad N(A)=\{v\in\mathbb{F}^n:Av=0\}
$$

**Derived From:** definition; the column space is the [span](../11%20-%20Linear%20Algebra/Span.md) of the columns, the row space is the span of the (transposed) rows, and the null space is the solution set of the homogeneous [linear system](../11%20-%20Linear%20Algebra/Linear%20Systems.md) $Av=0$.

## Supporting Formulas

- Algorithm for a basis of each space: bring $A$ to [echelon form](../11%20-%20Linear%20Algebra/Echelon%20Form.md) (not necessarily reduced), then:
  - the columns of the **original** $A$ that correspond to pivot columns of the echelon form are a basis of $C(A)$ — the column space is not preserved by row reduction, so one must return to the original columns;
  - the nonzero rows of the echelon form are a basis of $R(A)$;
  - the solutions of the homogeneous system $Av=0$ form $N(A)$.
- $Ax=b$ has a solution $\iff b\in C(A)$.

## Derivation Outline

1. Row-reduce $A$ (echelon form suffices).
2. Read off pivot columns, take the matching columns of the original $A$ → basis of $C(A)$.
3. Take the nonzero rows of the echelon form → basis of $R(A)$.
4. Solve $Av=0$ → $N(A)$.

## Physical Intuition

## Isomorphisms

-

## Open Questions

- [ ]

---

## Links

**Related:** [Rank](../11%20-%20Linear%20Algebra/Rank.md), [Rank-Nullity Theorem](../11%20-%20Linear%20Algebra/Rank-Nullity%20Theorem.md), [Basis](../11%20-%20Linear%20Algebra/Basis.md), [Subspaces](../11%20-%20Linear%20Algebra/Subspaces.md), [Span](../11%20-%20Linear%20Algebra/Span.md), [Echelon Form](../11%20-%20Linear%20Algebra/Echelon%20Form.md), [Linear Systems](../11%20-%20Linear%20Algebra/Linear%20Systems.md), [Matrices](../11%20-%20Linear%20Algebra/Matrices.md)
**Full Derivation:** 
