# Exercise 15 – Combining Determinant Properties

## 1. Problem Statement

Let A and B be invertible 2×2 matrices satisfying

\[
\det(A)=-2,
\qquad
\det(B)=3.
\]

Without calculating the individual entries of the matrices, determine

\[
\det\left(B^{-1}A^TB\right).
\]

State the determinant properties used, in order, and explain why the factors involving B cancel.

## 2. Theoretical Background

We need three determinant properties.

**Property 1: Determinant of a product**

For square matrices of the same order,

\[
\det(XYZ)=\det(X)\det(Y)\det(Z).
\]

This follows by applying the product property repeatedly.

**Property 2: Determinant of an inverse**

For an invertible matrix,

\[
\det(B^{-1})=\frac{1}{\det(B)}.
\]

This follows from

\[
BB^{-1}=I
\]

and

\[
\det(I)=1.
\]

**Property 3: Determinant of a transpose**

For every square matrix,

\[
\det(A^T)=\det(A).
\]

These properties allow us to calculate the determinant without knowing any individual matrix entries.

## 3. Detailed Step-by-Step Solution

**Step 1: Apply the product property.**

We want to calculate

\[
\det(B^{-1}A^TB).
\]

Using the determinant of a product,

\[
\det(B^{-1}A^TB)
=
\det(B^{-1})\det(A^T)\det(B).
\]

**Step 2: Replace the determinant of the inverse.**

Since

\[
\det(B)=3,
\]

we have

\[
\det(B^{-1})=\frac{1}{3}.
\]

Therefore,

\[
\det(B^{-1}A^TB)
=
\frac13\det(A^T)\det(B).
\]

**Step 3: Apply the transpose property.**

Because transposition does not change the determinant,

\[
\det(A^T)=\det(A).
\]

Given that

\[
\det(A)=-2,
\]

we obtain

\[
\det(B^{-1}A^TB)
=
\frac13(-2)(3).
\]

**Step 4: Simplify the expression.**

First, multiply the determinant factors involving B:

\[
\frac13\cdot3=1.
\]

Thus,

\[
\det(B^{-1}A^TB)=1\cdot(-2).
\]

Therefore,

\[
\boxed{\det(B^{-1}A^TB)=-2}.
\]

## 4. Verification and Consistency Checks

We can verify the result by keeping the determinant factors grouped:

\[
\det(B^{-1}A^TB)
=
\frac{\det(A)}{\det(B)}\det(B).
\]

Since

\[
\det(B)=3\neq0,
\]

division is valid.

The two factors involving B cancel:

\[
\frac{\det(B)}{\det(B)}=1.
\]

Consequently,

\[
\det(B^{-1}A^TB)=\det(A).
\]

Since

\[
\det(A)=-2,
\]

the result is

\[
-2.
\]

This independent simplification confirms the calculation.

The invertibility assumption for B is essential because it guarantees that \(B^{-1}\) exists and that \(\det(B)\neq0\).

## 5. Final Answer

\[
\boxed{\det(B^{-1}A^TB)=-2}
\]

The determinant factors involving B cancel because

\[
\det(B^{-1})\det(B)
=
\frac{1}{\det(B)}\det(B)=1.
\]

Therefore, the determinant of the complete expression equals the determinant of A.
