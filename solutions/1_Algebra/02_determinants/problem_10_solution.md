# Exercise 10 – Detecting Dependence

## 1. Problem Statement

Without performing a full determinant calculation, explain why

\[
\det
\begin{pmatrix}
1&2&3\\
2&4&6\\
0&1&5
\end{pmatrix}=0.
\]

Identify a specific linear dependence between the rows and explain its relationship with the non-invertibility of the matrix.

## 2. Theoretical Background

The determinant of a square matrix is zero if its rows or columns are linearly dependent.

A set of vectors is linearly dependent if at least one vector can be expressed as a linear combination of the others.

In particular, if one row is a scalar multiple of another row, the rows are linearly dependent.

The following equivalence is fundamental:

\[
\det(A)=0
\iff
A\text{ is not invertible}.
\]

This means that a matrix with linearly dependent rows cannot have an inverse.

## 3. Detailed Step-by-Step Solution

**Step 1: Identify the rows of the matrix.**

Let

\[
A=
\begin{pmatrix}
1&2&3\\
2&4&6\\
0&1&5
\end{pmatrix}.
\]

Its rows are

\[
R_1=(1,2,3),
\]

\[
R_2=(2,4,6),
\]

\[
R_3=(0,1,5).
\]

**Step 2: Compare the first two rows.**

Observe that

\[
2R_1=2(1,2,3).
\]

Therefore,

\[
2R_1=(2,4,6).
\]

But this is exactly the second row:

\[
R_2=2R_1.
\]

Consequently, the first two rows are linearly dependent.

**Step 3: Apply the determinant property.**

A determinant is zero whenever two rows are proportional.

Therefore,

\[
\boxed{\det(A)=0}.
\]

No complete determinant expansion is necessary.

**Step 4: Explain why the matrix is not invertible.**

Because the rows are linearly dependent, the matrix does not have full rank.

A 3×3 matrix must have rank three to be invertible.

Here, the second row does not provide any new independent information because it is twice the first row.

Thus, the matrix cannot be invertible.

## 4. Verification and Consistency Checks

We can verify the dependence by performing the row operation

\[
R_2\leftarrow R_2-2R_1.
\]

The second row becomes

\[
(2,4,6)-2(1,2,3)=(0,0,0).
\]

The resulting matrix is

\[
\begin{pmatrix}
1&2&3\\
0&0&0\\
0&1&5
\end{pmatrix}.
\]

A matrix containing an entire zero row has determinant zero.

This confirms our conclusion.

Furthermore, the matrix has rank two because the first and third rows are independent, while the second row is dependent on the first.

Therefore, its rank is less than three, confirming non-invertibility.

## 5. Final Answer

The specific row dependence is

\[
\boxed{R_2=2R_1}.
\]

Consequently,

\[
\boxed{\det(A)=0}.
\]

The matrix is not invertible because its rows are linearly dependent.
