# Exercise 15. Classifying Three Systems

## 1. Problem Statement

Classify each system as having exactly one solution, infinitely many solutions, or no solution. Perform only as much elimination as necessary.

**System 1**

\[
\begin{cases}
x+y=2,\\
x-y=0.
\end{cases}
\]

**System 2**

\[
\begin{cases}
x+y=2,\\
2x+2y=4.
\end{cases}
\]

**System 3**

\[
\begin{cases}
x+y=2,\\
2x+2y=5.
\end{cases}
\]

## 2. Theoretical Background

Gaussian elimination identifies the number of solutions from the resulting rows.

- A pivot in every variable column gives exactly one solution, provided the system is consistent.
- A consistent system with at least one free variable has infinitely many solutions.
- A row representing \(0=c\), where \(c\ne0\), indicates no solution.

## 3. Detailed Step-by-Step Solution

### System 1

The augmented matrix is

\[
\left[
\begin{array}{cc|c}
1&1&2\\
1&-1&0
\end{array}
\right].
\]

Apply

\[
R_2\leftarrow R_2-R_1.
\]

The new second row is

\[
(1,-1\mid0)-(1,1\mid2)
=(0,-2\mid-2).
\]

Thus,

\[
\left[
\begin{array}{cc|c}
1&1&2\\
0&-2&-2
\end{array}
\right].
\]

The second row gives

\[
-2y=-2
\quad\Longrightarrow\quad y=1.
\]

The first row then gives

\[
x+1=2
\quad\Longrightarrow\quad x=1.
\]

There is a pivot in both variable columns and no contradiction. Therefore, System 1 has exactly one solution.

\[
\boxed{(x,y)=(1,1)}
\]

### System 2

The augmented matrix is

\[
\left[
\begin{array}{cc|c}
1&1&2\\
2&2&4
\end{array}
\right].
\]

Apply

\[
R_2\leftarrow R_2-2R_1.
\]

The second row becomes

\[
(2,2\mid4)-2(1,1\mid2)
=(0,0\mid0).
\]

The resulting matrix is

\[
\left[
\begin{array}{cc|c}
1&1&2\\
0&0&0
\end{array}
\right].
\]

The only independent equation is

\[
x+y=2.
\]

Let \(y=s\), where \(s\in\mathbb R\). Then

\[
x=2-s.
\]

Therefore,

\[
\boxed{(x,y)=(2-s,s),\quad s\in\mathbb R.}
\]

The system is consistent and has one free variable, so it has infinitely many solutions.

### System 3

The augmented matrix is

\[
\left[
\begin{array}{cc|c}
1&1&2\\
2&2&5
\end{array}
\right].
\]

Apply

\[
R_2\leftarrow R_2-2R_1.
\]

The second row becomes

\[
(2,2\mid5)-2(1,1\mid2)
=(0,0\mid1).
\]

The resulting matrix is

\[
\left[
\begin{array}{cc|c}
1&1&2\\
0&0&1
\end{array}
\right].
\]

The second row represents

\[
0=1,
\]

which is impossible. Therefore, System 3 has no solution.

## 4. Verification and Consistency Checks

**System 1:** Substitute \((1,1)\):

\[
1+1=2,\qquad 1-1=0.
\]

Both equations hold.

**System 2:** The second equation is exactly twice the first:

\[
2(x+y)=2(2)
\quad\Longrightarrow\quad
2x+2y=4.
\]

Thus, it adds no new restriction. Every point on the line \(x+y=2\) is a solution.

**System 3:** Doubling the first equation gives

\[
2x+2y=4,
\]

but the second equation requires

\[
2x+2y=5.
\]

The same expression cannot equal both \(4\) and \(5\), confirming inconsistency.

## 5. Final Answer

\[
\boxed{
\begin{array}{c|c}
\text{System}&\text{Classification}\\
\hline
1&\text{Exactly one solution}\\
2&\text{Infinitely many solutions}\\
3&\text{No solution}
\end{array}
}
\]

The three systems demonstrate the three basic possibilities:

- **System 1:** two independent equations determine one point.
- **System 2:** the equations are dependent and describe the same line.
- **System 3:** the equations contradict each other and have no common point.
