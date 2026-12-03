# Exercise 14. A Small Change in the Right-Hand Side

## 1. Problem Statement

Compare the two systems:

\[
\begin{cases}
x+y=2,\\
2x-y=1,\\
3x=3
\end{cases}
\]

and

\[
\begin{cases}
x+y=2,\\
2x-y=1,\\
3x=3.1.
\end{cases}
\]

Determine whether each system is consistent and explain why a small change in one right-hand-side value can change the type of the system.

## 2. Theoretical Background

A system is consistent if at least one pair of values satisfies every equation.

When equations are combined through elimination, a row of the form

\[
[0\quad 0\mid c]
\]

with \(c\ne0\) indicates inconsistency.

Even a small change in a constant can turn an equation that agrees with the others into one that contradicts them.

## 3. Detailed Step-by-Step Solution

**Step 1: Solve the first two equations.**

Both systems share

\[
\begin{cases}
x+y=2,\\
2x-y=1.
\end{cases}
\]

Add the equations:

\[
(x+y)+(2x-y)=2+1.
\]

The \(y\)-terms cancel:

\[
3x=3.
\]

Therefore,

\[
x=1.
\]

Substitute \(x=1\) into the first equation:

\[
1+y=2,
\]

so

\[
y=1.
\]

The first two equations require the unique point

\[
(x,y)=(1,1).
\]

**Step 2: Check the third equation in the first system.**

The third equation is

\[
3x=3.
\]

Substitute \(x=1\):

\[
3(1)=3.
\]

This is true. Therefore, the solution satisfies all three equations.

The first system is consistent and has exactly one solution.

**Step 3: Check the third equation in the second system.**

The third equation is now

\[
3x=3.1.
\]

Substitute \(x=1\):

\[
3(1)=3.1,
\]

which means

\[
3=3.1.
\]

This is false. The first two equations force \(x=1\), while the third equation requires

\[
x=\frac{3.1}{3}=\frac{31}{30},
\]

which is different from \(1\).

Therefore, the second system has no solution.

**Step 4: Show the contradiction through elimination.**

For the first system, the augmented matrix is

\[
\left[
\begin{array}{cc|c}
1&1&2\\
2&-1&1\\
3&0&3
\end{array}
\right].
\]

Apply

\[
R_2\leftarrow R_2-2R_1,
\qquad
R_3\leftarrow R_3-3R_1.
\]

This gives

\[
\left[
\begin{array}{cc|c}
1&1&2\\
0&-3&-3\\
0&-3&-3
\end{array}
\right].
\]

Now apply

\[
R_3\leftarrow R_3-R_2.
\]

The result is

\[
\left[
\begin{array}{cc|c}
1&1&2\\
0&-3&-3\\
0&0&0
\end{array}
\right].
\]

The last row is consistent.

For the second system, only the last right-hand-side entry changes:

\[
\left[
\begin{array}{cc|c}
1&1&2\\
2&-1&1\\
3&0&3.1
\end{array}
\right].
\]

Apply the same row operations:

\[
\left[
\begin{array}{cc|c}
1&1&2\\
0&-3&-3\\
0&-3&-2.9
\end{array}
\right].
\]

Then

\[
R_3\leftarrow R_3-R_2
\]

gives

\[
\left[
\begin{array}{cc|c}
1&1&2\\
0&-3&-3\\
0&0&0.1
\end{array}
\right].
\]

The last row represents

\[
0=0.1,
\]

which is impossible.

## 4. Verification and Consistency Checks

For the first system, the point \((1,1)\) gives

\[
1+1=2,\qquad 2(1)-1=1,\qquad 3(1)=3.
\]

All equations hold.

For the second system, the first two equations still force \((1,1)\), but this point gives \(3x=3\), not \(3.1\). No other point can satisfy the first two equations, because they already have a unique solution.

The contradiction \(0=0.1\) in the final row confirms this conclusion independently.

## 5. Final Answer

**First system:**

\[
\boxed{(x,y)=(1,1)}
\]

It is consistent and has exactly one solution.

**Second system:**

\[
\boxed{\text{No solution}}
\]

It is inconsistent because elimination produces

\[
\boxed{0=0.1}.
\]

Changing the right-hand side from \(3\) to \(3.1\) makes the third equation incompatible with the unique solution required by the first two equations.
