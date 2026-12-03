# Exercise 13 — A Recurrence Written in Matrix Form

## 1. Problem Statement

Let

$$
F=\begin{pmatrix}
1&1\\
1&0
\end{pmatrix}.
$$

Complete the following tasks:

1. Compute $F^2$, $F^3$, $F^4$, and $F^5$.
2. Compare the entries of these matrices with the Fibonacci sequence $0,1,1,2,3,5,8,\ldots$.
3. Derive and justify a general formula for $F^n$ using mathematical induction.
4. Compute $F\begin{pmatrix}a\\b\end{pmatrix}$ and explain how this transformation performs one step of the Fibonacci recurrence.

## 2. Theoretical Background and Concepts

The Fibonacci sequence is defined by

$$
f_0=0,\qquad f_1=1,
$$

and the recurrence relation

$$
f_{n+1}=f_n+f_{n-1},\qquad n\geq1.
$$

Matrix multiplication can update a pair of consecutive Fibonacci numbers at once. The matrix $F$ transforms the current pair into the next pair.

## 3. Detailed Step-by-Step Solution

### A. Compute the First Four Powers

First, calculate $F^2$:

$$
\begin{aligned}
F^2
&=FF\\
&=
\begin{pmatrix}1&1\\1&0\end{pmatrix}
\begin{pmatrix}1&1\\1&0\end{pmatrix}\\
&=
\begin{pmatrix}
1\cdot1+1\cdot1&1\cdot1+1\cdot0\\
1\cdot1+0\cdot1&1\cdot1+0\cdot0
\end{pmatrix}\\
&=
\begin{pmatrix}2&1\\1&1\end{pmatrix}.
\end{aligned}
$$

Multiplying by another copy of $F$ gives

$$
\begin{aligned}
F^3
&=F^2F\\
&=
\begin{pmatrix}2&1\\1&1\end{pmatrix}
\begin{pmatrix}1&1\\1&0\end{pmatrix}\\
&=
\begin{pmatrix}3&2\\2&1\end{pmatrix}.
\end{aligned}
$$

Similarly,

$$
\begin{aligned}
F^4
&=F^3F\\
&=
\begin{pmatrix}3&2\\2&1\end{pmatrix}
\begin{pmatrix}1&1\\1&0\end{pmatrix}\\
&=
\begin{pmatrix}5&3\\3&2\end{pmatrix}.
\end{aligned}
$$

Finally,

$$
\begin{aligned}
F^5
&=F^4F\\
&=
\begin{pmatrix}5&3\\3&2\end{pmatrix}
\begin{pmatrix}1&1\\1&0\end{pmatrix}\\
&=
\begin{pmatrix}8&5\\5&3\end{pmatrix}.
\end{aligned}
$$

### B. Identify the Fibonacci Pattern

Recall the Fibonacci sequence:

$$
0,\ 1,\ 1,\ 2,\ 3,\ 5,\ 8,\ldots
$$

The entries of the matrix powers follow the pattern

$$
F^2=
\begin{pmatrix}2&1\\1&1\end{pmatrix},
\quad
F^3=
\begin{pmatrix}3&2\\2&1\end{pmatrix},
$$

$$
F^4=
\begin{pmatrix}5&3\\3&2\end{pmatrix},
\quad
F^5=
\begin{pmatrix}8&5\\5&3\end{pmatrix}.
$$

The entries are consecutive Fibonacci numbers. This suggests the general formula

$$
\boxed{
F^n=
\begin{pmatrix}
f_{n+1}&f_n\\
f_n&f_{n-1}
\end{pmatrix}
}
\qquad n\geq1.
$$

### C. Prove the Formula by Mathematical Induction

**Base case:** For $n=1$,

$$
F^1=
\begin{pmatrix}1&1\\1&0\end{pmatrix}.
$$

Since $f_2=1$, $f_1=1$, and $f_0=0$, we have

$$
\begin{pmatrix}
f_2&f_1\\
f_1&f_0
\end{pmatrix}
=
\begin{pmatrix}1&1\\1&0\end{pmatrix}
=F.
$$

Thus, the formula holds for $n=1$.

**Inductive hypothesis:** Assume that for some integer $n\geq1$,

