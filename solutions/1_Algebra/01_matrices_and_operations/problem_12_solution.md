# Exercise 12 — Formula for a Matrix Power

## 1. Problem Statement

Let

$$
A=\begin{pmatrix}
1&1\\
0&1
\end{pmatrix}.
$$

Complete the following tasks:

1. Compute $A^2$.
2. Compute $A^3$.
3. Compute $A^4$.
4. Conjecture a general formula for $A^n$.
5. Prove the formula using mathematical induction.

## 2. Theoretical Background and Concepts

A matrix power represents repeated matrix multiplication. For a square matrix $A$,

$$
A^n=\underbrace{A\cdot A\cdots A}_{n\text{ factors}}.
$$

Mathematical induction proves a general formula by establishing a base case and showing that if the formula holds for $n$, then it also holds for $n+1$.

## 3. Detailed Step-by-Step Solution

### A. Compute $A^2$

$$
\begin{aligned}
A^2
&=AA\\
&=
\begin{pmatrix}1&1\\0&1\end{pmatrix}
\begin{pmatrix}1&1\\0&1\end{pmatrix}\\
&=
\begin{pmatrix}
1\cdot1+1\cdot0&1\cdot1+1\cdot1\\
0\cdot1+1\cdot0&0\cdot1+1\cdot1
\end{pmatrix}\\
&=
\begin{pmatrix}1&2\\0&1\end{pmatrix}.
\end{aligned}
$$

The upper-right entry is $1\cdot1+1\cdot1=2$.

### B. Compute $A^3$

Multiplying once more,

$$
\begin{aligned}
A^3
&=A^2A\\
&=
\begin{pmatrix}1&2\\0&1\end{pmatrix}
\begin{pmatrix}1&1\\0&1\end{pmatrix}\\
&=
\begin{pmatrix}
1\cdot1+2\cdot0&1\cdot1+2\cdot1\\
0\cdot1+1\cdot0&0\cdot1+1\cdot1
\end{pmatrix}\\
&=
\begin{pmatrix}1&3\\0&1\end{pmatrix}.
\end{aligned}
$$

The upper-right entry is $1\cdot1+2\cdot1=3$.

### C. Compute $A^4$

Similarly,

$$
\begin{aligned}
A^4
&=A^3A\\
&=
\begin{pmatrix}1&3\\0&1\end{pmatrix}
\begin{pmatrix}1&1\\0&1\end{pmatrix}\\
&=
\begin{pmatrix}
1\cdot1+3\cdot0&1\cdot1+3\cdot1\\
0\cdot1+1\cdot0&0\cdot1+1\cdot1
\end{pmatrix}\\
&=
\begin{pmatrix}1&4\\0&1\end{pmatrix}.
\end{aligned}
$$

The upper-right entry is $1\cdot1+3\cdot1=4$.

### D. Conjecture the General Formula

The first powers are

$$
A^2=\begin{pmatrix}1&2\\0&1\end{pmatrix},
\quad
A^3=\begin{pmatrix}1&3\\0&1\end{pmatrix},
\quad
A^4=\begin{pmatrix}1&4\\0&1\end{pmatrix}.
$$

The upper-right entry equals the exponent, suggesting the general formula

$$
\boxed{
A^n=\begin{pmatrix}1&n\\0&1\end{pmatrix}
}
\qquad \text{for integers }n\geq1.
$$

### E. Inductive Verification

**Base case:** For $n=1$,

$$
A^1=
\begin{pmatrix}1&1\\0&1\end{pmatrix}.
$$

This agrees with the proposed formula, so the base case holds.

**Inductive hypothesis:** Assume that the formula holds for some integer $n\geq1$:

$$
A^n=\begin{pmatrix}1&n\\0&1\end{pmatrix}.
$$

**Inductive step:** We must show that the formula also holds for $n+1$.

Multiplying by $A$ gives

$$
\begin{aligned}
A^{n+1}
&=A^nA\\
&=
\begin{pmatrix}1&n\\0&1\end{pmatrix}
\begin{pmatrix}1&1\\0&1\end{pmatrix}\\
&=
\begin{pmatrix}
1\cdot1+n\cdot0&1\cdot1+n\cdot1\\
0\cdot1+1\cdot0&0\cdot1+1\cdot1
\end{pmatrix}\\
&=
\begin{pmatrix}1&n+1\\0&1\end{pmatrix}.
\end{aligned}
$$

This is exactly the proposed formula with $n+1$ in place of $n$.

Therefore, the inductive step holds.

By mathematical induction, the formula is true for every integer $n\geq1$.

## 4. Verification and Consistency Checks

Substituting $n=2,3,4$ into the general formula gives

$$
A^2=\begin{pmatrix}1&2\\0&1\end{pmatrix},
$$

$$
A^3=\begin{pmatrix}1&3\\0&1\end{pmatrix},
$$

and

$$
A^4=\begin{pmatrix}1&4\\0&1\end{pmatrix}.
$$

These results agree with the direct calculations.

The induction proof establishes that the formula holds for every integer $n\geq1$, not merely for the first few examples.

## 5. Final Answer

The general formula for the powers of $A$ is

$$
\boxed{
A^n=\begin{pmatrix}1&n\\0&1\end{pmatrix}
\qquad(n\geq1).
}
$$

This formula is justified by mathematical induction.
