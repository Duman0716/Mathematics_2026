# Exercise 6 — Transpose

## 1. Problem Statement

Given
\[
A=\begin{pmatrix}1&2&3\\4&5&6\end{pmatrix},\qquad
B=\begin{pmatrix}1&0\\2&1\\-1&3\end{pmatrix},
\]
compute \(A^T\), \(B^T\), and \(AB\). Verify that \((AB)^T=B^TA^T\).

## 2. Theoretical Background

The transpose of a matrix is obtained by interchanging its rows and columns. Thus an \(m\times n\) matrix becomes an \(n\times m\) matrix, with
\[
(A^T)_{ij}=a_{ji}.
\]
For compatible matrices, the transpose of a product reverses the order:
\[
(AB)^T=B^TA^T.
\]
The reversal is necessary because the row-column roles in a product are interchanged when the result is transposed.

## 3. Detailed Step-by-Step Solution

### Step 1: Transpose \(A\)

The two rows of \(A\) become columns:
\[
A^T=\begin{pmatrix}1&4\\2&5\\3&6\end{pmatrix}.
\]

### Step 2: Transpose \(B\)

The three rows of \(B\) become columns:
\[
B^T=\begin{pmatrix}1&2&-1\\0&1&3\end{pmatrix}.
\]

### Step 3: Calculate \(AB\)

The dimensions are \(2\times3\) and \(3\times2\), so \(AB\) is \(2\times2\):
\[
AB=
\begin{pmatrix}
1(1)+2(2)+3(-1)&1(0)+2(1)+3(3)\\
4(1)+5(2)+6(-1)&4(0)+5(1)+6(3)
\end{pmatrix}
=
\begin{pmatrix}2&11\\8&23\end{pmatrix}.
\]

### Step 4: Transpose the product

\[
(AB)^T=\begin{pmatrix}2&8\\11&23\end{pmatrix}.
\]

### Step 5: Calculate \(B^TA^T\)

\[
B^TA^T=
\begin{pmatrix}1&2&-1\\0&1&3\end{pmatrix}
\begin{pmatrix}1&4\\2&5\\3&6\end{pmatrix}.
\]
Its entries are
\[
\begin{pmatrix}
1(1)+2(2)+(-1)(3)&1(4)+2(5)+(-1)(6)\\
0(1)+1(2)+3(3)&0(4)+1(5)+3(6)
\end{pmatrix}
=
\begin{pmatrix}2&8\\11&23\end{pmatrix}.
\]

## 4. Verification and Consistency Checks

The two independently computed matrices are
\[
(AB)^T=\begin{pmatrix}2&8\\11&23\end{pmatrix}
=B^TA^T.
\]
They agree entry by entry. Dimensions also agree: \(AB\) is \(2\times2\), so its transpose is \(2\times2\); \(B^T\) is \(2\times3\) and \(A^T\) is \(3\times2\), giving a \(2\times2\) product.

## 5. Final Answer

\[
\boxed{A^T=\begin{pmatrix}1&4\\2&5\\3&6\end{pmatrix}},\quad
\boxed{B^T=\begin{pmatrix}1&2&-1\\0&1&3\end{pmatrix}}
\]
\[
\boxed{AB=\begin{pmatrix}2&11\\8&23\end{pmatrix}},\qquad
\boxed{(AB)^T=B^TA^T=\begin{pmatrix}2&8\\11&23\end{pmatrix}}.
\]
