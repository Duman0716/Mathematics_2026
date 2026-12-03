# Exercise 15 — Associativity of Multiplication and Different Calculation Paths

## 1. Problem Statement

Given
\[
A=\begin{pmatrix}1&2&0\\0&1&1\end{pmatrix},\quad
B=\begin{pmatrix}1&0\\2&1\\-1&3\end{pmatrix},\quad
C=\begin{pmatrix}2&1\\0&-1\end{pmatrix},
\]
compute \((AB)C\) and \(A(BC)\). Compare the results and the number of intermediate operations. Explain associativity in this example.

## 2. Theoretical Background

Matrix multiplication is associative:
\[
(AB)C=A(BC)
\]
whenever all products are defined. Associativity means that changing the grouping does not change the final result; it does not mean that the order of the factors can be rearranged.

Here the dimensions are \(A:2\times3\), \(B:3\times2\), and \(C:2\times2\). Both groupings are defined:
- \(AB\) is \(2\times2\), so \((AB)C\) is defined;
- \(BC\) is \(3\times2\), so \(A(BC)\) is defined.

## 3. Detailed Step-by-Step Solution

### Step 1: Calculate \(AB\)

\[
AB=
\begin{pmatrix}
1(1)+2(2)+0(-1)&1(0)+2(1)+0(3)\\
0(1)+1(2)+1(-1)&0(0)+1(1)+1(3)
\end{pmatrix}
=
\begin{pmatrix}5&2\\1&4\end{pmatrix}.
\]

### Step 2: Calculate \((AB)C\)

\[
(AB)C=
\begin{pmatrix}5&2\\1&4\end{pmatrix}
\begin{pmatrix}2&1\\0&-1\end{pmatrix}
=
\begin{pmatrix}
5(2)+2(0)&5(1)+2(-1)\\
1(2)+4(0)&1(1)+4(-1)
\end{pmatrix}
=
\begin{pmatrix}10&3\\2&-3\end{pmatrix}.
\]

### Step 3: Calculate \(BC\)

\[
BC=
\begin{pmatrix}1&0\\2&1\\-1&3\end{pmatrix}
\begin{pmatrix}2&1\\0&-1\end{pmatrix}
=
\begin{pmatrix}
2&1\\
4&1\\
-2&-4
\end{pmatrix}.
\]
For example, the third row is
\[
((-1)(2)+3(0),\;(-1)(1)+3(-1))=(-2,-4).
\]

### Step 4: Calculate \(A(BC)\)

\[
A(BC)=
\begin{pmatrix}1&2&0\\0&1&1\end{pmatrix}
\begin{pmatrix}2&1\\4&1\\-2&-4\end{pmatrix}
\]
\[
=
\begin{pmatrix}
1(2)+2(4)+0(-2)&1(1)+2(1)+0(-4)\\
0(2)+1(4)+1(-2)&0(1)+1(1)+1(-4)
\end{pmatrix}
=
\begin{pmatrix}10&3\\2&-3\end{pmatrix}.
\]

## 4. Verification and Consistency Checks

Both paths produce
\[
(AB)C=\begin{pmatrix}10&3\\2&-3\end{pmatrix}
=A(BC).
\]
This verifies associativity for the given matrices.

Each path requires two matrix multiplications: first one intermediate product, then multiplication by the remaining matrix. The number of matrix-product stages is therefore the same here. The number of scalar arithmetic operations can differ in other dimension configurations, which is why choosing a grouping can matter computationally even though the mathematical result is unchanged.

## 5. Final Answer

\[
\boxed{(AB)C=A(BC)=\begin{pmatrix}10&3\\2&-3\end{pmatrix}.}
\]
Associativity allows the grouping of compatible matrix products to change without changing the result. It does not allow the factors themselves to be reordered.
