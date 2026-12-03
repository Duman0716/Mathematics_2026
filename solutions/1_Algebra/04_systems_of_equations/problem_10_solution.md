# Exercise 10. A Polynomial Through Three Points

## 1. Problem Statement

Find a polynomial

\[
p(x)=ax^2+bx+c
\]

whose graph passes through the points

\[
(0,1),\qquad(1,3),\qquad(2,9).
\]

Reduce the problem to a system of linear equations and check the result by substituting all three points.

## 2. Theoretical Background

A point \((r,s)\) lies on the graph of \(p\) if

\[
p(r)=s.
\]

When the polynomial's degree is fixed, its unknown coefficients can be found by substituting the given points. Each point produces one linear equation in the unknown coefficients.

## 3. Detailed Step-by-Step Solution

**Step 1: Substitute the first point.**

The first point is \((0,1)\), so

\[
p(0)=1.
\]

Using \(p(x)=ax^2+bx+c\):

\[
a(0)^2+b(0)+c=1.
\]

Therefore,

\[
c=1.
\]

**Step 2: Substitute the second point.**

The point \((1,3)\) gives

\[
p(1)=3.
\]

Thus,

\[
a(1)^2+b(1)+c=3,
\]

or

\[
a+b+c=3.
\]

**Step 3: Substitute the third point.**

The point \((2,9)\) gives

\[
p(2)=9.
\]

Thus,

\[
a(2)^2+b(2)+c=9,
\]

which becomes

\[
4a+2b+c=9.
\]

**Step 4: Write the system in matrix form.**

The three equations are

\[
\begin{cases}
c=1,\\
a+b+c=3,\\
4a+2b+c=9.
\end{cases}
\]

Using the unknown order \(a,b,c\), the matrix equation is

\[
\begin{pmatrix}
0&0&1\\
1&1&1\\
4&2&1
\end{pmatrix}
\begin{pmatrix}
a\\b\\c
\end{pmatrix}
=
\begin{pmatrix}
1\\3\\9
\end{pmatrix}.
\]

**Step 5: Solve the equations.**

From the first equation,

\[
c=1.
\]

Substitute this into the second equation:

\[
a+b+1=3,
\]

so

\[
a+b=2.
\]

Substitute \(c=1\) into the third equation:

\[
4a+2b+1=9,
\]

so

\[
4a+2b=8.
\]

Divide by \(2\):

\[
2a+b=4.
\]

Subtract \(a+b=2\) from \(2a+b=4\):

\[
(2a+b)-(a+b)=4-2.
\]

Therefore,

\[
a=2.
\]

Then

\[
2+b=2,
\]

so

\[
b=0.
\]

We already found \(c=1\).

The polynomial is

\[
\boxed{p(x)=2x^2+1}.
\]

## 4. Verification and Consistency Checks

Check all three given points.

For \(x=0\):

\[
p(0)=2(0)^2+1=1.
\]

For \(x=1\):

\[
p(1)=2(1)^2+1=3.
\]

For \(x=2\):

\[
p(2)=2(2)^2+1=8+1=9.
\]

All three points lie on the polynomial's graph.

## 5. Final Answer

\[
\boxed{p(x)=2x^2+1}
\]

The polynomial passes through \((0,1)\), \((1,3)\), and \((2,9)\), as verified by direct substitution.
