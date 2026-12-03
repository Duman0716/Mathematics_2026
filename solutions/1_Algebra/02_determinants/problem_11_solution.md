# Exercise 11 – Shortening the Calculation with Row Operations

## 1. Problem Statement

Compute the determinant

\[
A=
\begin{pmatrix}
1&2&3\\
1&3&4\\
1&4&6
\end{pmatrix}
\]

by first performing row operations that create as many zeros as possible.

State which operations preserve the determinant.

## 2. Theoretical Background

The determinant remains unchanged when a multiple of one row is added to another row.

The operation is written as

\[
R_i\leftarrow R_i+cR_j.
\]

Therefore,

\[
\det(B)=\det(A).
\]

This property is useful for simplifying a matrix into an upper triangular form or creating zeros that make cofactor expansion easier.

Once a matrix is triangular, its determinant can be calculated by multiplying its diagonal entries.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the original matrix.**

\[
A=
\begin{pmatrix}
1&2&3\\
1&3&4\\
1&4&6
\end{pmatrix}.
\]

The first column contains three entries equal to one.

We can simplify the matrix by eliminating the entries below the first entry.

**Step 2: Eliminate the first entry of the second row.**

Perform

\[
R_2\leftarrow R_2-R_1.
\]

Calculate:

\[
(1,3,4)-(1,2,3)=(0,1,1).
\]

**Step 3: Eliminate the first entry of the third row.**

Perform

\[
R_3\leftarrow R_3-R_1.
\]

Calculate:

\[
(1,4,6)-(1,2,3)=(0,2,3).
\]

The resulting matrix is

\[
B=
\begin{pmatrix}
1&2&3\\
0&1&1\\
0&2&3
\end{pmatrix}.
\]

Both operations are row replacement operations, so neither changes the determinant:

\[
\det(A)=\det(B).
\]

**Step 4: Calculate the determinant.**

Expand along the first column:

\[
\det(B)=
1\begin{vmatrix}
1&1\\
2&3
\end{vmatrix}.
\]

Using the 2×2 formula,

\[
\det(B)=(1)(3)-(1)(2).
\]

Therefore,

\[
\det(B)=3-2=1.
\]

Hence,

\[
\boxed{\det(A)=1}.
\]

## 4. Verification and Consistency Checks

We can check the result using cofactor expansion on the original matrix:

\[
\det(A)=
1\begin{vmatrix}3&4\\4&6\end{vmatrix}
-2\begin{vmatrix}1&4\\1&6\end{vmatrix}
+3\begin{vmatrix}1&3\\1&4\end{vmatrix}.
\]

Calculate:

\[
\begin{vmatrix}3&4\\4&6\end{vmatrix}
=18-16=2,
\]

\[
\begin{vmatrix}1&4\\1&6\end{vmatrix}
=6-4=2,
\]

\[
\begin{vmatrix}1&3\\1&4\end{vmatrix}
=4-3=1.
\]

Substitute:

\[
\det(A)=1(2)-2(2)+3(1).
\]

\[
\det(A)=2-4+3=1.
\]

The direct calculation confirms the result.

## 5. Final Answer

\[
\boxed{\det(A)=1}
\]

The operations

\[
R_2\leftarrow R_2-R_1,
\qquad
R_3\leftarrow R_3-R_1
\]

do not change the determinant because they add multiples of one row to another.
