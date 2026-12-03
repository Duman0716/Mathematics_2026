# Exercise 2 — Addition and Scalar Multiplication

## 1. Problem Statement

Given
\[
A=\begin{pmatrix}1&2\\-1&3\end{pmatrix},\qquad
B=\begin{pmatrix}4&-2\\0&5\end{pmatrix},
\]
compute \(A+B\), \(A-B\), and \(3A-2B\). Explain why matrix addition is possible only for matrices of the same size.

## 2. Theoretical Background

Two matrices can be added or subtracted only if they have the same number of rows and columns. When they do, the operation is performed entry by entry:
\[
(A\pm B)_{ij}=a_{ij}\pm b_{ij}.
\]
Scalar multiplication also acts entry by entry:
\[
(kA)_{ij}=ka_{ij}.
\]
The same-size condition is necessary because every entry of one matrix must have a corresponding entry in the other matrix.

## 3. Detailed Step-by-Step Solution

### Step 1: Check dimensions

Both \(A\) and \(B\) are \(2\times2\). Thus addition and subtraction are defined.

### Step 2: Calculate \(A+B\)

Add corresponding entries:
\[
A+B=
\begin{pmatrix}
1+4&2+(-2)\\
-1+0&3+5
\end{pmatrix}
=
\begin{pmatrix}5&0\\-1&8\end{pmatrix}.
\]

### Step 3: Calculate \(A-B\)

Subtract corresponding entries:
\[
A-B=
\begin{pmatrix}
1-4&2-(-2)\\
-1-0&3-5
\end{pmatrix}
=
\begin{pmatrix}-3&4\\-1&-2\end{pmatrix}.
\]

### Step 4: Calculate \(3A-2B\)

First multiply each entry of \(A\) by 3:
\[
3A=\begin{pmatrix}3&6\\-3&9\end{pmatrix}.
\]
Then multiply each entry of \(B\) by 2:
\[
2B=\begin{pmatrix}8&-4\\0&10\end{pmatrix}.
\]
Now subtract:
\[
3A-2B=
\begin{pmatrix}
3-8&6-(-4)\\
-3-0&9-10
\end{pmatrix}
=
\begin{pmatrix}-5&10\\-3&-1\end{pmatrix}.
\]

## 4. Verification and Consistency Checks

Check \(A+B\) by adding its result to \(A-B\):
\[
(A+B)+(A-B)=
\begin{pmatrix}5&0\\-1&8\end{pmatrix}
+
\begin{pmatrix}-3&4\\-1&-2\end{pmatrix}
=
\begin{pmatrix}2&4\\-2&6\end{pmatrix}=2A.
\]
This agrees with the identity \((A+B)+(A-B)=2A\).

For the linear combination, direct entry checks give \(3(1)-2(4)=-5\), \(3(2)-2(-2)=10\), \(3(-1)-2(0)=-3\), and \(3(3)-2(5)=-1\), matching every entry.

## 5. Final Answer

\[
\boxed{A+B=\begin{pmatrix}5&0\\-1&8\end{pmatrix}}
\]
\[
\boxed{A-B=\begin{pmatrix}-3&4\\-1&-2\end{pmatrix}}
\]
\[
\boxed{3A-2B=\begin{pmatrix}-5&10\\-3&-1\end{pmatrix}}
\]

Addition and subtraction are defined only for matrices of identical dimensions because corresponding entries must be paired.
