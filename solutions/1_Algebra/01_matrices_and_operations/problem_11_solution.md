# Exercise 11 — When Do Matrices Commute?

## 1. Problem Statement

Given

$$
A=\begin{pmatrix}
1&1\\
0&1
\end{pmatrix},
\qquad
B=\begin{pmatrix}
a&b\\
c&d
\end{pmatrix},
$$

find the conditions on $a,b,c,d$ for which $AB=BA$.

Specifically:

1. Compute $AB$.
2. Compute $BA$.
3. Equate corresponding entries to find the conditions on $a,b,c,d$.
4. Describe all matrices $B$ that commute with $A$.

## 2. Theoretical Background and Concepts

Two square matrices commute when their products in both orders are equal:

$$
AB=BA.
$$

To find the conditions for commutativity, calculate both products and equate their corresponding entries.

## 3. Detailed Step-by-Step Solution

### A. Compute $AB$

$$
\begin{aligned}
AB
&=
\begin{pmatrix}
1&1\\
0&1
\end{pmatrix}
\begin{pmatrix}
a&b\\
c&d
\end{pmatrix}\\
&=
\begin{pmatrix}
a+c&b+d\\
c&d
\end{pmatrix}.
\end{aligned}
$$

### B. Compute $BA$

$$
\begin{aligned}
BA
&=
\begin{pmatrix}
a&b\\
c&d
\end{pmatrix}
\begin{pmatrix}
1&1\\
0&1
\end{pmatrix}\\
&=
\begin{pmatrix}
a&a+b\\
c&c+d
\end{pmatrix}.
\end{aligned}
$$

### C. Equate Corresponding Entries

For $AB=BA$, corresponding entries must be equal:

$$
\begin{aligned}
a+c&=a,\\
b+d&=a+b,\\
c&=c,\\
d&=c+d.
\end{aligned}
$$

From the first equation,

$$
a+c=a\quad\Rightarrow\quad c=0.
$$

From the second equation,

$$
b+d=a+b\quad\Rightarrow\quad d=a.
$$

The fourth equation,

$$
d=c+d,
$$

also gives $c=0$, confirming the first condition. The third equation is automatically satisfied.

Therefore,

$$
c=0,\qquad d=a,
$$

while $a$ and $b$ can be arbitrary.

## 4. Verification and Consistency Checks

Substitute $c=0$ and $d=a$ into both products.

For $AB$:

$$
AB=
\begin{pmatrix}
a+0&b+a\\
0&a
\end{pmatrix}
=
\begin{pmatrix}
a&a+b\\
0&a
\end{pmatrix}.
$$

For $BA$:

$$
BA=
\begin{pmatrix}
a&a+b\\
0&0+a
\end{pmatrix}
=
\begin{pmatrix}
a&a+b\\
0&a
\end{pmatrix}.
$$

Hence,

$$
AB=BA.
$$

This confirms that the conditions are both necessary and sufficient.

## 5. Final Answer

All matrices $B$ that commute with $A$ have the form

$$
\boxed{
B=
\begin{pmatrix}
a&b\\
0&a
\end{pmatrix},
\qquad a,b\text{ arbitrary}.
}
$$

**Conclusion:** A matrix $B$ commutes with the given matrix $A$ if and only if its lower-left entry is zero and its diagonal entries are equal.
