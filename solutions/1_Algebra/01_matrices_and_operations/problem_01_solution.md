# Exercise 1 — Matrix Size and Entries

## 1. Problem Statement

Given
\[
A=\begin{pmatrix}2&-1&3\\0&4&5\end{pmatrix},\qquad
B=\begin{pmatrix}1&0\\-2&3\\4&1\end{pmatrix}.
\]

We must (1) state the sizes of \(A\) and \(B\), (2) identify \(a_{12},a_{23},b_{21},b_{32}\), and (3) write the second row of \(A\) and the first column of \(B\) as vectors.

## 2. Theoretical Background

The size (or dimension) of a matrix is written as \(m\times n\), where \(m\) is the number of rows and \(n\) is the number of columns. An entry \(a_{ij}\) is the element in row \(i\), column \(j\). A row vector is a single row; a column vector is a single column.

The first index always identifies the row, and the second identifies the column. This convention is essential because reversing the indices generally selects a different entry.

## 3. Detailed Step-by-Step Solution

### Step 1: Determine the matrix sizes

Matrix \(A\) has two horizontal rows and three vertical columns. Therefore,
\[
\operatorname{size}(A)=2\times3.
\]
Matrix \(B\) has three rows and two columns. Therefore,
\[
\operatorname{size}(B)=3\times2.
\]

### Step 2: Read the requested entries

For \(a_{12}\), select row 1, column 2 of \(A\). The first row is \((2,-1,3)\), so \(a_{12}=-1\).

For \(a_{23}\), select row 2, column 3. The second row is \((0,4,5)\), so \(a_{23}=5\).

For \(b_{21}\), select row 2, column 1 of \(B\). This gives \(b_{21}=-2\).

For \(b_{32}\), select row 3, column 2. This gives \(b_{32}=1\).

### Step 3: Write the requested row and column as vectors

The second row of \(A\) is
\[
\begin{pmatrix}0&4&5\end{pmatrix}.
\]
The first column of \(B\) is
\[
\begin{pmatrix}1\\-2\\4\end{pmatrix}.
\]

## 4. Verification and Consistency Checks

The listed entries can be checked directly against their row-column positions:
- Row 1, column 2 of \(A\) is \(-1\).
- Row 2, column 3 of \(A\) is \(5\).
- Row 2, column 1 of \(B\) is \(-2\).
- Row 3, column 2 of \(B\) is \(1\).

The extracted second row of \(A\) contains three entries, consistent with the three columns of \(A\). The extracted first column of \(B\) contains three entries, consistent with the three rows of \(B\).

## 5. Final Answer

\[
\boxed{\operatorname{size}(A)=2\times3,\qquad
\operatorname{size}(B)=3\times2}
\]
\[
\boxed{a_{12}=-1,\quad a_{23}=5,\quad b_{21}=-2,\quad b_{32}=1}
\]
\[
\boxed{\text{Second row of }A=(0,4,5),\qquad
\text{first column of }B=\begin{pmatrix}1\\-2\\4\end{pmatrix}}
\]
