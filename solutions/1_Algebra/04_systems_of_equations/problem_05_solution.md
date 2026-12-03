# Exercise 5. Row Echelon Form and Number of Solutions

## 1. Problem Statement

For the augmented matrix

\[
\left[
\begin{array}{ccc|c}
1&2&-1&3\\
0&1&2&1\\
0&0&0&0
\end{array}
\right],
\]

determine the number of solutions and write them in parametric form. Explain how many variables may be chosen freely.

## 2. Theoretical Background

In row echelon form:

- A pivot column corresponds to a leading variable.
- A variable whose column has no pivot is free.
- A row containing only zeros represents no additional condition.
- A contradictory row would have zero coefficients and a nonzero right-hand side.

If the system is consistent, the number of free variables equals the number of variables minus the number of pivot columns.

## 3. Detailed Step-by-Step Solution

**Step 1: Translate the rows into equations.**

The first row gives

\[
x+2y-z=3.
\]

The second row gives

\[
y+2z=1.
\]

The third row gives

\[
0=0.
\]

The third row is always true and adds no restriction.

**Step 2: Identify pivot and free variables.**

There are three variables: \(x,y,z\).

The first row has a pivot in the \(x\)-column. The second row has a pivot in the \(y\)-column. There is no pivot in the \(z\)-column.

Therefore:

- \(x\) is a pivot variable.
- \(y\) is a pivot variable.
- \(z\) is a free variable.

There are

\[
3-2=1
\]

free variables.

**Step 3: Choose a parameter.**

Let

\[
z=t,\qquad t\in\mathbb R.
\]

From the second equation,

\[
y+2z=1.
\]

Substitute \(z=t\):

\[
y+2t=1,
\]

so

\[
y=1-2t.
\]

**Step 4: Find \(x\).**

The first equation is

\[
x+2y-z=3.
\]

Substitute \(y=1-2t\) and \(z=t\):

\[
x+2(1-2t)-t=3.
\]

Expand:

\[
x+2-4t-t=3.
\]

Thus,

\[
x-5t=1,
\]

and therefore

\[
x=1+5t.
\]

The complete parametric solution is

\[
\boxed{
x=1+5t,\quad y=1-2t,\quad z=t,
\quad t\in\mathbb R.
}
\]

## 4. Verification and Consistency Checks

Substitute the parametric expressions into the first equation:

\[
(1+5t)+2(1-2t)-t
=1+5t+2-4t-t
=3.
\]

Substitute into the second equation:

\[
(1-2t)+2t=1.
\]

The third row is \(0=0\), which is automatically satisfied.

Thus, every real value of \(t\) produces a solution.

## 5. Final Answer

\[
\boxed{
(x,y,z)=(1+5t,1-2t,t),\qquad t\in\mathbb R
}
\]

There are infinitely many solutions because the system is consistent and has one free variable, \(z\).
