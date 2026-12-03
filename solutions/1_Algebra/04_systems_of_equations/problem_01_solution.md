# Exercise 1. From a System to a Matrix

## 1. Problem Statement

Write the system

\[
\begin{cases}
2x-y+z=4,\\
x+3y-2z=1,\\
3x+y+z=7
\end{cases}
\]

in the matrix form \(Ax=b\). Identify the coefficient matrix, the vector of unknowns, and the right-hand side vector. Explain how each row corresponds to one equation.

## 2. Theoretical Background

A system of linear equations can be written compactly as

\[
Ax=b,
\]

where:

- \(A\) is the coefficient matrix,
- \(x\) is the column vector of unknowns,
- \(b\) is the column vector of constants on the right-hand sides.

Each row of \(A\) contains the coefficients of the corresponding equation, in the same variable order.

## 3. Detailed Step-by-Step Solution

**Step 1: Choose an order for the unknowns.**

Use the order \(x,y,z\). The unknown vector is therefore

\[
x=
\begin{pmatrix}
x\\y\\z
\end{pmatrix}.
\]

**Step 2: Extract the coefficients from each equation.**

The first equation is

\[
2x-y+z=4.
\]

Its coefficients are \(2,-1,1\), so the first row is

\[
(2,-1,1).
\]

The second equation is

\[
x+3y-2z=1.
\]

Its coefficients are \(1,3,-2\), so the second row is

\[
(1,3,-2).
\]

The third equation is

\[
3x+y+z=7.
\]

Its coefficients are \(3,1,1\), so the third row is

\[
(3,1,1).
\]

**Step 3: Construct the coefficient matrix and right-hand side.**

Thus,

\[
A=
\begin{pmatrix}
2&-1&1\\
1&3&-2\\
3&1&1
\end{pmatrix},
\qquad
b=
\begin{pmatrix}
4\\1\\7
\end{pmatrix}.
\]

The complete matrix equation is

\[
\boxed{
\begin{pmatrix}
2&-1&1\\
1&3&-2\\
3&1&1
\end{pmatrix}
\begin{pmatrix}
x\\y\\z
\end{pmatrix}
=
\begin{pmatrix}
4\\1\\7
\end{pmatrix}
}.
\]

## 4. Verification and Consistency Checks

Multiplying the first row of \(A\) by the unknown vector gives

\[
2x-y+z,
\]

which is exactly the left-hand side of the first equation.

The second row gives

\[
x+3y-2z,
\]

and the third row gives

\[
3x+y+z.
\]

The corresponding entries of \(b\) are \(4,1,7\), respectively. Therefore, the matrix equation reproduces all three original equations in the correct order.

## 5. Final Answer

\[
\boxed{
A=
\begin{pmatrix}
2&-1&1\\
1&3&-2\\
3&1&1
\end{pmatrix},
\quad
x=
\begin{pmatrix}
x\\y\\z
\end{pmatrix},
\quad
b=
\begin{pmatrix}
4\\1\\7
\end{pmatrix}
}
\]

The first, second, and third rows of \(A\) contain the coefficients of the first, second, and third equations, respectively.
