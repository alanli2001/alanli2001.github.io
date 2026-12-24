---
layout: post
title: "Three Equivalent Views of Matrix Multiplication"
date: 2026-12-23
description: "Inner products, linear combinations of columns/rows, and sums of rank-1 outer products."
---

*Prerequisite: [Linear Algebra Refresher](/blog/linear-algebra/) (span, linear transformations, rank, composition, and duality).*

Consider matrix multiplication $C = AB$, where $A$ has shape $(M \times K)$, $B$ has shape $(K \times N)$, and $C$ has shape $(M \times N)$ — requiring $2MNK$ FLOPs ($MNK$ multiply-adds). There are three equivalent ways to compute and interpret $C$; they all produce the exact same matrix and simply reorder the $(i, j, k)$ loops.

## 1. Inner Products (Entry-by-Entry View)

Computes one output scalar at a time by taking the dot product of a row of $A$ with a column of $B$:

$$
C[i, j] = (\text{row } i \text{ of } A) \cdot (\text{col } j \text{ of } B) = \sum_{k} A[i, k]\, B[k, j]
$$

![View 1 Inner Product: row i of A dotted with column j of B produces single scalar entry c_i,j of C](/assets/images/three-views-matmul/view1-inner-product.svg)

- **Connection to duality (reading $A$ by rows)**: A linear map $\mathbb{R}^K \to \mathbb{R}^M$ outputs $M$ coordinates — equivalently, $M$ separate scalar maps $\mathbb{R}^K \to \mathbb{R}$ stacked as $A$'s rows (evaluated on $B$'s $N$ columns for an $M \times N$ output).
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

- **Column view (reading $A$ by columns)**: Each column of $C$ is a linear combination of $A$'s columns (where the $K$ basis vectors land in $\mathbb{R}^M$), weighted by the corresponding column of $B$.
- **Row view (symmetric)**: Each row of $C$ is a linear combination of $B$'s rows, weighted by the corresponding row of $A$.
- **Connection to composition**: Directly generalizes $AB = [A b_1 \;\; A b_2]$ — each column of $B$ tracks where a basis vector landed, and $A$ forms a linear combination of its columns using those coordinates.

## 3. Sum of Outer Products (Rank-1 View)

Views 1 and 2 build $C$ one output entry, column, or row at a time. View 3 loops over the shared inner dimension $k$ instead: at each step, multiply column $k$ of $A$ ($a_k$, $M \times 1$) by row $k$ of $B$ ($b_k^T$, $1 \times N$) to form a full $(M \times N)$ matrix, then sum all $K$ matrices together:

$$
C = \sum_{k} a_k \otimes b_k = \sum_{k} a_k b_k^T
$$

![View 3 Sum of K Rank-1 Outer Products: C equals the sum over k of column k of A outer product row k of B](/assets/images/three-views-matmul/view3-outer-products.svg)

Each term $M_k = a_k b_k^T$ is an **outer product** — the reverse order of a dot product, expanding two vectors into a matrix rather than collapsing them into a scalar. For example:

$$
M_k = a_k b_k^T = \begin{bmatrix} 2 \\ 3 \end{bmatrix}
\begin{bmatrix} 1 & 4 & -1 \end{bmatrix}
=
\begin{bmatrix}
2 & 8 & -2 \\
3 & 12 & -3
\end{bmatrix}
$$

- **Why this equals View 1**: Entry $(i, j)$ of $a_k b_k^T$ is simply $A[i, k]\, B[k, j]$. Adding all $K$ matrices entry-by-entry gives $\sum_k A[i, k]\, B[k, j]$ — the same sum as View 1, just accumulating the entire $M \times N$ grid one $k$-slice at a time.
- **Geometric meaning**: Every column of $M_k$ is just $a_k$ scaled by the corresponding entry of $b_k^T$, so all columns lie on the single 1D line spanned by $a_k$. Summing all $K$ rank-1 pieces puts every column of $C = AB$ inside $\text{span}(a_1, \dots, a_K)$, which immediately shows $\text{rank}(AB) \le K$.
