# Exercise 8. Two Systems with the Same Coefficient Matrix

## 1. Problem Statement

Solve both systems by Gaussian elimination:

\[
\begin{cases}
2x+y=5,\\
x-y=1,
\end{cases}
\qquad
\begin{cases}
2x+y=1,\\
x-y=4.
\end{cases}
\]

Compare the elimination steps. Identify which part of the calculation is the same in both systems and explain why.

## 2. Theoretical Background

The coefficient matrix contains the coefficients of the unknowns, while the right-hand side contains the constants.

If two systems have the same coefficient matrix, the row operations needed to eliminate the variables can be the same. However, the transformed right-hand sides may differ, producing different solutions.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the augmented matrices.**

For the first system:

\[
\left[
\begin{array}{cc|c}
2&1&5\\
1&-1&1
\end{array}
\right].
\]

For the second system:

\[
\left[
\begin{array}{cc|c}
2&1&1\\
1&-1&4
\end{array}
\right].
\]

Both have the same coefficient matrix:

\[
A=
\begin{pmatrix}
2&1\\
1&-1
\end{pmatrix}.
\]

**Step 2: Apply the same elimination operation.**

In both matrices, use

\[
R_2\leftarrow 2R_2-R_1.
\]

This eliminates the \(x\)-coefficient in the second row.

**First system:**

\[
2(1,-1\mid1)-(2,1\mid5)
=(0,-3\mid-3).
\]

The new matrix is

\[
\left[
\begin{array}{cc|c}
2&1&5\\
0&-3&-3
\end{array}
\right].
\]

The second row gives

\[
-3y=-3
\quad\Longrightarrow\quad y=1.
\]

Substitute into the first equation:

\[
2x+1=5,
\]

so

\[
2x=4
\quad\Longrightarrow\quad x=2.
\]

The first solution is

\[
\boxed{(x,y)=(2,1)}.
\]

**Second system:**

\[
2(1,-1\mid4)-(2,1\mid1)
=(0,-3\mid7).
\]

The new matrix is

\[
\left[
\begin{array}{cc|c}
2&1&1\\
0&-3&7
\end{array}
\right].
\]

The second row gives

\[
-3y=7
\quad\Longrightarrow\quad
y=-\frac73.
\]

Substitute into the first equation:

\[
2x-\frac73=1.
\]

Add \(7/3\) to both sides:

\[
2x=1+\frac73=\frac{10}{3}.
\]

Therefore,

\[
x=\frac53.
\]

The second solution is

\[
\boxed{(x,y)=\left(\frac53,-\frac73\right)}.
\]

## 4. Verification and Consistency Checks

For the first solution \((2,1)\):

\[
2(2)+1=5,
\qquad
2-1=1.
\]

For the second solution \((5/3,-7/3)\):

\[
2\left(\frac53\right)-\frac73
=\frac{10}{3}-\frac73=1,
\]

and

\[
\frac53-\left(-\frac73\right)
=\frac{12}{3}=4.
\]

Both solutions satisfy their respective systems.

The elimination operation is identical because the coefficient rows are identical. Only the right-hand-side arithmetic changes.

## 5. Final Answer

\[
\boxed{
\text{System 1: }(x,y)=(2,1)
}
\]

\[
\boxed{
\text{System 2: }(x,y)=\left(\frac53,-\frac73\right)
}
\]

The same row operation \(R_2\leftarrow2R_2-R_1\) eliminates \(x\) in both systems because their coefficient matrices are the same. Their different right-hand sides produce different solutions.
