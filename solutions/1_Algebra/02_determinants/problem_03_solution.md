# Exercise 3 – Swapping Two Rows

## 1. Problem Statement

Given

\[
A=
\begin{pmatrix}
1&2&0\\
0&3&1\\
2&1&1
\end{pmatrix},
\]

compute \(\det(A)\).

Construct matrix B by swapping the first and second rows of A.

First predict the determinant of B using a determinant property, and then verify the prediction by direct calculation.

## 2. Theoretical Background

An important determinant property states that interchanging two rows of a square matrix changes the sign of its determinant.

If B is obtained from A by swapping two rows, then

\[
\det(B)=-\det(A).
\]

This happens because the determinant is an alternating function of the rows. Reversing the order of two rows reverses the orientation of the corresponding transformation.

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate the determinant of A.**

\[
A=
\begin{pmatrix}
1&2&0\\
0&3&1\\
2&1&1
\end{pmatrix}.
\]

Using cofactor expansion along the first row,

\[
\det(A)=
1\begin{vmatrix}3&1\\1&1\end{vmatrix}
-2\begin{vmatrix}0&1\\2&1\end{vmatrix}
+0\begin{vmatrix}0&3\\2&1\end{vmatrix}.
\]

Calculate the minors:

\[
\begin{vmatrix}3&1\\1&1\end{vmatrix}
=3-1=2,
\]

\[
\begin{vmatrix}0&1\\2&1\end{vmatrix}
=0-2=-2.
\]

Therefore,

\[
\det(A)=1(2)-2(-2)+0.
\]

\[
\boxed{\det(A)=6}.
\]

**Step 2: Construct matrix B.**

Swap the first and second rows:

\[
B=
\begin{pmatrix}
0&3&1\\
1&2&0\\
2&1&1
\end{pmatrix}.
\]

**Step 3: Predict the determinant of B.**

Because exactly two rows were exchanged,

\[
\det(B)=-\det(A).
\]

Using the result from Step 1,

\[
\det(B)=-6.
\]

Therefore, our prediction is

\[
\boxed{\det(B)=-6}.
\]

**Step 4: Verify the prediction by direct calculation.**

Expand along the first row:

\[
\det(B)=
0\begin{vmatrix}2&0\\1&1\end{vmatrix}
-3\begin{vmatrix}1&0\\2&1\end{vmatrix}
+1\begin{vmatrix}1&2\\2&1\end{vmatrix}.
\]

Calculate:

\[
\begin{vmatrix}1&0\\2&1\end{vmatrix}=1,
\]

\[
\begin{vmatrix}1&2\\2&1\end{vmatrix}=1-4=-3.
\]

Therefore,

\[
\det(B)=0-3(1)+1(-3).
\]

\[
\det(B)=-3-3=-6.
\]

## 4. Verification and Consistency Checks

The determinant property predicted

\[
\det(B)=-6.
\]

Direct calculation also produced

\[
\det(B)=-6.
\]

Thus, the property has been verified.

The absolute values remain equal:

\[
|\det(A)|=|\det(B)|=6.
\]

Only the sign changes, representing the reversal of orientation.

## 5. Final Answer

\[
\boxed{\det(A)=6}
\]

\[
\boxed{\det(B)=-6}
\]

Swapping two rows changes the sign of the determinant but preserves its absolute value.
