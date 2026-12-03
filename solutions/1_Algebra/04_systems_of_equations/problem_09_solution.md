# Exercise 9. A System from a Sum Condition

## 1. Problem Statement

Find \(x\) and \(y\) satisfying

\[
x+y=10,\qquad 2x+5y=32.
\]

Solve the system and explain geometrically why the solution is unique.

## 2. Theoretical Background

Each linear equation in two variables represents a straight line in the coordinate plane.

The solution of two equations is the intersection point of their lines. If the lines have different slopes, they intersect at exactly one point.

Algebraically, Gaussian elimination can determine that intersection.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the augmented matrix.**

\[
\left[
\begin{array}{cc|c}
1&1&10\\
2&5&32
\end{array}
\right].
\]

**Step 2: Eliminate the \(x\)-coefficient in the second row.**

Apply

\[
R_2\leftarrow R_2-2R_1.
\]

Calculate:

\[
(2,5\mid32)-2(1,1\mid10)
=(0,3\mid12).
\]

The matrix becomes

\[
\left[
\begin{array}{cc|c}
1&1&10\\
0&3&12
\end{array}
\right].
\]

**Step 3: Solve for \(y\).**

The second row gives

\[
3y=12,
\]

so

\[
y=4.
\]

**Step 4: Solve for \(x\).**

The first equation is

\[
x+y=10.
\]

Substitute \(y=4\):

\[
x+4=10,
\]

so

\[
x=6.
\]

Thus,

\[
\boxed{(x,y)=(6,4)}.
\]

**Step 5: Explain the geometric interpretation.**

Rewrite the equations in slope-intercept form.

The first equation gives

\[
y=10-x.
\]

Its slope is \(-1\).

The second equation gives

\[
5y=32-2x,
\]

so

\[
y=\frac{32}{5}-\frac25x.
\]

Its slope is \(-2/5\).

Because the slopes are different, the two lines are not parallel and intersect at exactly one point.

## 4. Verification and Consistency Checks

Substitute \(x=6\) and \(y=4\):

\[
6+4=10,
\]

and

\[
2(6)+5(4)=12+20=32.
\]

Both equations are satisfied.

The different slopes also confirm that the intersection is unique.

## 5. Final Answer

\[
\boxed{x=6,\qquad y=4}
\]

Geometrically, the two lines have different slopes, so they intersect at exactly one point: \((6,4)\).
