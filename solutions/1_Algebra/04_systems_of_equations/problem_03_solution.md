# Exercise 3. Inconsistent System

## 1. Problem Statement

Determine whether the system

\[
\begin{cases}
x+2y=3,\\
2x+4y=7
\end{cases}
\]

has a solution. If it does not, show how the contradiction appears after Gaussian elimination and interpret it in terms of equations.

## 2. Theoretical Background

A system is inconsistent if no values of its unknowns satisfy all equations simultaneously.

In an augmented matrix, a row of the form

\[
\begin{bmatrix}0&0&\mid c\end{bmatrix},
\qquad c\ne0,
\]

represents the impossible equation

\[
0=c.
\]

Such a row proves that the system has no solution.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the augmented matrix.**

\[
\left[
\begin{array}{cc|c}
1&2&3\\
2&4&7
\end{array}
\right].
\]

**Step 2: Eliminate the first entry in the second row.**

Apply

\[
R_2\leftarrow R_2-2R_1.
\]

Calculate the new second row:

\[
(2,4\mid7)-2(1,2\mid3)
=(0,0\mid1).
\]

The resulting matrix is

\[
\left[
\begin{array}{cc|c}
1&2&3\\
0&0&1
\end{array}
\right].
\]

**Step 3: Interpret the second row.**

The second row represents

\[
0x+0y=1,
\]

or simply

\[
0=1.
\]

This statement is impossible, so no values of \(x\) and \(y\) can satisfy the original system.

The same contradiction can be seen directly from the equations. Doubling the first equation gives

\[
2x+4y=6.
\]

However, the second equation requires

\[
2x+4y=7.
\]

The same expression cannot equal both \(6\) and \(7\).

## 4. Verification and Consistency Checks

The elimination operation is valid because subtracting twice the first equation from the second preserves the solution set.

If a solution existed, the resulting equation \(0=1\) would also have to hold. Since it cannot hold, the original system cannot have a solution.

## 5. Final Answer

\[
\boxed{\text{The system is inconsistent and has no solution.}}
\]

Gaussian elimination produces the contradictory row

\[
\boxed{\begin{bmatrix}0&0&\mid&1\end{bmatrix}},
\]

which represents \(0=1\).
