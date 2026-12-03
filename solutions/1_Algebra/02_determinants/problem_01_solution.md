# Exercise 1 – Determinant of a 2×2 Matrix

## 1. Problem Statement

Compute the determinants of the following matrices:

\[
A=\begin{pmatrix}3&-2\\5&4\end{pmatrix},
\qquad
B=\begin{pmatrix}1&7\\2&14\end{pmatrix}.
\]

Determine which matrix is invertible and justify the answer.

## 2. Theoretical Background

For a square matrix of order two,

\[
M=\begin{pmatrix}a&b\\c&d\end{pmatrix},
\]

the determinant is defined as

\[
\det(M)=ad-bc.
\]

The determinant measures the signed area-scaling factor of the corresponding linear transformation.

A square matrix is invertible if and only if its determinant is nonzero:

\[
M\text{ is invertible}\iff\det(M)\neq0.
\]

If the determinant is zero, the rows or columns are linearly dependent, so the matrix cannot have an inverse.

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate the determinant of matrix A.**

We identify the entries:

\[
a=3,\quad b=-2,\quad c=5,\quad d=4.
\]

Using the determinant formula,

\[
\det(A)=ad-bc.
\]

Substitute the entries:

\[
\det(A)=(3)(4)-(-2)(5).
\]

Calculate each product:

\[
\det(A)=12-(-10).
\]

Therefore,

\[
\boxed{\det(A)=22}.
\]

**Step 2: Calculate the determinant of matrix B.**

The entries are:

\[
a=1,\quad b=7,\quad c=2,\quad d=14.
\]

Applying the same formula,

\[
\det(B)=ad-bc.
\]

Substitution gives

\[
\det(B)=(1)(14)-(7)(2).
\]

Thus,

\[
\det(B)=14-14.
\]

Therefore,

\[
\boxed{\det(B)=0}.
\]

**Step 3: Determine invertibility.**

For matrix A,

\[
\det(A)=22\neq0.
\]

Consequently, A is invertible.

For matrix B,

\[
\det(B)=0.
\]

Consequently, B is not invertible.

The dependence can also be observed directly because the second row is twice the first row:

\[
(2,14)=2(1,7).
\]

Therefore, the rows of B are linearly dependent.

## 4. Verification and Consistency Checks

We can verify the results using the inverse criterion.

For A, the inverse exists because its determinant is nonzero. Explicitly,

\[
A^{-1}=\frac{1}{22}
\begin{pmatrix}
4&2\\
-5&3
\end{pmatrix}.
\]

The formula for the inverse of a 2×2 matrix is valid because the determinant is 22.

For B, the rows are proportional, meaning that the matrix has rank one rather than two. Its columns are also linearly dependent.

This confirms that its determinant must be zero and that no inverse exists.

## 5. Final Answer

\[
\boxed{\det(A)=22}
\]

\[
\boxed{\det(B)=0}
\]

Therefore:

- Matrix A is invertible.
- Matrix B is not invertible because its determinant is zero.
