# Exercise 9 – Area and the Determinant

## 1. Problem Statement

The vectors

\[
u=\begin{pmatrix}3\\1\end{pmatrix},
\qquad
v=\begin{pmatrix}1\\4\end{pmatrix}
\]

span a parallelogram.

Calculate its area using a determinant.

Then reverse the order of the vectors and explain what changes in the determinant and what remains unchanged in the area.

## 2. Theoretical Background

The determinant of a 2×2 matrix has a geometric interpretation.

If two vectors in the plane are used as the columns of a matrix,

\[
A=\begin{pmatrix}
u_1&v_1\\
u_2&v_2
\end{pmatrix},
\]

then the absolute value of its determinant gives the area of the parallelogram spanned by the vectors.

Thus,

\[
\text{Area}=|\det(A)|.
\]

The absolute value is necessary because the determinant can be positive or negative depending on the orientation of the vectors.

Swapping two columns changes the sign of the determinant but does not change its absolute value.

## 3. Detailed Step-by-Step Solution

**Step 1: Construct the matrix using the given vectors.**

The vectors are

\[
u=\begin{pmatrix}3\\1\end{pmatrix},
\qquad
v=\begin{pmatrix}1\\4\end{pmatrix}.
\]

Place them as columns:

\[
A=
\begin{pmatrix}
3&1\\
1&4
\end{pmatrix}.
\]

**Step 2: Calculate the determinant.**

Using the 2×2 determinant formula,

\[
\det(A)=ad-bc.
\]

Substitute the entries:

\[
\det(A)=(3)(4)-(1)(1).
\]

Calculate:

\[
\det(A)=12-1.
\]

Therefore,

\[
\det(A)=11.
\]

**Step 3: Calculate the area.**

The area is the absolute value of the determinant:

\[
\text{Area}=|\det(A)|.
\]

Therefore,

\[
\text{Area}=|11|.
\]

Hence,

\[
\boxed{\text{Area}=11\text{ square units}}.
\]

**Step 4: Reverse the order of the vectors.**

Now place v as the first column and u as the second column:

\[
B=
\begin{pmatrix}
1&3\\
4&1
\end{pmatrix}.
\]

Swapping two columns changes the sign of the determinant:

\[
\det(B)=-\det(A).
\]

Therefore,

\[
\det(B)=-11.
\]

## 4. Verification and Consistency Checks

We can directly calculate the determinant of B:

\[
\det(B)=(1)(1)-(3)(4).
\]

\[
\det(B)=1-12=-11.
\]

The area of the parallelogram is

\[
\text{Area}=|\det(B)|.
\]

Thus,

\[
\text{Area}=|-11|=11.
\]

Both vector orders produce the same geometric area.

The sign changes because the orientation of the ordered vectors is reversed, but the geometric parallelogram itself remains unchanged.

## 5. Final Answer

For the original order:

\[
\boxed{\det(u,v)=11}
\]

For the reversed order:

\[
\boxed{\det(v,u)=-11}
\]

In both cases, the parallelogram has area

\[
\boxed{\text{Area}=11\text{ square units}}.
\]
