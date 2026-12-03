# Exercise 13. Does Every Equation Add New Information?

## 1. Problem Statement

Consider the system

\[
\begin{cases}
x_1+x_2=10,\\
x_2+x_3=8,\\
x_1-x_3=2.
\end{cases}
\]

Solve it and determine whether all three equations are independently necessary to describe the solution set. If one equation follows from the others, demonstrate this algebraically.

## 2. Theoretical Background

An equation is redundant if it can be obtained from the other equations. Removing a redundant equation does not change the solution set.

Gaussian elimination can reveal redundancy through a zero row. Alternatively, one can combine equations directly to check whether one is a consequence of the others.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the augmented matrix.**

Using the variable order \(x_1,x_2,x_3\):

\[
\left[
\begin{array}{ccc|c}
1&1&0&10\\
0&1&1&8\\
1&0&-1&2
\end{array}
\right].
\]

**Step 2: Eliminate the first entry in the third row.**

Apply

\[
R_3\leftarrow R_3-R_1.
\]

The new third row is

\[
(1,0,-1\mid2)-(1,1,0\mid10)
=(0,-1,-1\mid-8).
\]

The matrix becomes

\[
\left[
\begin{array}{ccc|c}
1&1&0&10\\
0&1&1&8\\
0&-1&-1&-8
\end{array}
\right].
\]

**Step 3: Eliminate the second entry in the third row.**

Apply

\[
R_3\leftarrow R_3+R_2.
\]

Then

\[
(0,-1,-1\mid-8)+(0,1,1\mid8)
=(0,0,0\mid0).
\]

The matrix becomes

\[
\left[
\begin{array}{ccc|c}
1&1&0&10\\
0&1&1&8\\
0&0&0&0
\end{array}
\right].
\]

The third row is a zero row, showing that the third equation does not provide an additional independent condition.

**Step 4: Find the solutions.**

The first two equations are

\[
x_1+x_2=10,
\qquad
x_2+x_3=8.
\]

Let

\[
x_2=s,\qquad s\in\mathbb R.
\]

Then the first equation gives

\[
x_1=10-s.
\]

The second equation gives

\[
x_3=8-s.
\]

Therefore,

\[
\boxed{
(x_1,x_2,x_3)=(10-s,s,8-s),
\quad s\in\mathbb R.
}
\]

**Step 5: Show directly that the third equation is redundant.**

Subtract the second original equation from the first:

\[
(x_1+x_2)-(x_2+x_3)=10-8.
\]

Simplifying both sides gives

\[
x_1-x_3=2.
\]

This is exactly the third equation. Therefore, it follows from the first two equations.

## 4. Verification and Consistency Checks

Substitute the parametric solution into the first equation:

\[
(10-s)+s=10.
\]

Into the second equation:

\[
s+(8-s)=8.
\]

Into the third equation:

\[
(10-s)-(8-s)=10-s-8+s=2.
\]

All three equations hold for every real \(s\).

The third equation is satisfied because it is the difference of the first two, not because it imposes a new restriction.

## 5. Final Answer

\[
\boxed{
(x_1,x_2,x_3)=(10-s,s,8-s),
\quad s\in\mathbb R
}
\]

The system has infinitely many solutions. The third equation is redundant because

\[
\boxed{
(x_1+x_2)-(x_2+x_3)=10-8
\quad\Longrightarrow\quad
x_1-x_3=2.
}
\]

Only the first two equations are needed to describe the solution set.
