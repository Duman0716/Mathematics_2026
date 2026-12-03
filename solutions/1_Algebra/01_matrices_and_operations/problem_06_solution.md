# Exercise 6 — Transpose

## 1. Problem Statement

Given

$$
A=\begin{pmatrix}1&2&3\\4&5&6\end{pmatrix},\qquad
B=\begin{pmatrix}1&0\\2&1\\-1&3\end{pmatrix},
$$

find the following:

1. The transpose of matrix $A$, denoted by $A^T$.
2. The transpose of matrix $B$, denoted by $B^T$.
3. The matrix product $AB$.
4. Verify the transpose identity $(AB)^T=B^TA^T$.

## 2. Theoretical Background and Concepts

The transpose interchanges rows and columns. If $A$ is an $m\times n$ matrix, then $A^T$ is an $n\times m$ matrix.

A key identity is

$$
(AB)^T=B^TA^T,
$$

where the order of the factors reverses.

## 3. Detailed Step-by-Step Solution

### A. Calculate the Transposes

The transpose of matrix $A$ is

$$
A^T=\begin{pmatrix}
1&4\\
2&5\\
3&6
\end{pmatrix}.
$$

The transpose of matrix $B$ is

$$
B^T=\begin{pmatrix}
1&2&-1\\
0&1&3
\end{pmatrix}.
$$

### B. Calculate $AB$

Since $A$ is $2\times3$ and $B$ is $3\times2$, the product $AB$ is defined and has size $2\times2$.

$$
AB=\begin{pmatrix}
1(1)+2(2)+3(-1)&1(0)+2(1)+3(3)\\
4(1)+5(2)+6(-1)&4(0)+5(1)+6(3)
\end{pmatrix}
$$

$$
=\boxed{
\begin{pmatrix}
2&11\\
8&23
\end{pmatrix}
}.
$$

### C. Calculate $(AB)^T$

Taking the transpose of the product,

$$
(AB)^T=
\begin{pmatrix}
2&8\\
11&23
\end{pmatrix}.
$$

### D. Verify $B^TA^T$

Now calculate the other side:

$$
B^TA^T=
\begin{pmatrix}
1&2&-1\\
0&1&3
\end{pmatrix}
\begin{pmatrix}
1&4\\
2&5\\
3&6
\end{pmatrix}.
$$

$$
=
\begin{pmatrix}
1+4-3&4+10-6\\
0+2+9&0+5+18
\end{pmatrix}
$$

$$
=
\begin{pmatrix}
2&8\\
11&23
\end{pmatrix}.
$$

Therefore,

$$
(AB)^T=B^TA^T.
$$

## 4. Verification and Consistency Checks

Both sides equal

$$
\begin{pmatrix}
2&8\\
11&23
\end{pmatrix}.
$$

The dimensions also agree:

- $AB$ is $2\times2$, so its transpose is $2\times2$.
- $B^T$ is $2\times3$.
- $A^T$ is $3\times2$.
- Therefore, $B^TA^T$ is $2\times2$.

Both the numerical results and the matrix dimensions confirm the transpose identity.

## 5. Final Answer

$$
\boxed{
A^T=\begin{pmatrix}
1&4\\
2&5\\
3&6
\end{pmatrix}
}
$$

$$
\boxed{
B^T=\begin{pmatrix}
1&2&-1\\
0&1&3
\end{pmatrix}
}
$$

$$
\boxed{
AB=\begin{pmatrix}
2&11\\
8&23
\end{pmatrix}
}
$$

Finally,

$$
\boxed{
(AB)^T=B^TA^T=
\begin{pmatrix}
2&8\\
11&23
\end{pmatrix}
}
$$
