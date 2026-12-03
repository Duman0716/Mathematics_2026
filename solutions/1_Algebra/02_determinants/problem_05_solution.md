# Exercise 5 – Row Operations

## 1. Problem Statement

Given

\[
A=
\begin{pmatrix}
1&2&3\\
2&1&0\\
-1&4&2
\end{pmatrix},
\]

calculate its determinant by simplifying the matrix using elementary row operations.

At every step, indicate whether the determinant changes and explain why.

## 2. Theoretical Background

There are three elementary row operations and their effects on determinants are different.

**Operation 1: Interchanging two rows**

\[
R_i\leftrightarrow R_j
\]

This changes the sign of the determinant:

\[
\det(B)=-\det(A).
\]

**Operation 2: Multiplying a row by a scalar \(c\)**

\[
R_i\leftarrow cR_i
\]

This multiplies the determinant by \(c\):

\[
\det(B)=c\det(A).
\]

**Operation 3: Adding a multiple of one row to another**

\[
R_i\leftarrow R_i+cR_j
\]

This operation does not change the determinant:

\[
\det(B)=\det(A).
\]

The third operation is particularly useful because it creates zeros without changing the determinant.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the original matrix.**

\[
A=
\begin{pmatrix}
1&2&3\\
2&1&0\\
-1&4&2
\end{pmatrix}.
\]

We want to create zeros below the first diagonal entry.

**Step 2: Eliminate the first entry of the second row.**

Perform

\[
R_2\leftarrow R_2-2R_1.
\]

Calculate the new second row:

\[
(2,1,0)-2(1,2,3)
\]

\[
=(2,1,0)-(2,4,6)
\]

\[
=(0,-3,-6).
\]

The matrix becomes

\[
\begin{pmatrix}
1&2&3\\
0&-3&-6\\
-1&4&2
\end{pmatrix}.
\]

This operation adds a multiple of one row to another. Therefore, the determinant does not change.

**Step 3: Eliminate the first entry of the third row.**

Perform

\[
R_3\leftarrow R_3+R_1.
\]

Calculate:

\[
(-1,4,2)+(1,2,3)
\]

\[
=(0,6,5).
\]

The new matrix is

\[
U=
\begin{pmatrix}
1&2&3\\
0&-3&-6\\
0&6&5
\end{pmatrix}.
\]

Again, the determinant remains unchanged.

Thus,

\[
\det(A)=\det(U).
\]

**Step 4: Calculate the determinant of the resulting matrix.**

Expand along the first column, which contains two zeros:

\[
\det(U)=
1\begin{vmatrix}
-3&-6\\
6&5
\end{vmatrix}.
\]

Using the 2×2 determinant formula,

\[
\det(U)=(-3)(5)-(-6)(6).
\]

Calculate:

\[
\det(U)=-15-(-36).
\]

\[
\det(U)=-15+36=21.
\]

Therefore,

\[
\boxed{\det(A)=21}.
\]

## 4. Verification and Consistency Checks

We can verify the answer using cofactor expansion directly on the original matrix:

\[
\det(A)=
1\begin{vmatrix}1&0\\4&2\end{vmatrix}
-2\begin{vmatrix}2&0\\-1&2\end{vmatrix}
+3\begin{vmatrix}2&1\\-1&4\end{vmatrix}.
\]

Calculate each minor:

\[
\begin{vmatrix}1&0\\4&2\end{vmatrix}=2,
\]

\[
\begin{vmatrix}2&0\\-1&2\end{vmatrix}=4,
\]

\[
\begin{vmatrix}2&1\\-1&4\end{vmatrix}=8+1=9.
\]

Substitute:

\[
\det(A)=2-2(4)+3(9).
\]

\[
\det(A)=2-8+27=21.
\]

Both calculations agree.

## 5. Final Answer

\[
\boxed{\det(A)=21}
\]

Both row operations used were of the form \(R_i\leftarrow R_i+cR_j\), so neither changed the determinant.
