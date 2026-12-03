# Exercise 4. Infinitely Many Solutions

## 1. Problem Statement

Solve the system

\[
\begin{cases}
x+y+z=2,\\
2x+2y+2z=4,\\
x-y+z=0.
\end{cases}
\]

Give the solution in parametric form, identify a free variable, and check one chosen parameter value by substitution.

## 2. Theoretical Background

A system has infinitely many solutions when it is consistent but has at least one free variable.

A free variable is a variable whose column does not contain a pivot in row echelon form. It can be assigned an arbitrary value, and the pivot variables are then expressed in terms of it.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the augmented matrix.**

\[
\left[
\begin{array}{ccc|c}
1&1&1&2\\
2&2&2&4\\
1&-1&1&0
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

The new second row is

\[
(2,2,2\mid4)-2(1,1,1\mid2)
=(0,0,0\mid0).
\]

The new third row is

\[
(1,-1,1\mid0)-(1,1,1\mid2)
=(0,-2,0\mid-2).
\]

Thus,

\[
\left[
\begin{array}{ccc|c}
1&1&1&2\\
0&0&0&0\\
0&-2&0&-2
\end{array}
\right].
\]

**Step 3: Put the nonzero row above the zero row.**

Interchange rows 2 and 3:

\[
\left[
\begin{array}{ccc|c}
1&1&1&2\\
0&-2&0&-2\\
0&0&0&0
\end{array}
\right].
\]

Divide the second row by \(-2\):

\[
\left[
\begin{array}{ccc|c}
1&1&1&2\\
0&1&0&1\\
0&0&0&0
\end{array}
\right].
\]

**Step 4: Express the pivot variables in terms of a free variable.**

The second row gives

\[
y=1.
\]

The first row gives

\[
x+y+z=2.
\]

Substitute \(y=1\):

\[
x+1+z=2,
\]

so

\[
x=1-z.
\]

There is no pivot in the \(z\)-column. Therefore, \(z\) is free. Let

\[
z=s,\qquad s\in\mathbb R.
\]

Then

\[
x=1-s,\qquad y=1,\qquad z=s.
\]

The parametric solution is

\[
\boxed{(x,y,z)=(1-s,1,s),\quad s\in\mathbb R.}
\]

**Step 5: Check one parameter value.**

Choose \(s=2\). Then

\[
(x,y,z)=(-1,1,2).
\]

## 4. Verification and Consistency Checks

Substitute \((-1,1,2)\) into the original equations.

First equation:

\[
-1+1+2=2.
\]

Second equation:

\[
2(-1)+2(1)+2(2)=-2+2+4=4.
\]

Third equation:

\[
-1-1+2=0.
\]

All equations are satisfied.

The second original equation is twice the first, which explains why it does not provide an additional independent condition.

## 5. Final Answer

\[
\boxed{
(x,y,z)=(1-s,1,s),\qquad s\in\mathbb R
}
\]

The variable \(z\) is free. Since the system is consistent and has one free variable, it has infinitely many solutions.