$$
F^n=
\begin{pmatrix}
f_{n+1}&f_n\\
f_n&f_{n-1}
\end{pmatrix}.
$$

**Inductive step:** We must show that the formula also holds for $n+1$.

Multiplying by $F$ gives

$$
\begin{aligned}
F^{n+1}
&=F^nF\\
&=
\begin{pmatrix}
f_{n+1}&f_n\\
f_n&f_{n-1}
\end{pmatrix}
\begin{pmatrix}1&1\\1&0\end{pmatrix}\\
&=
\begin{pmatrix}
f_{n+1}+f_n&f_{n+1}\\
f_n+f_{n-1}&f_n
\end{pmatrix}.
\end{aligned}
$$

Using the Fibonacci recurrence,

$$
f_{n+1}+f_n=f_{n+2}
$$

and

$$
f_n+f_{n-1}=f_{n+1},
$$

we obtain

$$
F^{n+1}=
\begin{pmatrix}
f_{n+2}&f_{n+1}\\
f_{n+1}&f_n
\end{pmatrix}.
$$

This is exactly the proposed formula with $n+1$ in place of $n$.

Therefore, by mathematical induction,

$$
\boxed{
F^n=
\begin{pmatrix}
f_{n+1}&f_n\\
f_n&f_{n-1}
\end{pmatrix}
\qquad n\geq1.
}
$$

### D. Explain the Recurrence Step for a General Vector

Consider a general column vector:

$$
\begin{aligned}
F\begin{pmatrix}a\\b\end{pmatrix}
&=
\begin{pmatrix}1&1\\1&0\end{pmatrix}
\begin{pmatrix}a\\b\end{pmatrix}\\
&=
\begin{pmatrix}a+b\\a\end{pmatrix}.
\end{aligned}
$$

The new first component is the sum of the two previous components, while the new second component is the previous first component.

In particular, if the current state is

$$
\begin{pmatrix}f_n\\f_{n-1}\end{pmatrix},
$$

then applying $F$ gives

$$
F\begin{pmatrix}f_n\\f_{n-1}\end{pmatrix}
=
\begin{pmatrix}
f_n+f_{n-1}\\
f_n
\end{pmatrix}
=
\begin{pmatrix}f_{n+1}\\f_n\end{pmatrix}.
$$

Thus, multiplication by $F$ performs exactly one step of the Fibonacci recurrence.

## 4. Verification and Consistency Checks

The general formula reproduces the directly calculated powers.

For $n=2$,

$$
F^2=
\begin{pmatrix}f_3&f_2\\f_2&f_1\end{pmatrix}
=
\begin{pmatrix}2&1\\1&1\end{pmatrix}.
$$

For $n=5$,

$$
F^5=
\begin{pmatrix}f_6&f_5\\f_5&f_4\end{pmatrix}
=
\begin{pmatrix}8&5\\5&3\end{pmatrix}.
$$

Both agree with the direct calculations. The general induction proof establishes the formula for every integer $n\geq1$.

The vector calculation also confirms that applying $F$ updates a pair of consecutive Fibonacci numbers to the next pair.

## 5. Final Answer

The first four powers are

$$
\boxed{
F^2=\begin{pmatrix}2&1\\1&1\end{pmatrix}
}
$$

$$
\boxed{
F^3=\begin{pmatrix}3&2\\2&1\end{pmatrix}
}
$$

$$
\boxed{
F^4=\begin{pmatrix}5&3\\3&2\end{pmatrix}
}
$$

$$
\boxed{
F^5=\begin{pmatrix}8&5\\5&3\end{pmatrix}
}
$$

The general formula is

$$
\boxed{
F^n=
\begin{pmatrix}
f_{n+1}&f_n\\
f_n&f_{n-1}
\end{pmatrix},
\qquad n\geq1.
}
$$

For a general vector,

$$
\boxed{
F\begin{pmatrix}a\\b\end{pmatrix}
=
\begin{pmatrix}a+b\\a\end{pmatrix}.
}
$$

**Conclusion:** The matrix $F$ encodes the Fibonacci recurrence. Its powers contain consecutive Fibonacci numbers, and multiplying a vector by $F$ advances the sequence by one step.
