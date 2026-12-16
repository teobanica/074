# Complex monomial spheres and their isometries

**Codex 6.3 and Banica 2.1** (December 2026)

This repository contains the 50-page preprint and its LaTeX source.

## Summary

There are 3 real monomial spheres, the classical, half-classical and free spheres. What happens over the complex numbers?

Consider the following 2 ways of reversing a product of length 3 on the free complex sphere.

$$
z_i z_j z_k=z_k z_j z_i,\qquad
z_i z_j^* z_k=z_k z_j^* z_i.
$$

For real coordinates these equations coincide. For $N\geq 3$ the first implies the second, and the converse fails. In fact there are infinitely many complex monomial spheres.

## Periods and crossings

Read each $z_i$ as a step up and each $z_i^*$ as a step down. The height of a step is its lower endpoint. The 2 products on the left have heights $(0,1,2)$ and $(0,0,0)$.

Join each letter to its new position by a string. For $N\geq 3$, Theorem A gives all the monomial spheres between the classical and free complex spheres. In both families each letter keeps its sign.

- In the periodic family, each letter keeps its height modulo $p$. At $p=2$ we obtain the first reversal.
- In the other family, each letter keeps its height exactly. Two strings can cross only if the distance between their heights lies outside a prescribed set $F$. Forbidding all positive distances gives the second reversal.

Theorem B treats the spheres for which a letter can change into its adjoint. Their classical points are the vectors $\lambda x$, where $x$ is a real unit vector and $\lambda$ ranges over the $k$-th roots of unity for even $k$, or over the whole circle.

## Why does the Arf condition appear?

Forbidding crossings at distances $3$ and $4$ forces us to forbid distance $5$. The same calculation works in any commutative ring. If $x^3=y^3$ and $x^4=y^4$, then

$$
y^5=x^4y=xy^4=x^5.
$$

The exponents of $x$ follow the path $0\to 4\to 1\to 5$. In general the possible sets $F$ are exactly those for which $A=F\cup\{0\}$ satisfies the Arf condition

$$
a,b,c\in A,\quad a,b\geq c\quad\Longrightarrow\quad a+b-c\in A.
$$

## Quantum isometries

Theorem D gives the affine quantum isometry group in every dimension. Impose the relations of the sphere on arbitrary entries of the fundamental matrix of the free unitary quantum group. For instance, at period $3$ we obtain

$$
z_i z_j z_k z_l=z_l z_j z_k z_i,\qquad
u_{ia}u_{jb}u_{kc}u_{ld}=u_{ld}u_{jb}u_{kc}u_{ia}.
$$

All 8 indices are independent. Yet one column suffices to recover the group. For every category of colored pairings, the associated easy quantum group is the affine quantum isometry group of its first column space.

We also compute the ordinary and twisted relations and the quantum isometry groups of the 9 intersections of the classical, half-liberated and free complex spheres with their twists.

## Contents

- [074.pdf](074.pdf) - preprint.
- [074.tex](074.tex) - self-contained LaTeX source.

