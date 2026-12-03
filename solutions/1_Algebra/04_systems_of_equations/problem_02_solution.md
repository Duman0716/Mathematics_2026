# Exercise 2. Gaussian Elimination — One Solution

## 1. Problem Statement

Solve the system using Gaussian elimination:

\[
\begin{cases}
x+y+z=6,\\
2x-y+z=3,\\
x+2y-z=2.
\end{cases}
\]

After solving, substitute the result into all equations and check consistency.

## 2. Theoretical Background

Gaussian elimination transforms an augmented matrix into row echelon form using elementary row operations:

1. Interchanging two rows.
2. Multiplying a row by a nonzero constant.
3. Adding a multiple of one row to another row.

These operations preserve the solution set. Once the system is in triangular form, the unknowns can be found by back substitution.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the augmented matrix.**

\[
\left[
\begin{array}{ccc|c}
1&1&1&6\\
2&-1&1&3\\
1&2&-1&2
\end{array}
\right].
\]

**Step 2: Eliminate the entries below the first pivot.**

Apply

\[
R_2\leftarrow R_2-2R_1,
\qquad
R_3\leftarrow R_3-R_1.
\]

The new second row is

\[
(2,-1,1\mid3)-2(1,1,1\mid6)
=(0,-3,-1\mid-9).
\]

The new third row is

\[
(1,2,-1\mid2)-(1,1,1\mid6)
=(0,1,-2\mid-4).
\]

Therefore,

\[
\left[
\begin{array}{ccc|c}
1&1&1&6\\
0&-3&-1&-9\\
0&1&-2&-4
\end{array}
\right].
\]

**Step 3: Interchange the second and third rows.**

This gives a convenient pivot in the second column:

\[
\left[
\begin{array}{ccc|c}
1&1&1&6\\
0&1&-2&-4\\
0&-3&-1&-9
\end{array}
\right].
\]

**Step 4: Eliminate the entry below the second pivot.**

Apply

\[
R_3\leftarrow R_3+3R_2.
\]

The third row becomes

\[
(0,-3,-1\mid-9)+3(0,1,-2\mid-4)
=(0,0,-7\mid-21).
\]

The matrix is now

\[
\left[
\begin{array}{ccc|c}
1&1&1&6\\
0&1&-2&-4\\
0&0&-7&-21
\end{array}
\right].
\]

**Step 5: Use back substitution.**

The third row gives

\[
-7z=-21
\quad\Longrightarrow\quad
z=3.
\]

The second row gives

\[
y-2z=-4.
\]

Substitute \(z=3\):

\[
y-6=-4
\quad\Longrightarrow\quad
y=2.
\]

The first row gives

\[
x+y+z=6.
\]

Substitute \(y=2\) and \(z=3\):

\[
x+2+3=6
\quad\Longrightarrow\quad
x=1.
\]

Thus,

\[
(x,y,z)=(1,2,3).
\]

## 4. Verification and Consistency Checks

Substitute the result into every original equation.

First equation:

\[
1+2+3=6.
\]

Second equation:

\[
2(1)-2+3=2-2+3=3.
\]

Third equation:

\[
1+2(2)-3=1+4-3=2.
\]

All three equations are satisfied.

The echelon matrix also has a pivot in every variable column, so there is exactly one solution.

## 5. Final Answer

\[
\boxed{x=1,\qquad y=2,\qquad z=3}
\]

The system is consistent and has exactly one solution.
