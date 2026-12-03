# Exercise 12 – A Parameter Revealed by a Row Operation

## 1. Problem Statement

Consider the parameter-dependent matrix

\[
A(t)=
\begin{pmatrix}
1&2&3\\
2&4&t\\
0&1&1
\end{pmatrix}.
\]

Find all values of \(t\) for which the matrix is not invertible.

Before calculating the determinant, perform

\[
R_2\leftarrow R_2-2R_1.
\]

Use the resulting matrix structure and explain what happens to the rows for the critical value of the parameter.

## 2. Theoretical Background

A square matrix is not invertible if and only if its determinant is zero:

\[
\det(A)=0.
\]

Adding a multiple of one row to another does not change the determinant:

\[
R_i\leftarrow R_i+cR_j
\quad\Longrightarrow\quad
\det(B)=\det(A).
\]

Another important property states that a matrix with a zero row has determinant zero.

For a parameter-dependent matrix, row operations can reveal values that cause linear dependence between rows.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the original matrix.**

\[
A(t)=
\begin{pmatrix}
1&2&3\\
2&4&t\\
0&1&1
\end{pmatrix}.
\]

**Step 2: Perform the required row operation.**

Apply

\[
R_2\leftarrow R_2-2R_1.
\]

The original second row is

\[
R_2=(2,4,t).
\]

Twice the first row is

\[
2R_1=2(1,2,3)=(2,4,6).
\]

Subtract:

\[
R_2-2R_1=(2,4,t)-(2,4,6).
\]

Therefore, the new second row is

\[
R_2=(0,0,t-6).
\]

The resulting matrix is

\[
B(t)=
\begin{pmatrix}
1&2&3\\
0&0&t-6\\
0&1&1
\end{pmatrix}.
\]

The determinant has not changed because the operation was a row replacement:

\[
\det(A(t))=\det(B(t)).
\]

**Step 3: Calculate the determinant using the first column.**

The first column contains two zeros, so cofactor expansion along this column is convenient.

\[
\det(B(t))
=
1\begin{vmatrix}
0&t-6\\
1&1
\end{vmatrix}.
\]

Apply the 2×2 determinant formula:

\[
\det(B(t))=(0)(1)-(t-6)(1).
\]

Thus,

\[
\det(B(t))=-(t-6).
\]

Therefore,

\[
\det(A(t))=6-t.
\]

**Step 4: Find the non-invertible value.**

Set the determinant equal to zero:

\[
6-t=0.
\]

Therefore,

\[
\boxed{t=6}.
\]

## 4. Verification and Consistency Checks

Substitute \(t=6\) into the original matrix:

\[
A(6)=
\begin{pmatrix}
1&2&3\\
2&4&6\\
0&1&1
\end{pmatrix}.
\]

Observe that

\[
R_2=2R_1.
\]

Therefore, the first and second rows are linearly dependent.

After the row operation, the matrix becomes

\[
B(6)=
\begin{pmatrix}
1&2&3\\
0&0&0\\
0&1&1
\end{pmatrix}.
\]

The second row is now a zero row, which confirms that

\[
\det(B(6))=0.
\]

We can also verify the determinant expression:

\[
\det(A(6))=6-6=0.
\]

All checks agree.

## 5. Final Answer

The matrix is not invertible exactly when

\[
\boxed{t=6}.
\]

At this value,

\[
\boxed{R_2=2R_1}.
\]

Therefore, the rows are linearly dependent and the determinant is zero.
