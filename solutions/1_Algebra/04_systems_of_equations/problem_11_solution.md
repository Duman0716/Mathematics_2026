# Exercise 11. A Parameter in a System of Three Equations

## 1. Problem Statement

Analyze the number of solutions depending on the real parameter \(t\):

\[
\begin{cases}
x+y+z=1,\\
x+ty+z=2,\\
x+y+tz=3.
\end{cases}
\]

Use Gaussian elimination and separately analyze parameter values for which a calculation step involving division is not valid.

## 2. Theoretical Background

Gaussian elimination can reveal the number of solutions by transforming the augmented matrix into row echelon form.

A row of the form

\[
[0\quad 0\quad 0\mid c],\qquad c\ne0,
\]

indicates inconsistency. If the system is consistent and every variable has a pivot, it has exactly one solution.

When a parameter appears in a pivot, division by that expression is valid only when it is nonzero. The excluded parameter value must be analyzed separately.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the augmented matrix.**

\[
\left[
\begin{array}{ccc|c}
1&1&1&1\\
1&t&1&2\\
1&1&t&3
\end{array}
\right].
\]

**Step 2: Eliminate the first-column entries below the first pivot.**

Apply

\[
R_2\leftarrow R_2-R_1,
\qquad
R_3\leftarrow R_3-R_1.
\]

For the second row:

\[
(1,t,1\mid2)-(1,1,1\mid1)
=(0,t-1,0\mid1).
\]

For the third row:

\[
(1,1,t\mid3)-(1,1,1\mid1)
=(0,0,t-1\mid2).
\]

The matrix becomes

\[
\left[
\begin{array}{ccc|c}
1&1&1&1\\
0&t-1&0&1\\
0&0&t-1&2
\end{array}
\right].
\]

**Step 3: Analyze the case \(t\ne1\).**

When \(t\ne1\), division by \(t-1\) is valid.

The second row gives

\[
(t-1)y=1,
\]

so

\[
y=\frac{1}{t-1}.
\]

The third row gives

\[
(t-1)z=2,
\]

so

\[
z=\frac{2}{t-1}.
\]

The first equation gives

\[
x+y+z=1.
\]

Substitute the values of \(y\) and \(z\):

\[
x+\frac{1}{t-1}+\frac{2}{t-1}=1.
\]

Combine the fractions:

\[
x+\frac{3}{t-1}=1.
\]

Therefore,

\[
x=1-\frac{3}{t-1}.
\]

Thus, for \(t\ne1\),

\[
\boxed{
x=1-\frac{3}{t-1},\quad
y=\frac{1}{t-1},\quad
z=\frac{2}{t-1}.
}
\]

There is exactly one solution for each such \(t\).

**Step 4: Analyze the excluded case \(t=1\).**

When \(t=1\), the transformed matrix becomes

\[
\left[
\begin{array}{ccc|c}
1&1&1&1\\
0&0&0&1\\
0&0&0&2
\end{array}
\right].
\]

The second row represents

\[
0=1,
\]

which is impossible. The third row also represents an impossible equation, \(0=2\).

Therefore, the system is inconsistent when \(t=1\).

## 4. Verification and Consistency Checks

For \(t\ne1\), substitute the formulas into the first equation:

\[
x+y+z
=
1-\frac{3}{t-1}
+\frac{1}{t-1}
+\frac{2}{t-1}
=1.
\]

For the second equation:

\[
x+ty+z
=
1-\frac{3}{t-1}
+\frac{t}{t-1}
+\frac{2}{t-1}.
\]

Combining the fractions:

\[
x+ty+z
=
1+\frac{-3+t+2}{t-1}
=
1+\frac{t-1}{t-1}
=2.
\]

For the third equation:

\[
x+y+tz
=
1-\frac{3}{t-1}
+\frac{1}{t-1}
+\frac{2t}{t-1}.
\]

Therefore,

\[
x+y+tz
=
1+\frac{-3+1+2t}{t-1}
=
1+\frac{2(t-1)}{t-1}
=3.
\]

All three equations are satisfied when \(t\ne1\).

At \(t=1\), the second original equation has the same left-hand side as the first but a different right-hand side. They require the same expression to equal both \(1\) and \(2\), confirming inconsistency.

## 5. Final Answer

\[
\boxed{
\begin{cases}
t\ne1: & \text{exactly one solution},\\
t=1: & \text{no solution}.
\end{cases}
}
\]

For \(t\ne1\), the unique solution is

\[
\boxed{
(x,y,z)=
\left(
1-\frac{3}{t-1},
\frac{1}{t-1},
\frac{2}{t-1}
\right).
}
\]

There is no value of \(t\) for which the system has infinitely many solutions.
