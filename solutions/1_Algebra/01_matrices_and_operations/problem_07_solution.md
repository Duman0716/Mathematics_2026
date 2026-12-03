# Exercise 7 — Identity Matrix, Zero Matrix, and Powers

## 1. Problem Statement

For
\[
A=\begin{pmatrix}2&1\\0&2\end{pmatrix},
\]
compute \(AI\), \(IA\), \(A+0\), \(A^2\), and \(A^3\). Explain the roles of the identity matrix \(I\) and zero matrix \(0\), and describe the pattern in successive powers.

## 2. Theoretical Background

For square matrices, the identity matrix
\[
I=\begin{pmatrix}1&0\\0&1\end{pmatrix}
\]
acts as the multiplicative identity: \(AI=IA=A\). The zero matrix has all entries equal to zero and acts as the additive identity: \(A+0=A\).

A positive integer power is repeated matrix multiplication:
\(A^2=AA\), \(A^3=AAA\). Matrix multiplication is not entrywise, so powers must be computed with row-column products.

## 3. Detailed Step-by-Step Solution

### Step 1: Multiply by the identity

\[
AI=
\begin{pmatrix}2&1\\0&2\end{pmatrix}
\begin{pmatrix}1&0\\0&1\end{pmatrix}
=
\begin{pmatrix}2&1\\0&2\end{pmatrix}=A.
\]
Similarly,
\[
IA=
\begin{pmatrix}1&0\\0&1\end{pmatrix}
\begin{pmatrix}2&1\\0&2\end{pmatrix}
=
\begin{pmatrix}2&1\\0&2\end{pmatrix}=A.
\]

### Step 2: Add the zero matrix

\[
A+0=
\begin{pmatrix}2&1\\0&2\end{pmatrix}
+\begin{pmatrix}0&0\\0&0\end{pmatrix}
=\begin{pmatrix}2&1\\0&2\end{pmatrix}.
\]

### Step 3: Calculate \(A^2\)

\[
A^2=AA=
\begin{pmatrix}
2(2)+1(0)&2(1)+1(2)\\
0(2)+2(0)&0(1)+2(2)
\end{pmatrix}
=
\begin{pmatrix}4&4\\0&4\end{pmatrix}.
\]

### Step 4: Calculate \(A^3=A^2A\)

\[
A^3=
\begin{pmatrix}4&4\\0&4\end{pmatrix}
\begin{pmatrix}2&1\\0&2\end{pmatrix}
=
\begin{pmatrix}
4(2)+4(0)&4(1)+4(2)\\
0(2)+4(0)&0(1)+4(2)
\end{pmatrix}
=
\begin{pmatrix}8&12\\0&8\end{pmatrix}.
\]

## 4. Verification and Consistency Checks

Multiplying \(A^2\) by \(A\) gives the displayed \(A^3\). The diagonal entries follow \(2,4,8\), which are \(2^1,2^2,2^3\). The upper-right entries are \(1,4,12\); for these powers the values are \(n2^{n-1}\) for \(n=1,2,3\). Thus the pattern is consistent with
\[
A^n=\begin{pmatrix}2^n&n2^{n-1}\\0&2^n\end{pmatrix}\quad(n\ge1).
\]
This pattern can also be justified by writing \(A=2I+N\), where \(N=\begin{pmatrix}0&1\\0&0\end{pmatrix}\) and \(N^2=0\). The binomial expansion then has only its first two terms:
\((2I+N)^n=2^nI+n2^{n-1}N\).

## 5. Final Answer

\[
\boxed{AI=IA=A=\begin{pmatrix}2&1\\0&2\end{pmatrix}},\qquad
\boxed{A+0=A}
\]
\[
\boxed{A^2=\begin{pmatrix}4&4\\0&4\end{pmatrix}},\qquad
\boxed{A^3=\begin{pmatrix}8&12\\0&8\end{pmatrix}}.
\]
For \(n\ge1\), the observed general pattern is
\[
\boxed{A^n=\begin{pmatrix}2^n&n2^{n-1}\\0&2^n\end{pmatrix}.}
\]
