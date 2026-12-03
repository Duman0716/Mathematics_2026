# Exercise 7. Choosing a Method Deliberately

## 1. Problem Statement

Choose an appropriate solution method for each situation:

1. A system with a triangular coefficient matrix:
   \[
   \begin{cases}
   2x-y=3,\\
   4y=8.
   \end{cases}
   \]
2. Three systems \(Ax=b_i\) with the same invertible matrix \(A\), when \(A^{-1}\) is already known.
3. One \(3\times3\) system for which the inverse matrix is not given and the goal is only to find one solution vector.

Solve case 1 completely. For cases 2 and 3, describe the plan and identify reusable or unnecessary computations.

## 2. Theoretical Background

The best method depends on the structure of the system and the amount of work required.

- A triangular system is naturally solved by back substitution.
- If an inverse matrix is already known, it can be reused for several right-hand sides.
- If only one solution vector is needed, Gaussian elimination is usually more direct than computing a full inverse matrix.

The goal is not to use the same method for every problem, but to avoid unnecessary calculations.

## 3. Detailed Step-by-Step Solution

**Case 1: Triangular coefficient matrix**

The system is

\[
\begin{cases}
2x-y=3,\\
4y=8.
\end{cases}
\]

Its coefficient matrix is

\[
A=
\begin{pmatrix}
2&-1\\
0&4
\end{pmatrix}.
\]

This is an upper triangular matrix. The second equation contains only \(y\), so use back substitution.

From

\[
4y=8,
\]

we obtain

\[
y=\frac84=2.
\]

Substitute \(y=2\) into the first equation:

\[
2x-2=3.
\]

Add \(2\) to both sides:

\[
2x=5.
\]

Divide by \(2\):

\[
x=\frac52.
\]

Therefore,

\[
\boxed{(x,y)=\left(\frac52,2\right)}.
\]

**Case 2: Three systems with the same invertible matrix**

The systems are

\[
Ax=b_1,\qquad Ax=b_2,\qquad Ax=b_3,
\]

and \(A^{-1}\) is already known.

Because \(A\) is invertible, multiply each equation by \(A^{-1}\):

\[
A^{-1}Ax_i=A^{-1}b_i.
\]

Since \(A^{-1}A=I\),

\[
x_i=A^{-1}b_i.
\]

The plan is to multiply the already known inverse by each right-hand side:

\[
x_1=A^{-1}b_1,\quad
x_2=A^{-1}b_2,\quad
x_3=A^{-1}b_3.
\]

The inverse matrix is reusable. There is no need to calculate it again for each right-hand side, and no need to perform a separate elimination to determine the coefficient structure each time.

**Case 3: One \(3\times3\) system with no inverse given**

Only one solution vector is required. The most direct plan is:

1. Construct the augmented matrix \([A\mid b]\).
2. Apply Gaussian elimination to obtain row echelon form.
3. Use back substitution to find the unknowns.
4. Substitute the result into the original equations.

Computing \(A^{-1}\) would require additional work that is unnecessary when only one solution vector is needed.

## 4. Verification and Consistency Checks

For case 1, substitute the result into both equations:

\[
2\left(\frac52\right)-2=5-2=3,
\]

and

\[
4(2)=8.
\]

Both equations are satisfied.

For case 2, the formula is verified by multiplying:

\[
A(A^{-1}b_i)=(AA^{-1})b_i=Ib_i=b_i.
\]

For case 3, Gaussian elimination preserves the solution set, so a solution obtained by back substitution can be checked directly in the original system.

## 5. Final Answer

- **Case 1:** Use back substitution because the coefficient matrix is triangular. The solution is
  \[
  \boxed{x=\frac52,\quad y=2.}
  \]
- **Case 2:** Reuse the known inverse:
  \[
  \boxed{x_i=A^{-1}b_i,\quad i=1,2,3.}
  \]
- **Case 3:** Use Gaussian elimination followed by back substitution. Computing a full inverse matrix is unnecessary when only one solution vector is required.
