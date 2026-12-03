# Exercise 4 — Matrix Multiplication and Noncommutativity

## 1. Problem Statement

Given
\[
A=\begin{pmatrix}1&2\\0&1\end{pmatrix},\qquad
B=\begin{pmatrix}2&0\\3&1\end{pmatrix},
\]
compute \(AB\) and \(BA\). Determine whether \(AB=BA\), and explain noncommutativity.

## 2. Theoretical Background

For compatible matrices, an entry of a product is the dot product of a row of the first matrix and a column of the second:
\[
(AB)_{ij}=\sum_k a_{ik}b_{kj}.
\]
Matrix multiplication is associative, but in general it is not commutative: reversing the order can change the result. Unlike real-number multiplication, \(AB=BA\) is not guaranteed.

## 3. Detailed Step-by-Step Solution

### Step 1: Calculate \(AB\)

Use rows of \(A\) and columns of \(B\):
\[
AB=
\begin{pmatrix}
1\cdot2+2\cdot3&1\cdot0+2\cdot1\\
0\cdot2+1\cdot3&0\cdot0+1\cdot1
\end{pmatrix}
=
\begin{pmatrix}8&2\\3&1\end{pmatrix}.
\]

### Step 2: Calculate \(BA\)

Reverse the order and compute again:
\[
BA=
\begin{pmatrix}
2\cdot1+0\cdot0&2\cdot2+0\cdot1\\
3\cdot1+1\cdot0&3\cdot2+1\cdot1
\end{pmatrix}
=
\begin{pmatrix}2&4\\3&7\end{pmatrix}.
\]

### Step 3: Compare the products

The upper-left entries already differ: \(8\ne2\). Hence the matrices are not equal.

## 4. Verification and Consistency Checks

Check each product by row-column multiplication. For example, the first row of \(A\) dotted with the first column of \(B\) is \(1(2)+2(3)=8\), while the first row of \(B\) dotted with the first column of \(A\) is \(2(1)+0(0)=2\). The different results confirm that changing the order changes the product.

Both products are \(2\times2\), so the comparison is dimensionally valid.

## 5. Final Answer

\[
\boxed{AB=\begin{pmatrix}8&2\\3&1\end{pmatrix}},\qquad
\boxed{BA=\begin{pmatrix}2&4\\3&7\end{pmatrix}}
\]
\[
\boxed{AB\ne BA.}
\]

This example demonstrates noncommutativity: matrix multiplication depends on the order of the factors.
