---
layout: post
title: "Three Equivalent Views of Matrix Multiplication"
date: 2026-12-23
description: "Inner products, linear combinations of columns/rows, and sums of rank-1 outer products."
---

*Prerequisite: [Linear Algebra Refresher](/blog/linear-algebra/) (span, linear transformations, composition, and duality).*

Consider matrix multiplication $C = AB$, where $A$ has shape $(M \times K)$, $B$ has shape $(K \times N)$, and $C$ has shape $(M \times N)$ — requiring $2MNK$ FLOPs ($MNK$ multiply-adds). There are three equivalent ways to compute and interpret $C$; they all produce the exact same matrix and simply reorder the $(i, j, k)$ loops.

## 1. Inner Products (Entry-by-Entry View)

Computes one output scalar at a time by taking the dot product of a row of $A$ with a column of $B$:

$$
C[i, j] = (\text{row } i \text{ of } A) \cdot (\text{col } j \text{ of } B) = \sum_{k} A[i, k]\, B[k, j]
$$

![View 1 Inner Product: row i of A dotted with column j of B produces single scalar entry c_i,j of C](/assets/images/three-views-matmul/view1-inner-product.svg)

This gives two ways to read a matrix $A$: **by columns** (where the $K$ basis vectors land in $\mathbb{R}^M$) or **by rows** (the $M$ coordinate functions):

- **By rows (connection to duality)**: A linear map $\mathbb{R}^K \to \mathbb{R}^M$ outputs $M$ coordinates — equivalently, $M$ separate scalar maps $\mathbb{R}^K \to \mathbb{R}$ stacked as $A$'s rows (evaluated on $B$'s $N$ columns for an $M \times N$ output).
- **Example**: For $A: \mathbb{R}^3 \to \mathbb{R}^2$ acting on any input $v \in \mathbb{R}^3$, row 1 ($r_1$) computes the first output coordinate $r_1 \cdot v$ and row 2 ($r_2$) computes the second $r_2 \cdot v$.

## 2. Linear Combinations of Columns (and Rows)

Instead of computing one scalar at a time, compute one entire column (or row) of $C$ at a time:

$$
\text{col } j \text{ of } C = A\, (\text{col } j \text{ of } B) = \sum_{k} B[k, j]\, (\text{col } k \text{ of } A)
$$

$$
\text{row } i \text{ of } C = (\text{row } i \text{ of } A)\, B = \sum_{k} A[i, k]\, (\text{row } k \text{ of } B)
$$

![View 2 Linear Combinations: each column j of C is a linear combination of A's columns weighted by column j of B](/assets/images/three-views-matmul/view2-linear-combination.svg)

- **Column view**: Each column of $C$ is a linear combination of $A$'s columns, weighted by the corresponding column of $B$.
- **Row view (symmetric)**: Each row of $C$ is a linear combination of $B$'s rows, weighted by the corresponding row of $A$.
- **Connection to composition**: Directly generalizes $AB = [A b_1 \;\; A b_2]$ — each column of $B$ tracks where a basis vector landed, and $A$ forms a linear combination of its columns using those coordinates.

## 3. Sum of Outer Products (Rank-1 View)

Rather than fixing an output row or column, step across the shared inner dimension $k$ and sum $K$ full-sized $(M \times N)$ matrices:

$$
C = \sum_{k} (\text{col } k \text{ of } A) \otimes (\text{row } k \text{ of } B) = \sum_{k} a_k b_k^T
$$

Unlike an **inner (dot) product** ($(1 \times K)$ row by $(K \times 1)$ column $\to$ scalar), an **outer product** $a_k b_k^T$ multiplies an $(M \times 1)$ column by a $(1 \times N)$ row to produce an $(M \times N)$ matrix.

![View 3 Sum of K Rank-1 Outer Products: C equals the sum over k of column k of A outer product row k of B](/assets/images/three-views-matmul/view3-outer-products.svg)

- **Why it equals View 1**: Entry $(i, j)$ of the $k$-th outer product is $A[i, k]\, B[k, j]$, so summing across $k$ gives the exact same $\sum_k A[i, k]\, B[k, j]$ — just updating the whole $M \times N$ grid one $k$-slice at a time.
- **Structure of one term**: Every column $j$ of $a_k b_k^T$ is $a_k$ scaled by $B[k, j]$ (and every row $i$ is $b_k^T$ scaled by $A[i, k]$):

$$
\begin{bmatrix} 2 \\ 3 \end{bmatrix}
\begin{bmatrix} 1 & 4 & -1 \end{bmatrix}
=
\begin{bmatrix}
2 & 8 & -2 \\
3 & 12 & -3
\end{bmatrix}
$$

- **Why each term is rank-1 (geometric view)**:
    - **Span**: All columns are multiples of $a_k$, so they are linearly dependent and span a 1D line (rank-1).
    - **Duality**: Acting on $x$, $(a_k b_k^T)x = (b_k \cdot x)\, a_k$ squishes input space to a 1D scalar measuring alignment with $b_k$, then scales $a_k$ along its 1D line (when $a = b = \hat{u}$, $\hat{u}\hat{u}^T$ is orthogonal projection onto $\hat{u}$).

![Geometric view of an outer product (a b^T)x: Step 1 squishes input x onto b to get scalar s = b dot x; Step 2 scales output direction a by s along a 1D line](/assets/images/three-views-matmul/outer-product-geometry.svg)

Put together, $C = AB$ builds a full linear transformation by summing $K$ of these 1D (rank-1) building blocks — each listening along $b_k$ and outputting along $a_k$.
