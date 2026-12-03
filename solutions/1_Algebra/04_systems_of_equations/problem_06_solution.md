# Exercise 6. A System with a Parameter — Which Cases Actually Occur?

## 1. Problem Statement

Analyze the system depending on the real parameter \(a\):

\[
\begin{cases}
x+y=2,\\
ax+ay=4.
\end{cases}
\]

Determine which of the following cases occur:

- Exactly one solution.
- Infinitely many solutions.
- No solution.

If one case cannot occur, explain why.

## 2. Theoretical Background

The number of solutions can be determined by comparing the equations after elimination.

A system is:

- uniquely solvable if the equations determine every variable,
- infinitely solvable if the equations are consistent but leave at least one free variable,
- inconsistent if elimination produces a contradiction.

A parameter may change whether two equations are independent, identical, or contradictory.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the augmented matrix.**

\[
\left[
\begin{array}{cc|c}
1&1&2\\
a&a&4
\end{array}
\right].
\]

**Step 2: Eliminate the first entry in the second row.**

Apply

\[
R_2\leftarrow R_2-aR_1.
\]

The new second row is

\[
(a,a\mid4)-a(1,1\mid2)
=(0,0\mid4-2a).
\]

The resulting matrix is

\[
\left[
\begin{array}{cc|c}
1&1&2\\
0&0&4-2a
\end{array}
\right].
\]

**Step 3: Analyze the parameter values.**

There are two cases.

**Case 1: \(a=2\).**

Then

\[
4-2a=4-4=0.
\]

The second row becomes

\[
0=0.
\]

It adds no new condition. The system reduces to

\[
x+y=2.
\]

Let \(y=t\). Then

\[
x=2-t.
\]

Thus,

\[
(x,y)=(2-t,t),\qquad t\in\mathbb R.
\]

There are infinitely many solutions.

**Case 2: \(a\ne2\).**

Then

\[
4-2a\ne0.
\]

The second row represents

\[
0=4-2a,
\]

which is impossible.

Therefore, the system has no solution whenever \(a\ne2\).

**Step 4: Explain why a unique solution never occurs.**

The coefficients of the second equation are always proportional to those of the first equation:

\[
(a,a)=a(1,1).
\]

Both equations involve exactly the same expression \(x+y\). They can either describe the same line or impose incompatible requirements on that expression. They can never provide two independent conditions that determine a unique point.

## 4. Verification and Consistency Checks

For \(a=2\), the equations become

\[
x+y=2,\qquad 2x+2y=4.
\]

The second equation is exactly twice the first, so every point on the line \(x+y=2\) satisfies both.

For example, \((x,y)=(2,0)\) satisfies both equations.

For \(a\ne2\), the first equation requires \(x+y=2\). Multiplying it by \(a\) gives \(ax+ay=2a\), whereas the second equation requires \(ax+ay=4\). These conditions are incompatible unless \(2a=4\), meaning \(a=2\).

## 5. Final Answer

\[
\boxed{
\begin{cases}
a=2: & \text{infinitely many solutions},\\
a\ne2: & \text{no solution}.
\end{cases}
}
\]

The case of exactly one solution never occurs because the two equations always have proportional coefficient rows.
