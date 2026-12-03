# Exercise 12. Homogeneous System

## 1. Problem Statement

Solve the homogeneous system

\[
\begin{cases}
x+2y-z=0,\\
2x+4y-2z=0,\\
x-y+2z=0.
\end{cases}
\]

Give all solutions in parametric form and explain why \((0,0,0)\) always satisfies a homogeneous system.

## 2. Theoretical Background

A homogeneous linear system has the form

\[
Ax=0.
\]

The zero vector always satisfies such a system because

\[
A
\begin{pmatrix}
0\\0\\0
\end{pmatrix}
=
\begin{pmatrix}
0\\0\\0
\end{pmatrix}.
\]

There may also be nonzero solutions. Gaussian elimination identifies the free variables and expresses all solutions in parametric form.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the augmented matrix.**

\[
\left[
\begin{array}{ccc|c}
1&2&-1&0\\
2&4&-2&0\\
1&-1&2&0
\end{array}
\right].
\]

**Step 2: Eliminate entries below the first pivot.**

Apply

\[
R_2\leftarrow R_2-2R_1,
\qquad
R_3\leftarrow R_3-R_1.
\]

The second row becomes

\[
(2,4,-2\mid0)-2(1,2,-1\mid0)
=(0,0,0\mid0).
\]

The third row becomes

\[
(1,-1,2\mid0)-(1,2,-1\mid0)
=(0,-3,3\mid0).
\]

Thus,

\[
\left[
\begin{array}{ccc|c}
1&2&-1&0\\
0&0&0&0\\
0&-3&3&0
\end{array}
\right].
\]

**Step 3: Interchange the second and third rows.**

\[
\left[
\begin{array}{ccc|c}
1&2&-1&0\\
0&-3&3&0\\
0&0&0&0
\end{array}
\right].
\]

Divide the second row by \(-3\):

\[
\left[
\begin{array}{ccc|c}
1&2&-1&0\\
0&1&-1&0\\
0&0&0&0
\end{array}
\right].
\]

**Step 4: Express the variables using a free parameter.**

The second row gives

\[
y-z=0,
\]

so

\[
y=z.
\]

The first row gives

\[
x+2y-z=0.
\]

Since \(y=z\),

\[
x+2z-z=0,
\]

so

\[
x=-z.
\]

There is no pivot in the \(z\)-column, so \(z\) is free. Let

\[
z=s,\qquad s\in\mathbb R.
\]

Then

\[
x=-s,\qquad y=s,\qquad z=s.
\]

All solutions are

\[
\boxed{(x,y,z)=(-s,s,s),\quad s\in\mathbb R.}
\]

## 4. Verification and Consistency Checks

Substitute the parametric solution into the first equation:

\[
-s+2s-s=0.
\]

The second equation gives

\[
2(-s)+4s-2s=-2s+4s-2s=0.
\]

The third equation gives

\[
-s-s+2s=0.
\]

Every equation is satisfied for every real value of \(s\).

When \(s=0\), the solution becomes

\[
(x,y,z)=(0,0,0).
\]

This confirms that the zero vector is included.

More generally, for any homogeneous system \(Ax=0\), choosing \(x=0\) gives \(A0=0\), so the zero vector is always a solution.

## 5. Final Answer

\[
\boxed{
(x,y,z)=(-s,s,s),\qquad s\in\mathbb R
}
\]

The system has infinitely many solutions, including the zero solution. The zero vector always satisfies a homogeneous system because multiplying any matrix by the zero vector produces the zero vector.
