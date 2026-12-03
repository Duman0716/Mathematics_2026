# Exercise 5 — Matrix Times Vector

## 1. Problem Statement

Let
\[
A=\begin{pmatrix}2&-1\\1&3\end{pmatrix},\qquad
x=\begin{pmatrix}4\\2\end{pmatrix}.
\]
Compute \(Ax\), then express it as a linear combination of the columns of \(A\), using the entries of \(x\) as coefficients.

## 2. Theoretical Background

An \(m\times n\) matrix can multiply an \(n\)-component column vector, producing an \(m\)-component vector. Each output entry is a row-column dot product. Equivalently, if the columns of \(A\) are \(a_1,\ldots,a_n\) and \(x=(x_1,\ldots,x_n)^T\), then
\[
Ax=x_1a_1+\cdots+x_na_n.
\]
This follows by distributing the matrix-vector product across the columns.

## 3. Detailed Step-by-Step Solution

### Step 1: Check dimensions

\(A\) is \(2\times2\) and \(x\) is \(2\times1\). The inner dimensions agree, so \(Ax\) is defined and is \(2\times1\).

### Step 2: Calculate using row-column products

\[
Ax=
\begin{pmatrix}
2\cdot4+(-1)\cdot2\\
1\cdot4+3\cdot2
\end{pmatrix}
=
\begin{pmatrix}
8-2\\4+6
\end{pmatrix}
=
\begin{pmatrix}6\\10\end{pmatrix}.
\]

### Step 3: Express the result using the columns of \(A\)

The columns of \(A\) are
\[
a_1=\begin{pmatrix}2\\1\end{pmatrix},\qquad
a_2=\begin{pmatrix}-1\\3\end{pmatrix}.
\]
The vector \(x\) has coefficients \(4\) and \(2\). Therefore,
\[
Ax=4a_1+2a_2
=4\begin{pmatrix}2\\1\end{pmatrix}
+2\begin{pmatrix}-1\\3\end{pmatrix}.
\]
Calculate each scaled vector and add:
\[
=\begin{pmatrix}8\\4\end{pmatrix}
+\begin{pmatrix}-2\\6\end{pmatrix}
=\begin{pmatrix}6\\10\end{pmatrix}.
\]

## 4. Verification and Consistency Checks

The column-combination calculation gives \((6,10)^T\), exactly the same vector as the direct row-column calculation. The first coordinate is \(4(2)+2(-1)=6\), and the second is \(4(1)+2(3)=10\). This independently confirms the result.

## 5. Final Answer

\[
\boxed{Ax=\begin{pmatrix}6\\10\end{pmatrix}
=4\begin{pmatrix}2\\1\end{pmatrix}
+2\begin{pmatrix}-1\\3\end{pmatrix}.}
\]
