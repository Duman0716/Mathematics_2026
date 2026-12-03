# Exercise 11 — When Do Matrices Commute?

## 1. Problem Statement

Given
\[
A=\begin{pmatrix}1&1\\0&1\end{pmatrix},\qquad
B=\begin{pmatrix}a&b\\c&d\end{pmatrix},
\]
find the conditions on \(a,b,c,d\) for which \(AB=BA\), and describe all matrices \(B\) satisfying those conditions.

## 2. Theoretical Background

Two square matrices commute when their products in the two possible orders are equal:
\[
AB=BA.
\]
Equality of matrices means equality of corresponding entries. Therefore, the condition \(AB=BA\) produces a system of algebraic equations in the unknown entries of \(B\). Solving that system characterizes every matrix that commutes with the given \(A\).

## 3. Detailed Step-by-Step Solution

### Step 1: Calculate \(AB\)

\[
AB=
\begin{pmatrix}1&1\\0&1\end{pmatrix}
\begin{pmatrix}a&b\\c&d\end{pmatrix}
=
\begin{pmatrix}
a+c&b+d\\
c&d
\end{pmatrix}.
\]

### Step 2: Calculate \(BA\)

\[
BA=
\begin{pmatrix}a&b\\c&d\end{pmatrix}
\begin{pmatrix}1&1\\0&1\end{pmatrix}
=
\begin{pmatrix}
a&a+b\\
c&c+d
\end{pmatrix}.
\]

### Step 3: Equate corresponding entries

The equality \(AB=BA\) requires
\[
\begin{pmatrix}a+c&b+d\\c&d\end{pmatrix}
=
\begin{pmatrix}a&a+b\\c&c+d\end{pmatrix}.
\]
Thus,
\[
a+c=a,\qquad b+d=a+b,\qquad c=c,\qquad d=c+d.
\]
The first equation gives \(c=0\). The second gives \(d=a\). The fourth again gives \(c=0\), so it adds no new condition. There is no restriction on \(b\).

### Step 4: Describe the general form

Substitute \(c=0\) and \(d=a\) into \(B\):
\[
B=\begin{pmatrix}a&b\\0&a\end{pmatrix}.
\]
The parameters \(a\) and \(b\) may be any scalars (over the real numbers, any real values).

## 4. Verification and Consistency Checks

Substitute the proposed form into both products:
\[
A\begin{pmatrix}a&b\\0&a\end{pmatrix}
=\begin{pmatrix}a&a+b\\0&a\end{pmatrix},
\]
and
\[
\begin{pmatrix}a&b\\0&a\end{pmatrix}A
=\begin{pmatrix}a&a+b\\0&a\end{pmatrix}.
\]
The products are identical for every \(a,b\), proving that the conditions are both necessary and sufficient.

## 5. Final Answer

\[
\boxed{c=0,\qquad d=a,\qquad b\text{ is unrestricted}.}
\]
Equivalently, all matrices commuting with \(A\) are
\[
\boxed{B=\begin{pmatrix}a&b\\0&a\end{pmatrix},\quad a,b\in\mathbb R.}
\]
