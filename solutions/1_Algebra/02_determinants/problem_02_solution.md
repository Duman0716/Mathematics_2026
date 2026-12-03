# Exercise 2 – Determinant of a 3×3 Matrix

## 1. Problem Statement

Given

\[
A=
\begin{pmatrix}
1&2&-1\\
0&3&4\\
2&1&5
\end{pmatrix},
\]

compute \(\det(A)\) using Sarrus' rule.

Then perform one independent check using a determinant property.

## 2. Theoretical Background

For a 3×3 matrix

\[
A=
\begin{pmatrix}
a&b&c\\
d&e&f\\
g&h&i
\end{pmatrix},
\]

Sarrus' rule gives

\[
\det(A)=aei+bfg+cdh-ceg-bdi-afh.
\]

The rule consists of adding the products of the three diagonals moving downward to the right and subtracting the products of the three diagonals moving upward to the right.

This rule is specifically applicable to 3×3 matrices.

## 3. Detailed Step-by-Step Solution

**Step 1: Identify the matrix entries.**

\[
A=
\begin{pmatrix}
1&2&-1\\
0&3&4\\
2&1&5
\end{pmatrix}.
\]

Thus,

\[
a=1,\ b=2,\ c=-1,
\]

\[
d=0,\ e=3,\ f=4,
\]

\[
g=2,\ h=1,\ i=5.
\]

**Step 2: Apply Sarrus' rule.**

The positive diagonal products are

\[
aei=(1)(3)(5)=15,
\]

\[
bfg=(2)(4)(2)=16,
\]

\[
cdh=(-1)(0)(1)=0.
\]

Their sum is

\[
15+16+0=31.
\]

The negative diagonal products are

\[
ceg=(-1)(3)(2)=-6,
\]

\[
bdi=(2)(0)(5)=0,
\]

\[
afh=(1)(4)(1)=4.
\]

Their sum is

\[
-6+0+4=-2.
\]

Therefore,

\[
\det(A)=31-(-2).
\]

Hence,

\[
\boxed{\det(A)=33}.
\]

**Step 3: Explain the result.**

The determinant is positive and nonzero. Therefore, the matrix is invertible.

## 4. Verification and Consistency Checks

We can verify the determinant using cofactor expansion along the first row.

The cofactor expansion formula is

\[
\det(A)=
a_{11}M_{11}
-a_{12}M_{12}
+a_{13}M_{13},
\]

where each minor is the determinant obtained by deleting the corresponding row and column.

Thus,

\[
\det(A)=
1\begin{vmatrix}3&4\\1&5\end{vmatrix}
-2\begin{vmatrix}0&4\\2&5\end{vmatrix}
+(-1)\begin{vmatrix}0&3\\2&1\end{vmatrix}.
\]

Calculate the minors:

\[
\begin{vmatrix}3&4\\1&5\end{vmatrix}
=15-4=11,
\]

\[
\begin{vmatrix}0&4\\2&5\end{vmatrix}
=0-8=-8,
\]

\[
\begin{vmatrix}0&3\\2&1\end{vmatrix}
=0-6=-6.
\]

Substitute:

\[
\det(A)=11-2(-8)+(-1)(-6).
\]

\[
\det(A)=11+16+6=33.
\]

Both methods produce the same result.

## 5. Final Answer

\[
\boxed{\det(A)=33}
\]

The determinant is nonzero, so A is invertible.
