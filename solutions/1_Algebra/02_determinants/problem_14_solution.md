# Exercise 14 – A System of Equations and the Determinant

## 1. Problem Statement

Consider the linear system

\[
Ax=b,
\]

where

\[
A=
\begin{pmatrix}
1&2\\
k&4
\end{pmatrix}.
\]

Determine all values of \(k\) for which the system has exactly one solution for every right-hand side vector \(b\).

For the remaining value of \(k\), provide:

- An example of a right-hand side vector for which the system has infinitely many solutions.
- An example of a right-hand side vector for which the system has no solution.

Explain the relationship between these cases and the determinant.

## 2. Theoretical Background

A square linear system

\[
Ax=b
\]

has exactly one solution for every possible right-hand side vector \(b\) if and only if A is invertible.

The invertibility criterion is

\[
\det(A)\neq0.
\]

If

\[
\det(A)=0,
\]

the matrix is singular, and the system cannot have exactly one solution for every possible \(b\).

For a singular system, two possibilities exist:

1. The system is consistent and has infinitely many solutions.
2. The system is inconsistent and has no solution.

The distinction depends on whether the equations contradict each other or represent the same linear constraint.

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate the determinant of A.**

The matrix is

\[
A=
\begin{pmatrix}
1&2\\
k&4
\end{pmatrix}.
\]

Using the 2×2 determinant formula,

\[
\det(A)=ad-bc.
\]

Substitute the entries:

\[
\det(A)=(1)(4)-(2)(k).
\]

Therefore,

\[
\det(A)=4-2k.
\]

**Step 2: Determine when the system has a unique solution for every b.**

A unique solution exists for every right-hand side vector when

\[
\det(A)\neq0.
\]

Thus,

\[
4-2k\neq0.
\]

Rearranging,

\[
-2k\neq-4.
\]

Therefore,

\[
\boxed{k\neq2}.
\]

For all values of \(k\) other than 2, the matrix is invertible and the system has exactly one solution for every \(b\).

**Step 3: Investigate the exceptional case \(k=2\).**

Substitute \(k=2\):

\[
A=
\begin{pmatrix}
1&2\\
2&4
\end{pmatrix}.
\]

The corresponding system is

\[
x+2y=b_1,
\]

\[
2x+4y=b_2.
\]

The second left-hand side is twice the first:

\[
2(x+2y)=2x+4y.
\]

Therefore, the second equation is consistent with the first only if

\[
b_2=2b_1.
\]

We now examine two different choices of b.

**Step 4: Find an example with infinitely many solutions.**

Choose

\[
b=
\begin{pmatrix}
1\\
2
\end{pmatrix}.
\]

The system becomes

\[
x+2y=1,
\]

\[
2x+4y=2.
\]

The second equation is exactly twice the first, so it provides no additional independent condition.

We can express the solutions using a free parameter.

Let

\[
y=s,\qquad s\in\mathbb R.
\]

From the first equation,

\[
x+2s=1.
\]

Therefore,

\[
x=1-2s.
\]

The complete solution set is

\[
\boxed{
(x,y)=(1-2s,s),\quad s\in\mathbb R.
}
\]

Since s can be any real number, there are infinitely many solutions.

**Step 5: Find an example with no solution.**

Choose

\[
b=
\begin{pmatrix}
1\\
3
\end{pmatrix}.
\]

The system becomes

\[
x+2y=1,
\]

\[
2x+4y=3.
\]

Multiplying the first equation by two gives

\[
2x+4y=2.
\]

However, the second equation requires

\[
2x+4y=3.
\]

Combining these equations would imply

\[
2=3,
\]

which is impossible.

Therefore, the system has no solution.

## 4. Verification and Consistency Checks

First, verify the determinant in the exceptional case:

\[
\det(A)=4-2(2)=0.
\]

This confirms that the matrix is singular.

For the infinitely many solutions example, substitute

\[
x=1-2s,\qquad y=s.
\]

First equation:

\[
(1-2s)+2s=1.
\]

Second equation:

\[
2(1-2s)+4s=2.
\]

Both equations are satisfied for every real s.

For the inconsistent example, the first equation implies

\[
2x+4y=2,
\]

while the second requires

\[
2x+4y=3.
\]

These conditions cannot hold simultaneously.

Both examples therefore satisfy the expected classification of a singular system.

## 5. Final Answer

The system has exactly one solution for every right-hand side vector when

\[
\boxed{k\neq2}.
\]

For the exceptional value,

\[
\boxed{k=2},
\]

the system is singular.

An example with infinitely many solutions is

\[
\boxed{
b=\begin{pmatrix}1\\2\end{pmatrix},
\qquad
(x,y)=(1-2s,s),\quad s\in\mathbb R.
}
\]

An example with no solution is

\[
\boxed{
b=\begin{pmatrix}1\\3\end{pmatrix}.
}
\]

The determinant identifies the exceptional case, while the right-hand side determines whether the singular system is consistent or inconsistent.
