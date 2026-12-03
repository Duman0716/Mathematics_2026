# Exercise 7 – Using Properties Instead of Recomputing

## 1. Problem Statement

Suppose A is a 3×3 matrix satisfying

\[
\det(A)=-4.
\]

Compute

\[
\det(2A),\qquad
\det(A^T),\qquad
\det(A^2),\qquad
\det(-A).
\]

Justify each result using the appropriate determinant property.

## 2. Theoretical Background

We use four important determinant properties.

**Property 1: Scalar multiplication**

For an \(n\times n\) matrix,

\[
\det(cA)=c^n\det(A).
\]

This follows because multiplying a matrix by \(c\) multiplies each of its \(n\) rows by \(c\).

**Property 2: Transposition**

The determinant of a matrix equals the determinant of its transpose:

\[
\det(A^T)=\det(A).
\]

Transposition exchanges rows and columns but preserves the determinant.

**Property 3: Matrix multiplication**

For two square matrices of the same order,

\[
\det(AB)=\det(A)\det(B).
\]

In particular,

\[
\det(A^2)=\det(A)\det(A).
\]

**Property 4: Multiplication by -1**

For a 3×3 matrix,

\[
\det(-A)=(-1)^3\det(A).
\]

The exponent is three because the matrix has three rows.

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate \(\det(2A)\).**

Since A is a 3×3 matrix, scalar multiplication gives

\[
\det(2A)=2^3\det(A).
\]

Substitute the known determinant:

\[
\det(2A)=8(-4).
\]

Therefore,

\[
\boxed{\det(2A)=-32}.
\]

**Step 2: Calculate \(\det(A^T)\).**

Using the transpose property,

\[
\det(A^T)=\det(A).
\]

Since

\[
\det(A)=-4,
\]

we obtain

\[
\boxed{\det(A^T)=-4}.
\]

**Step 3: Calculate \(\det(A^2)\).**

Since \(A^2=AA\), the product property gives

\[
\det(A^2)=\det(AA).
\]

Therefore,

\[
\det(A^2)=\det(A)\det(A).
\]

Substitute:

\[
\det(A^2)=(-4)(-4).
\]

Thus,

\[
\boxed{\det(A^2)=16}.
\]

**Step 4: Calculate \(\det(-A)\).**

The scalar multiplication property gives

\[
\det(-A)=(-1)^3\det(A).
\]

Therefore,

\[
\det(-A)=-1(-4).
\]

Hence,

\[
\boxed{\det(-A)=4}.
\]

## 4. Verification and Consistency Checks

We can check the scalar multiplication results using the number of rows.

For \(2A\), all three rows are multiplied by 2. The total factor is

\[
2\cdot2\cdot2=8.
\]

Thus,

\[
8(-4)=-32.
\]

For \(-A\), all three rows are multiplied by -1. The total factor is

\[
(-1)(-1)(-1)=-1.
\]

Thus,

\[
(-1)(-4)=4.
\]

For \(A^2\), the determinant of a product equals the product of the determinants:

\[
(-4)(-4)=16.
\]

These checks agree with all calculated results.

## 5. Final Answer

\[
\boxed{\det(2A)=-32}
\]

\[
\boxed{\det(A^T)=-4}
\]

\[
\boxed{\det(A^2)=16}
\]

\[
\boxed{\det(-A)=4}
\]
