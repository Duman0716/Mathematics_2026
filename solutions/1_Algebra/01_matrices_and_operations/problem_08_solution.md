# Exercise 8 — Row Operations and Their Reversibility

## 1. Problem Statement

For
\[
A=\begin{pmatrix}1&2&-1\\2&4&1\\-1&1&3\end{pmatrix},
\]
perform in order:
1. \(R_2\leftarrow R_2-2R_1\),
2. \(R_3\leftarrow R_3+R_1\),
3. interchange \(R_2\) and \(R_3\).

Write the matrix after each operation and state an operation that reverses each one.

## 2. Theoretical Background

An elementary row operation changes rows in one of three ways: (i) interchange two rows, (ii) multiply a row by a nonzero scalar, or (iii) add a multiple of one row to another row. Each is reversible:
- a row interchange is reversed by the same interchange;
- adding \(k\) times one row to another is reversed by adding \(-k\) times that row;
- multiplying by \(k\ne0\) is reversed by multiplying by \(1/k\).

The reversibility matters in Gaussian elimination because these operations preserve the solution set of a linear system when applied to its augmented matrix.

## 3. Detailed Step-by-Step Solution

### Step 1: Apply \(R_2\leftarrow R_2-2R_1\)

The original rows are \(R_1=(1,2,-1)\) and \(R_2=(2,4,1)\). First calculate
\[
2R_1=(2,4,-2).
\]
Then
\[
R_2-2R_1=(2,4,1)-(2,4,-2)=(0,0,3).
\]
The other rows remain unchanged:
\[
A_1=\begin{pmatrix}1&2&-1\\0&0&3\\-1&1&3\end{pmatrix}.
\]
The inverse operation is \(R_2\leftarrow R_2+2R_1\).

### Step 2: Apply \(R_3\leftarrow R_3+R_1\)

Use the current \(R_1=(1,2,-1)\) and \(R_3=(-1,1,3)\):
\[
R_3+R_1=(-1,1,3)+(1,2,-1)=(0,3,2).
\]
Thus
\[
A_2=\begin{pmatrix}1&2&-1\\0&0&3\\0&3&2\end{pmatrix}.
\]
The inverse operation is \(R_3\leftarrow R_3-R_1\).

### Step 3: Interchange \(R_2\) and \(R_3\)

Swap the second and third rows of \(A_2\):
\[
A_3=\begin{pmatrix}1&2&-1\\0&3&2\\0&0&3\end{pmatrix}.
\]
The inverse operation is to interchange \(R_2\) and \(R_3\) again.

## 4. Verification and Consistency Checks

Reverse the final sequence:
1. Swap rows 2 and 3 of \(A_3\), recovering \(A_2\).
2. Apply \(R_3\leftarrow R_3-R_1\), recovering \(A_1\).
3. Apply \(R_2\leftarrow R_2+2R_1\), recovering the original \(A\).

The calculations also check directly: \(R_2-2R_1=(0,0,3)\) and \(R_3+R_1=(0,3,2)\). Each row operation affects only the specified row(s).

## 5. Final Answer

\[
\boxed{A_1=\begin{pmatrix}1&2&-1\\0&0&3\\-1&1&3\end{pmatrix}}
\]
\[
\boxed{A_2=\begin{pmatrix}1&2&-1\\0&0&3\\0&3&2\end{pmatrix}}
\]
\[
\boxed{A_3=\begin{pmatrix}1&2&-1\\0&3&2\\0&0&3\end{pmatrix}}
\]

The reversing operations, in the same order as the original operations, are:
\[
\boxed{R_2\leftarrow R_2+2R_1;\quad
R_3\leftarrow R_3-R_1;\quad
\text{swap }R_2\text{ and }R_3.}
\]
