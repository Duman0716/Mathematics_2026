# Exercise 13 – Determinant by Elimination

## 1. Problem Statement

Compute the determinant of

\[
A=
\begin{pmatrix}
1&2&3\\
2&5&7\\
1&0&2
\end{pmatrix}
\]

using Gaussian elimination.

Record the effect of every row operation on the determinant and explain how the final result is obtained.

## 2. Theoretical Background

Gaussian elimination simplifies a matrix by transforming it into an upper triangular form.

The determinant of a triangular matrix equals the product of its diagonal entries.

Three row operations must be distinguished:

1. Swapping two rows changes the sign of the determinant.
2. Multiplying a row by a scalar multiplies the determinant by that scalar.
3. Adding a multiple of one row to another does not change the determinant.

In this exercise, we will only use the third operation. Therefore, the determinant remains unchanged throughout elimination.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the original matrix.**

\[
A=
\begin{pmatrix}
1&2&3\\
2&5&7\\
1&0&2
\end{pmatrix}.
\]

Our objective is to create zeros below the main diagonal.

**Step 2: Eliminate the first entry of the second row.**

Perform

\[
R_2\leftarrow R_2-2R_1.
\]

Calculate:

\[
(2,5,7)-2(1,2,3)
\]

\[
=(2,5,7)-(2,4,6)
\]

\[
=(0,1,1).
\]

The matrix becomes

\[
\begin{pmatrix}
1&2&3\\
0&1&1\\
1&0&2
\end{pmatrix}.
\]

This operation does not change the determinant.

**Step 3: Eliminate the first entry of the third row.**

Perform

\[
R_3\leftarrow R_3-R_1.
\]

Calculate:

\[
(1,0,2)-(1,2,3)
\]

\[
=(0,-2,-1).
\]

The matrix becomes

\[
\begin{pmatrix}
1&2&3\\
0&1&1\\
0&-2&-1
\end{pmatrix}.
\]

Again, the determinant remains unchanged.

**Step 4: Eliminate the second entry of the third row.**

Perform

\[
R_3\leftarrow R_3+2R_2.
\]

Calculate:

\[
(0,-2,-1)+2(0,1,1)
\]

\[
=(0,-2,-1)+(0,2,2)
\]

\[
=(0,0,1).
\]

The final upper triangular matrix is

\[
U=
\begin{pmatrix}
1&2&3\\
0&1&1\\
0&0&1
\end{pmatrix}.
\]

This operation also preserves the determinant.

Consequently,

\[
\det(A)=\det(U).
\]

**Step 5: Calculate the determinant of the triangular matrix.**

Multiply the diagonal entries:

\[
\det(U)=1\cdot1\cdot1.
\]

Therefore,

\[
\boxed{\det(A)=1}.
\]

## 4. Verification and Consistency Checks

We can verify the result using cofactor expansion along the first row of the original matrix:

\[
\det(A)=
1\begin{vmatrix}5&7\\0&2\end{vmatrix}
-2\begin{vmatrix}2&7\\1&2\end{vmatrix}
+3\begin{vmatrix}2&5\\1&0\end{vmatrix}.
\]

Calculate each minor:

\[
\begin{vmatrix}5&7\\0&2\end{vmatrix}
=10,
\]

\[
\begin{vmatrix}2&7\\1&2\end{vmatrix}
=4-7=-3,
\]

\[
\begin{vmatrix}2&5\\1&0\end{vmatrix}
=0-5=-5.
\]

Substitute:

\[
\det(A)=10-2(-3)+3(-5).
\]

\[
\det(A)=10+6-15.
\]

\[
\det(A)=1.
\]

The result agrees with Gaussian elimination.

## 5. Final Answer

\[
\boxed{\det(A)=1}
\]

All three row operations were of the form

\[
R_i\leftarrow R_i+cR_j.
\]

Therefore, none of them changed the determinant.
