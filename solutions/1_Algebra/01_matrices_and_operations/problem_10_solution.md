# Exercise 10 — Columns of a Matrix Product

## 1. Problem Statement

Given

$$
A=\begin{pmatrix}
1&2&0\\
0&1&1
\end{pmatrix},
\qquad
B=\begin{pmatrix}
1&2\\
-1&0\\
3&1
\end{pmatrix},
$$

let the columns of $B$ be $b_1$ and $b_2$.

Compute the following:

1. $Ab_1$
2. $Ab_2$
3. The matrix product $AB$

Then explain the relationship between the columns of $AB$ and the vectors $Ab_1$ and $Ab_2$.

## 2. Theoretical Background and Concepts

If the columns of a matrix $B$ are $b_1,b_2,\ldots,b_n$, then

$$
B=[b_1\ b_2\ \cdots\ b_n].
$$

The matrix product is given by

$$
AB=[Ab_1\ Ab_2\ \cdots\ Ab_n].
$$

Each column of the product is obtained by multiplying $A$ by the corresponding column of $B$.

In detail, the entry in row $i$, column $j$ of $AB$ is the dot product of row $i$ of $A$ with column $j$ of $B$. This is exactly the $i$-th entry of $Ab_j$. Since this holds for every row $i$, the entire $j$-th column of $AB$ equals $Ab_j$.

## 3. Detailed Step-by-Step Solution

The columns of $B$ are

$$
b_1=\begin{pmatrix}1\\-1\\3\end{pmatrix},
\qquad
b_2=\begin{pmatrix}2\\0\\1\end{pmatrix}.
$$

### A. Compute $Ab_1$

$$
\begin{aligned}
Ab_1
&=
\begin{pmatrix}
1&2&0\\
0&1&1
\end{pmatrix}
\begin{pmatrix}
1\\-1\\3
\end{pmatrix}\\
&=
\begin{pmatrix}
1(1)+2(-1)+0(3)\\
0(1)+1(-1)+1(3)
\end{pmatrix}\\
&=
\boxed{\begin{pmatrix}-1\\2\end{pmatrix}}.
\end{aligned}
$$

### B. Compute $Ab_2$

$$
\begin{aligned}
Ab_2
&=
\begin{pmatrix}
1&2&0\\
0&1&1
\end{pmatrix}
\begin{pmatrix}
2\\0\\1
\end{pmatrix}\\
&=
\begin{pmatrix}
1(2)+2(0)+0(1)\\
0(2)+1(0)+1(1)
\end{pmatrix}\\
&=
\boxed{\begin{pmatrix}2\\1\end{pmatrix}}.
\end{aligned}
$$

### C. Compute $AB$

Using the column relationship,

$$
AB=[Ab_1\ Ab_2].
$$

Substituting the results gives

$$
AB=
\begin{pmatrix}
-1&2\\
2&1
\end{pmatrix}.
$$

## 4. Verification and Consistency Checks

The first column of the computed product is

$$
\begin{pmatrix}-1\\2\end{pmatrix}=Ab_1,
$$

and the second column is

$$
\begin{pmatrix}2\\1\end{pmatrix}=Ab_2.
$$

Thus, each column of $AB$ matches the corresponding matrix-vector product.

The dimensions are also consistent:

$$
(2\times3)(3\times2)=(2\times2).
$$

Therefore, the resulting matrix must have two rows and two columns, as obtained.

## 5. Final Answer

$$
\boxed{Ab_1=\begin{pmatrix}-1\\2\end{pmatrix}}
$$

$$
\boxed{Ab_2=\begin{pmatrix}2\\1\end{pmatrix}}
$$

$$
\boxed{AB=\begin{pmatrix}-1&2\\2&1\end{pmatrix}}
$$

**Conclusion:** The columns of a matrix product $AB$ are obtained by multiplying $A$ by the corresponding columns of $B$. In this example, the first column of $AB$ is $Ab_1$, and the second column is $Ab_2$.
