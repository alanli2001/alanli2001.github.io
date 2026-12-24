---
layout: post
title: "Linear Algebra Refresher"
date: 2026-12-12
description: "Notes on vectors, linear transformations, matrix multiplication, and duality."
---

These notes cover the geometric intuition from select chapters of 3Blue1Brown's *Essence of linear algebra*:

- [Chapter 1: Vectors](https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab&index=2)
- [Chapter 2: Linear combinations, span, and basis vectors](https://www.youtube.com/watch?v=k7RM-ot2NWY&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab&index=3)
- [Chapter 3: Linear transformations and matrices](https://www.youtube.com/watch?v=kYB8IZa5AuE&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab&index=4)
- [Chapter 4: Matrix multiplication as composition](https://www.youtube.com/watch?v=XkY2DOUCWMU&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab&index=5)
- [Chapter 9: Dot products and duality](https://www.youtube.com/watch?v=LyGKycYT2v0&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab&index=10)

## Linear Combinations, Span, and Basis Vectors

Think of each coordinate of a vector as a scalar that scales a basis vector. In 2D, any vector is a linear combination of the basis vectors: $v = a\hat{\imath} + b\hat{\jmath}$.

![Vector v = 3 i-hat + 2 j-hat built from scaled basis vectors](/assets/images/linear-algebra/linear-combination.svg)

The **span** of vectors $v$ and $w$ is the set of all their linear combinations.

- In 3D, the span of two vectors is usually a 2D plane — unless they are collinear, in which case it collapses to a line (why?).

A set of vectors is **linearly dependent** if at least one vector is redundant and adds nothing new to the span.

- Equivalently, at least one vector can be written as a linear combination of the others.

A **basis** of a vector space is a set of linearly independent vectors that span the full space.

## Linear Transformations and Matrices

A **transformation** is a function that maps input vectors to output vectors, which you can visualize as moving all of space. A transformation $T$ is **linear** if it satisfies two geometric properties (equivalently, $T(u + v) = T(u) + T(v)$ and $T(c \cdot v) = c \cdot T(v)$):

- All lines remain straight, and grid lines remain parallel and evenly spaced.
- The origin stays fixed in place ($T(0) = 0$).

![Before and after a 2D linear transformation keeping grid lines parallel and evenly spaced](/assets/images/linear-algebra/linear-transformation.svg)

Because of linearity, you only need to record where the basis vectors land — every other vector follows automatically. In 2D, start with $v = a\hat{\imath} + b\hat{\jmath}$. If the basis vectors land at:

$$
T(\hat{\imath}) = \begin{bmatrix} i_1 \\ i_2 \end{bmatrix}, \qquad T(\hat{\jmath}) = \begin{bmatrix} j_1 \\ j_2 \end{bmatrix}
$$

then the transformed vector is:

$$
T(v) = a\,T(\hat{\imath}) + b\,T(\hat{\jmath}) = a\begin{bmatrix} i_1 \\ i_2 \end{bmatrix} + b\begin{bmatrix} j_1 \\ j_2 \end{bmatrix} = \begin{bmatrix} a i_1 + b j_1 \\ a i_2 + b j_2 \end{bmatrix}
$$

The transformation matrix $M = [T(\hat{\imath})\;\; T(\hat{\jmath})]$ simply stacks the transformed basis vectors as its columns, which is why matrix-vector multiplication computes a linear combination of columns:

$$
\begin{bmatrix} a & b \\ c & d \end{bmatrix}
\begin{bmatrix} x \\ y \end{bmatrix}
= x \begin{bmatrix} a \\ c \end{bmatrix}
+ y \begin{bmatrix} b \\ d \end{bmatrix}
= \begin{bmatrix} ax + by \\ cx + dy \end{bmatrix}
$$

Because every output $Mv$ is a linear combination of $M$'s columns, all possible outputs form the span of those columns (the **column space**). The dimension of that output space is the **rank** of the matrix — for example, a transformation that squishes all of 2D space onto a 1D line has **rank 1**.

## Matrix Multiplication as Composition

Matrix multiplication is the composition of linear transformations: $(AB)x = Cx$. It is applied right to left — apply $B$ first, then $A$, so $A(B(x)) = (AB)x$.

Let $A = [a_1\;\; a_2]$ and $B = [b_1\;\; b_2]$, where $b_1$ and $b_2$ are where $B$ sends $\hat{\imath}$ and $\hat{\jmath}$. Tracking each basis vector through both transformations gives the columns of the composition matrix:

- $\hat{\imath} \to b_1 \to A b_1$ (first column of $AB$)
- $\hat{\jmath} \to b_2 \to A b_2$ (second column of $AB$)

Stacking them gives $C = AB = [A b_1\;\; A b_2]$. Matrix multiplication is not commutative in general ($AB \neq BA$), though it is associative ($(AB)C = A(BC)$).

![Matrix multiplication as composition: rotation B followed by shear A equals C = AB](/assets/images/linear-algebra/matrix-composition.svg)

## Dot Products and Duality

Algebraically, the dot product multiplies matching entries and sums them:

$$
[a, b, c] \cdot [e, f, g] = ae + bf + cg
$$

Geometrically, $u \cdot v$ is the signed length of the projection of $u$ onto $v$ multiplied by $\|v\|$, or vice versa ($u \cdot v = \|u\|\,\|v\|\cos\theta$):

- Positive when the vectors point in roughly the same direction (angle $< 90^\circ$).
- Negative when they point in opposing directions (angle $> 90^\circ$).
- Zero when they are perpendicular (orthogonal, $90^\circ$).
- Why is this symmetric — why does projecting $u$ onto $v$ give the same result as projecting $v$ onto $u$?
    - If two vectors have equal length, symmetry is immediate across the line bisecting them. Scaling one vector breaks that symmetry, but scales the dot product linearly:

![Scaling one vector breaks symmetry linearly in the dot product](/assets/images/linear-algebra/projection-symmetry.svg)

### Duality: Connecting the Algebraic and Geometric Views

Consider a linear transformation from 2D vectors to 1D scalars ($\mathbb{R}^2 \to \mathbb{R}$). Since each basis vector lands on a single number, the transformation is encoded by a $1 \times 2$ matrix $[u_1\;\; u_2]$ — and applying it looks identical to taking a dot product:

$$
\underbrace{\begin{bmatrix} u_1 & u_2 \end{bmatrix}}_{\text{Transform}}
\underbrace{\begin{bmatrix} x \\ y \end{bmatrix}}_{\text{Vector}}
= u_1 x + u_2 y
$$

This establishes a 1-to-1 correspondence (**duality**) between $1 \times 2$ linear transformations and 2D vectors. To see it geometrically, picture a copy of the 1D number line tilted along a unit vector $\hat{u}$:

![Number line tilted along unit vector u-hat](/assets/images/linear-algebra/unit-vector-number-line.svg)

Projecting 2D space onto that number line is a linear transformation $\mathbb{R}^2 \to \mathbb{R}$. By symmetry across the angle bisector between $\hat{\imath}$ and $\hat{u}$, projecting $\hat{\imath}$ onto $\hat{u}$ lands at the exact same distance as projecting $\hat{u}$ onto $\hat{\imath}$ — which is just $u_x$, the $x$-coordinate of $\hat{u}$ (and similarly $u_y$ for $\hat{\jmath}$). So the $1 \times 2$ projection matrix is simply $[u_x\;\; u_y]$:

![Symmetry showing where basis vectors i-hat and j-hat land when projected onto u-hat](/assets/images/linear-algebra/basis-projection-symmetry.svg)

Any linear transformation $\mathbb{R}^n \to \mathbb{R}$ is encoded by some $1 \times n$ matrix $[v_1\;\; \cdots\;\; v_n]$, so it always corresponds to taking the dot product with a unique **dual vector** $v$ — making a vector the physical embodiment of a linear transformation. Conversely, every vector $v$ has a dual interpretation as the linear transformation mapping any input vector $x$ to $v \cdot x$: projecting $x$ onto $v$ and scaling by $\|v\|$.

![Dual interpretation of vector v as the linear transformation x maps to v dot x: project x onto v, then scale by the length of v](/assets/images/linear-algebra/vector-dual-transform.svg)
