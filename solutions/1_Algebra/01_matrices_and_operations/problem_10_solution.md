# Exercise 10 — Columns of a Matrix Product

## 1. Problem Statement

Given
\[
A=\begin{pmatrix}1&2&0\\0&1&1\end{pmatrix},\qquad
B=\begin{pmatrix}1&2\\-1&0\\3&1\end{pmatrix},
\]
let \(b_1,b_2\) be the columns of \(B\). Compute \(Ab_1\), \(Ab_2\), and \(AB\). Explain why the columns of \(AB\) are precisely \(Ab_1\) and \(Ab_2\).

## 2. Theoretical Background

If \(B\) has columns \(b_1,\ldots,b_k\), matrix multiplication acts on each column:
\[
AB=A\begin{pmatrix}b_1&\cdots&b_k\end{pmatrix}
=\begin{pmatrix}Ab_1&\cdots&Ab_k\end{pmatrix}.
\]
This follows from the definition of matrix multiplication: the \(j\)-th column of \(AB\) is obtained by multiplying \(A\) by the \(j\)-th column of \(B\).

## 3. Detailed Step-by-Step Solution

### Step 1: Identify the columns of \(B\)

\[
b_1=\begin{pmatrix}1\\-1\\3\end{pmatrix},\qquad
b_2=\begin{pmatrix}2\\0\\1\end{pmatrix}.
\]

### Step 2: Calculate \(Ab_1\)

\[
Ab_1=
\begin{pmatrix}1&2&0\\0&1&1\end{pmatrix}
\begin{pmatrix}1\\-1\\3\end{pmatrix}
=
\begin{pmatrix}
1(1)+2(-1)+0(3)\\
0(1)+1(-1)+1(3)
\end{pmatrix}
=
\begin{pmatrix}-1\\2\end{pmatrix}.
\]

### Step 3: Calculate \(Ab_2\)

\[
Ab_2=
\begin{pmatrix}1&2&0\\0&1&1\end{pmatrix}
\begin{pmatrix}2\\0\\1\end{pmatrix}
=
\begin{pmatrix}
1(2)+2(0)+0(1)\\
0(2)+1(0)+1(1)
\end{pmatrix}
=
\begin{pmatrix}2\\1\end{pmatrix}.
\]

### Step 4: Assemble the product

The columns of \(AB\) are the two vectors just calculated:
\[
AB=\begin{pmatrix}-1&2\\2&1\end{pmatrix}.
\]

## 4. Verification and Consistency Checks

Compute the product directly by row-column multiplication:
\[
AB=
\begin{pmatrix}
1(1)+2(-1)+0(3)&1(2)+2(0)+0(1)\\
0(1)+1(-1)+1(3)&0(2)+1(0)+1(1)
\end{pmatrix}
=
\begin{pmatrix}-1&2\\2&1\end{pmatrix}.
\]
This agrees with the matrix assembled from \(Ab_1\) and \(Ab_2\). The dimensions are also consistent: a \(2\times3\) matrix times a \(3\times2\) matrix gives a \(2\times2\) matrix with two columns.

## 5. Final Answer

\[
\boxed{Ab_1=\begin{pmatrix}-1\\2\end{pmatrix}},\qquad
\boxed{Ab_2=\begin{pmatrix}2\\1\end{pmatrix}}
\]
\[
\boxed{AB=\begin{pmatrix}-1&2\\2&1\end{pmatrix}
=\begin{pmatrix}Ab_1&Ab_2\end{pmatrix}.}
\]
