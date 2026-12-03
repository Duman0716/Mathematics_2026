# Exercise 8 – Determinant of a Product

## 1. Problem Statement

Let A and B be square matrices of the same order, with

\[
\det(A)=3,\qquad \det(B)=-5.
\]

Compute

\[
\det(AB),\qquad
\det(BA),
\]

and, if it exists,

\[
\det(A^{-1}B).
\]

Explain why the first two results are equal even though, in general,

\[
AB\neq BA.
\]

## 2. Theoretical Background

The determinant of a product of two square matrices of the same order satisfies

\[
\det(AB)=\det(A)\det(B).
\]

The determinant of a product is therefore determined by the determinants of its factors.

For an invertible matrix,

\[
\det(A^{-1})=\frac{1}{\det(A)}.
\]

This follows from the identity

\[
AA^{-1}=I
\]

and the fact that

\[
\det(I)=1.
\]

Also, matrix multiplication is generally not commutative:

\[
AB\neq BA.
\]

However, multiplication of real numbers is commutative, so

\[
\det(A)\det(B)=\det(B)\det(A).
\]

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate \(\det(AB)\).**

Apply the product property:

\[
\det(AB)=\det(A)\det(B).
\]

Substitute:

\[
\det(AB)=3(-5).
\]

Therefore,

\[
\boxed{\det(AB)=-15}.
\]

**Step 2: Calculate \(\det(BA)\).**

Again, apply the product property:

\[
\det(BA)=\det(B)\det(A).
\]

Substitute:

\[
\det(BA)=(-5)(3).
\]

Therefore,

\[
\boxed{\det(BA)=-15}.
\]

**Step 3: Determine whether \(A^{-1}\) exists.**

A matrix is invertible when its determinant is nonzero.

Since

\[
\det(A)=3\neq0,
\]

the inverse \(A^{-1}\) exists.

**Step 4: Calculate \(\det(A^{-1}B)\).**

Using the product property,

\[
\det(A^{-1}B)
=\det(A^{-1})\det(B).
\]

Since

\[
\det(A^{-1})=\frac{1}{\det(A)},
\]

we obtain

\[
\det(A^{-1}B)
=\frac{1}{3}(-5).
\]

Therefore,

\[
\boxed{\det(A^{-1}B)=-\frac{5}{3}}.
\]

## 4. Verification and Consistency Checks

The equality of the first two determinants follows directly from the commutativity of scalar multiplication:

\[
\det(AB)=\det(A)\det(B)
\]

and

\[
\det(BA)=\det(B)\det(A).
\]

Since

\[
3(-5)=(-5)(3),
\]

we have

\[
\det(AB)=\det(BA)=-15.
\]

This does not imply that \(AB=BA\). Two matrices can have the same determinant without having the same entries.

For the inverse calculation, we can also use

\[
\det(A^{-1})\det(A)=1.
\]

Indeed,

\[
\frac13\cdot3=1.
\]

This confirms that the inverse determinant is correct.

## 5. Final Answer

\[
\boxed{\det(AB)=-15}
\]

\[
\boxed{\det(BA)=-15}
\]

\[
\boxed{\det(A^{-1}B)=-\frac53}
\]

The first two determinants are equal because scalar multiplication is commutative, even though matrix multiplication is not generally commutative.
