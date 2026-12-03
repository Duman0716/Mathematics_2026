# Exercise 13 — A Recurrence Written in Matrix Form

## 1. Problem Statement

Let
\[
F=\begin{pmatrix}1&1\\1&0\end{pmatrix}.
\]
Compute \(F^2,F^3,F^4,F^5\), compare the entries with the sequence
\(0,1,1,2,3,5,8,\ldots\), and explain the relationship. Also compute
\(F\begin{pmatrix}a\\b\end{pmatrix}\) and explain how it performs one recurrence step.

## 2. Theoretical Background

The Fibonacci sequence is defined by
\[
f_0=0,\quad f_1=1,\quad f_{n+1}=f_n+f_{n-1}\quad(n\ge1).
\]
A matrix can encode this recurrence by storing two consecutive terms in a vector. Specifically,
\[
F\begin{pmatrix}a\\b\end{pmatrix}
=\begin{pmatrix}a+b\\a\end{pmatrix}.
\]
Thus a state containing two consecutive terms is changed into the next state. Repeated multiplication applies the recurrence repeatedly.

## 3. Detailed Step-by-Step Solution

### Step 1: Compute \(F^2\)

\[
F^2=
\begin{pmatrix}1&1\\1&0\end{pmatrix}
\begin{pmatrix}1&1\\1&0\end{pmatrix}
=
\begin{pmatrix}2&1\\1&1\end{pmatrix}.
\]

### Step 2: Compute \(F^3=F^2F\)

\[
F^3=
\begin{pmatrix}2&1\\1&1\end{pmatrix}
\begin{pmatrix}1&1\\1&0\end{pmatrix}
=
\begin{pmatrix}3&2\\2&1\end{pmatrix}.
\]

### Step 3: Compute \(F^4=F^3F\)

\[
F^4=
\begin{pmatrix}3&2\\2&1\end{pmatrix}
\begin{pmatrix}1&1\\1&0\end{pmatrix}
=
\begin{pmatrix}5&3\\3&2\end{pmatrix}.
\]

### Step 4: Compute \(F^5=F^4F\)

\[
F^5=
\begin{pmatrix}5&3\\3&2\end{pmatrix}
\begin{pmatrix}1&1\\1&0\end{pmatrix}
=
\begin{pmatrix}8&5\\5&3\end{pmatrix}.
\]

### Step 5: Identify the Fibonacci pattern

The powers have the form
\[
F^n=\begin{pmatrix}f_{n+1}&f_n\\f_n&f_{n-1}\end{pmatrix}
\quad(n\ge1).
\]
For example, \(F^5=\begin{pmatrix}f_6&f_5\\f_5&f_4\end{pmatrix}
=\begin{pmatrix}8&5\\5&3\end{pmatrix}\). The entries are consecutive Fibonacci numbers arranged symmetrically.

### Step 6: Apply \(F\) to a general state

\[
F\begin{pmatrix}a\\b\end{pmatrix}
=
\begin{pmatrix}1&1\\1&0\end{pmatrix}
\begin{pmatrix}a\\b\end{pmatrix}
=
\begin{pmatrix}a+b\\a\end{pmatrix}.
\]
The new first component is the sum \(a+b\), and the new second component is the previous first component \(a\). If the current state is \((f_n,f_{n-1})^T\), the new state is \((f_n+f_{n-1},f_n)^T=(f_{n+1},f_n)^T\).

## 4. Verification and Consistency Checks

Check the general power pattern against all computed powers:
\[
F^2=\begin{pmatrix}f_3&f_2\\f_2&f_1\end{pmatrix}
=\begin{pmatrix}2&1\\1&1\end{pmatrix},
\]
\[
F^3=\begin{pmatrix}f_4&f_3\\f_3&f_2\end{pmatrix}
=\begin{pmatrix}3&2\\2&1\end{pmatrix},
\]
and similarly for \(F^4,F^5\). Also, applying \(F\) to \((1,0)^T\) gives \((1,1)^T\), then \((2,1)^T\), then \((3,2)^T\), which follows the consecutive Fibonacci-pair update.

## 5. Final Answer

\[
\boxed{F^2=\begin{pmatrix}2&1\\1&1\end{pmatrix},\quad
F^3=\begin{pmatrix}3&2\\2&1\end{pmatrix}}
\]
\[
\boxed{F^4=\begin{pmatrix}5&3\\3&2\end{pmatrix},\quad
F^5=\begin{pmatrix}8&5\\5&3\end{pmatrix}}
\]
For \(n\ge1\),
\[
\boxed{F^n=\begin{pmatrix}f_{n+1}&f_n\\f_n&f_{n-1}\end{pmatrix}},
\]
and one recurrence step is
\[
\boxed{F(a,b)^T=(a+b,a)^T.}
\]
