# Exercise 6 – Parameter and Invertibility

## 1. Problem Statement

Consider the parameter-dependent matrix

\[
A(t)=
\begin{pmatrix}
t&1\\
2&t
\end{pmatrix}.
\]

Find all values of \(t\) for which the matrix is not invertible.

Explain the relationship between these values and the determinant being zero.

## 2. Theoretical Background

A square matrix is invertible if and only if its determinant is nonzero.

\[
A\text{ is invertible}
\iff
\det(A)\neq0.
\]

Therefore,

\[
A\text{ is not invertible}
\iff
\det(A)=0.
\]

For a 2×2 matrix,

\[
\begin{pmatrix}
a&b\\
c&d
\end{pmatrix},
\]

the determinant is

\[
\det(A)=ad-bc.
\]

For a matrix containing a parameter, this formula produces an algebraic equation whose solutions identify the values for which the matrix is singular.

## 3. Detailed Step-by-Step Solution

**Step 1: Identify the matrix entries.**

\[
A(t)=
\begin{pmatrix}
t&1\\
2&t
\end{pmatrix}.
\]

Thus,

\[
a=t,\quad b=1,\quad c=2,\quad d=t.
\]

**Step 2: Calculate the determinant.**

Using the 2×2 determinant formula,

\[
\det(A(t))=ad-bc.
\]

Substitute:

\[
\det(A(t))=(t)(t)-(1)(2).
\]

Therefore,

\[
\det(A(t))=t^2-2.
\]

**Step 3: Apply the non-invertibility condition.**

The matrix is not invertible when

\[
\det(A(t))=0.
\]

Consequently,

\[
t^2-2=0.
\]

Add 2 to both sides:

\[
t^2=2.
\]

Take the square root of both sides:

\[
t=\pm\sqrt{2}.
\]

Therefore, the matrix is not invertible for

\[
\boxed{t=\sqrt{2}\quad\text{or}\quad t=-\sqrt{2}}.
\]

**Step 4: Determine the invertible cases.**

For every other real value of \(t\),

\[
t^2-2\neq0.
\]

Thus, the matrix is invertible whenever

\[
t\neq\pm\sqrt{2}.
\]

## 4. Verification and Consistency Checks

Substitute the two critical values into the determinant.

For \(t=\sqrt{2}\),

\[
\det(A(\sqrt{2}))=(\sqrt{2})^2-2
\]

\[
=2-2=0.
\]

For \(t=-\sqrt{2}\),

\[
\det(A(-\sqrt{2}))=(-\sqrt{2})^2-2
\]

\[
=2-2=0.
\]

Both values satisfy the non-invertibility condition.

The determinant can also be written as

\[
t^2-2=(t-\sqrt{2})(t+\sqrt{2}),
\]

which confirms that these are the only two real roots.

## 5. Final Answer

The matrix is not invertible exactly when

\[
\boxed{t\in\{-\sqrt{2},\sqrt{2}\}}.
\]

For all other real values of \(t\), the determinant is nonzero and the matrix is invertible.
