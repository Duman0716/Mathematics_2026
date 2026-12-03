# Exercise 12 — Formula for a Matrix Power

## 1. Problem Statement

Let
\[
A=\begin{pmatrix}1&1\\0&1\end{pmatrix}.
\]
Compute \(A^2,A^3,A^4\), formulate a conjecture for \(A^n\), and prove the formula by assuming it holds for \(n\), multiplying by \(A\), and deriving the expression for \(n+1\).

## 2. Theoretical Background

A matrix power is repeated multiplication: \(A^{n+1}=A^nA\). A pattern observed in the first few powers can suggest a general formula, but checking finitely many cases does not prove it for every positive integer. Mathematical induction supplies a proof:
1. verify the base case;
2. assume the statement for an arbitrary \(n\);
3. use that assumption to prove the statement for \(n+1\).

## 3. Detailed Step-by-Step Solution

### Step 1: Compute \(A^2\)

\[
A^2=
\begin{pmatrix}1&1\\0&1\end{pmatrix}
\begin{pmatrix}1&1\\0&1\end{pmatrix}
=
\begin{pmatrix}1&2\\0&1\end{pmatrix}.
\]

### Step 2: Compute \(A^3=A^2A\)

\[
A^3=
\begin{pmatrix}1&2\\0&1\end{pmatrix}
\begin{pmatrix}1&1\\0&1\end{pmatrix}
=
\begin{pmatrix}1&3\\0&1\end{pmatrix}.
\]

### Step 3: Compute \(A^4=A^3A\)

\[
A^4=
\begin{pmatrix}1&3\\0&1\end{pmatrix}
\begin{pmatrix}1&1\\0&1\end{pmatrix}
=
\begin{pmatrix}1&4\\0&1\end{pmatrix}.
\]

The upper-right entry increases by one each time, while the diagonal entries remain 1 and the lower-left entry remains 0. This suggests
\[
A^n=\begin{pmatrix}1&n\\0&1\end{pmatrix}.
\]

### Step 4: Prove the formula by induction

**Base case:** For \(n=1\),
\[
A^1=A=\begin{pmatrix}1&1\\0&1\end{pmatrix}
=\begin{pmatrix}1&1\\0&1\end{pmatrix},
\]
so the formula holds.

**Inductive hypothesis:** Assume for some positive integer \(n\) that
\[
A^n=\begin{pmatrix}1&n\\0&1\end{pmatrix}.
\]

**Inductive step:** Multiply this assumed expression by \(A\):
\[
A^{n+1}=A^nA
=\begin{pmatrix}1&n\\0&1\end{pmatrix}
\begin{pmatrix}1&1\\0&1\end{pmatrix}.
\]
Calculate each entry:
\[
A^{n+1}
=\begin{pmatrix}
1(1)+n(0)&1(1)+n(1)\\
0(1)+1(0)&0(1)+1(1)
\end{pmatrix}
=\begin{pmatrix}1&n+1\\0&1\end{pmatrix}.
\]
This is exactly the proposed formula with \(n\) replaced by \(n+1\). Therefore the statement holds for \(n+1\). By mathematical induction, it holds for every positive integer \(n\).

## 4. Verification and Consistency Checks

The formula gives:
- \(n=2:\ \begin{pmatrix}1&2\\0&1\end{pmatrix}=A^2\);
- \(n=3:\ \begin{pmatrix}1&3\\0&1\end{pmatrix}=A^3\);
- \(n=4:\ \begin{pmatrix}1&4\\0&1\end{pmatrix}=A^4\).

These agree with the direct calculations. The induction step proves that no later positive integer case is left unchecked.

## 5. Final Answer

\[
\boxed{A^2=\begin{pmatrix}1&2\\0&1\end{pmatrix},\quad
A^3=\begin{pmatrix}1&3\\0&1\end{pmatrix},\quad
A^4=\begin{pmatrix}1&4\\0&1\end{pmatrix}}
\]
and, for every positive integer \(n\),
\[
\boxed{A^n=\begin{pmatrix}1&n\\0&1\end{pmatrix}.}
\]
