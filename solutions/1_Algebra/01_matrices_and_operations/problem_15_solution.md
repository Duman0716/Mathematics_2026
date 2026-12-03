# Exercise 15 — Associativity of Multiplication and Different Calculation Paths

## 1. Problem Statement

Given

$$
A=
\begin{pmatrix}
1&2&0\\
0&1&1
\end{pmatrix},
\quad
B=
\begin{pmatrix}
1&0\\
2&1\\
-1&3
\end{pmatrix},
\quad
C=
\begin{pmatrix}
2&1\\
0&-1
\end{pmatrix},
$$

complete the following tasks:

1. Compute $(AB)C$.
2. Compute $A(BC)$.
3. Compare the two results and explain the associativity of matrix multiplication.
4. Compare the computational costs of the two calculation paths in terms of scalar multiplications.

## 2. Theoretical Background and Concepts

Matrix multiplication is associative:

$$
(AB)C=A(BC)
$$

whenever the products are defined.

Associativity allows the grouping of factors to change without changing their order or the final result. Different groupings can involve different intermediate calculations and therefore different computational costs.

Using the standard row-by-column multiplication algorithm, multiplying an $m\times n$ matrix by an $n\times p$ matrix requires $mnp$ scalar multiplications.

## 3. Detailed Step-by-Step Solution

### A. Calculate $(AB)C$

First, calculate $AB$:

$$
\begin{aligned}
AB
&=
\begin{pmatrix}
1(1)+2(2)+0(-1)&1(0)+2(1)+0(3)\\
0(1)+1(2)+1(-1)&0(0)+1(1)+1(3)
\end{pmatrix}\\[6pt]
&=
\begin{pmatrix}
5&2\\
1&4
\end{pmatrix}.
\end{aligned}
$$

Next, calculate each entry of $(AB)C$ as a row-column dot product:

$$
\begin{aligned}
((AB)C)_{11}&=5\cdot2+2\cdot0=10,\\
((AB)C)_{12}&=5\cdot1+2\cdot(-1)=3,\\
((AB)C)_{21}&=1\cdot2+4\cdot0=2,\\
((AB)C)_{22}&=1\cdot1+4\cdot(-1)=-3.
\end{aligned}
$$

Therefore,

$$
\begin{aligned}
(AB)C
&=
\begin{pmatrix}
5&2\\
1&4
\end{pmatrix}
\begin{pmatrix}
2&1\\
0&-1
\end{pmatrix}\\[6pt]
&=
\boxed{
\begin{pmatrix}
10&3\\
2&-3
\end{pmatrix}
}.
\end{aligned}
$$

### B. Calculate $A(BC)$

First, calculate $BC$:

$$
BC=
\begin{pmatrix}
1&0\\
2&1\\
-1&3
\end{pmatrix}
\begin{pmatrix}
2&1\\
0&-1
\end{pmatrix}.
$$

Calculate its six entries:

$$
\begin{aligned}
(BC)_{11}&=1\cdot2+0\cdot0=2,
&
(BC)_{12}&=1\cdot1+0\cdot(-1)=1,\\
(BC)_{21}&=2\cdot2+1\cdot0=4,
&
(BC)_{22}&=2\cdot1+1\cdot(-1)=1,\\
(BC)_{31}&=(-1)\cdot2+3\cdot0=-2,
&
(BC)_{32}&=(-1)\cdot1+3\cdot(-1)=-4.
\end{aligned}
$$

Thus,

$$
BC=
\begin{pmatrix}
2&1\\
4&1\\
-2&-4
\end{pmatrix}.
$$

Then, calculate $A(BC)$:

$$
A(BC)=
\begin{pmatrix}
1&2&0\\
0&1&1
\end{pmatrix}
\begin{pmatrix}
2&1\\
4&1\\
-2&-4
\end{pmatrix}.
$$

Calculate each entry by taking a row of $A$ dotted with a column of $BC$:

$$
\begin{aligned}
(A(BC))_{11}
&=1\cdot2+2\cdot4+0\cdot(-2)=10,\\
(A(BC))_{12}
&=1\cdot1+2\cdot1+0\cdot(-4)=3,\\
(A(BC))_{21}
&=0\cdot2+1\cdot4+1\cdot(-2)=2,\\
(A(BC))_{22}
&=0\cdot1+1\cdot1+1\cdot(-4)=-3.
\end{aligned}
$$

Therefore,

$$
\begin{aligned}
A(BC)
&=
\begin{pmatrix}
1&2&0\\
0&1&1
\end{pmatrix}
\begin{pmatrix}
2&1\\
4&1\\
-2&-4
\end{pmatrix}\\[6pt]
&=
\boxed{
\begin{pmatrix}
10&3\\
2&-3
\end{pmatrix}
}.
\end{aligned}
$$

## 4. Verification and Consistency Checks

Both calculation paths give the same $2\times2$ matrix:

$$
(AB)C=A(BC)=
\begin{pmatrix}
10&3\\
2&-3
\end{pmatrix}.
$$

The intermediate dimensions are valid:

- $AB$ is a $2\times2$ matrix, so $(AB)C$ is also $2\times2$.
- $BC$ is a $3\times2$ matrix, so $A(BC)$ is also $2\times2$.

Associativity allows the grouping to change, but it does not allow the order of the factors to change.

### Computational Cost Comparison

For the standard row-by-column algorithm, multiplying an $m\times n$ matrix by an $n\times p$ matrix requires $mnp$ scalar multiplications.

**First path: $(AB)C$**

- Multiplying $A_{2\times3}$ by $B_{3\times2}$ requires

  $$
  2\cdot3\cdot2=12
  $$

  scalar multiplications.

- Multiplying the resulting $2\times2$ matrix by $C_{2\times2}$ requires

  $$
  2\cdot2\cdot2=8
  $$

  scalar multiplications.

- **Total:**

  $$
  12+8=\boxed{20}
  $$

**Second path: $A(BC)$**

- Multiplying $B_{3\times2}$ by $C_{2\times2}$ requires

  $$
  3\cdot2\cdot2=12
  $$

  scalar multiplications.

- Multiplying $A_{2\times3}$ by the resulting $3\times2$ matrix requires

  $$
  2\cdot3\cdot2=12
  $$

  scalar multiplications.

- **Total:**

  $$
  12+12=\boxed{24}
  $$

Thus, both groupings give the same answer, but $(AB)C$ is more efficient for these matrix dimensions: it requires 20 rather than 24 scalar multiplications.

This comparison counts scalar multiplications only; scalar additions are not included.

## 5. Final Answer

$$
\boxed{
(AB)C=A(BC)=
\begin{pmatrix}
10&3\\
2&-3
\end{pmatrix}
}
$$

Matrix multiplication is associative, so changing the grouping does not change the result. However, choosing a suitable grouping can reduce the computational cost.
