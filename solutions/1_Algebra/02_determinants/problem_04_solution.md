# Exercise 4 – Triangular Matrix

## 1. Problem Statement

Compute the determinant of the following upper triangular matrix without expanding it:

\[
A=
\begin{pmatrix}
2&4&1\\
0&-3&5\\
0&0&7
\end{pmatrix}.
\]

State the general rule for calculating the determinant of a triangular matrix and explain why it applies to this example.

## 2. Theoretical Background

A square matrix is called upper triangular if all entries below its main diagonal are zero.

Similarly, a matrix is lower triangular if all entries above its main diagonal are zero.

An important determinant property states that the determinant of any triangular matrix is equal to the product of its diagonal entries.

For an \(n\times n\) triangular matrix,

\[
\det(A)=a_{11}a_{22}\cdots a_{nn}.
\]

This property follows from the permutation formula for determinants: in a triangular matrix, all nonzero contributions reduce to the product of the diagonal entries.

## 3. Detailed Step-by-Step Solution

**Step 1: Identify the diagonal entries.**

The given matrix is

\[
A=
\begin{pmatrix}
2&4&1\\
0&-3&5\\
0&0&7
\end{pmatrix}.
\]

Its main diagonal entries are

\[
a_{11}=2,\qquad a_{22}=-3,\qquad a_{33}=7.
\]

**Step 2: Apply the triangular matrix property.**

Since A is upper triangular, its determinant is the product of its diagonal entries:

\[
\det(A)=2\cdot(-3)\cdot7.
\]

First, multiply the first two entries:

\[
2\cdot(-3)=-6.
\]

Then multiply by the third entry:

\[
-6\cdot7=-42.
\]

Therefore,

\[
\boxed{\det(A)=-42}.
\]

## 4. Verification and Consistency Checks

We can verify the result using cofactor expansion along the first column.

Because the entries below the first diagonal entry are zero,

\[
\det(A)=
2\begin{vmatrix}
-3&5\\
0&7
\end{vmatrix}.
\]

The remaining 2×2 matrix is also triangular. Its determinant is

\[
(-3)(7)-(5)(0)=-21.
\]

Therefore,

\[
\det(A)=2(-21)=-42.
\]

This confirms the result.

## 5. Final Answer

\[
\boxed{\det(A)=-42}
\]

**General rule:**

The determinant of any upper or lower triangular square matrix equals the product of all entries on its main diagonal.

\[
\boxed{\det(A)=\prod_{i=1}^{n}a_{ii}}
\]
