# Exercise 9 — Composing Transformations

## 1. Problem Statement

Let

$$
S=\begin{pmatrix}2&0\\0&1\end{pmatrix},\qquad
R=\begin{pmatrix}0&-1\\1&0\end{pmatrix},\qquad
x=\begin{pmatrix}1\\2\end{pmatrix}.
$$

Compute the following:

1. $RSx$
2. $SRx$

Compare the two results and explain geometrically why the order of transformations matters.

## 2. Theoretical Background and Concepts

Matrix multiplication represents the composition of linear transformations. The rightmost matrix acts first.

- In $RSx$, the scaling transformation $S$ acts first, followed by the rotation $R$.
- In $SRx$, the rotation $R$ acts first, followed by the scaling transformation $S$.

Matrix multiplication is generally not commutative, meaning that $RS$ does not necessarily equal $SR$.

## 3. Detailed Step-by-Step Solution

### A. Compute $RSx$

First, apply the scaling transformation:

$$
Sx=
\begin{pmatrix}2&0\\0&1\end{pmatrix}
\begin{pmatrix}1\\2\end{pmatrix}
=
\begin{pmatrix}2\\2\end{pmatrix}.
$$

Then, apply the rotation:

$$
RSx=
R\begin{pmatrix}2\\2\end{pmatrix}
=
\begin{pmatrix}0&-1\\1&0\end{pmatrix}
\begin{pmatrix}2\\2\end{pmatrix}
=
\begin{pmatrix}-2\\2\end{pmatrix}.
$$

### B. Compute $SRx$

First, apply the rotation:

$$
Rx=
\begin{pmatrix}0&-1\\1&0\end{pmatrix}
\begin{pmatrix}1\\2\end{pmatrix}
=
\begin{pmatrix}-2\\1\end{pmatrix}.
$$

Then, apply the scaling transformation. It doubles the horizontal coordinate while leaving the vertical coordinate unchanged:

$$
SRx=
S\begin{pmatrix}-2\\1\end{pmatrix}
=
\begin{pmatrix}2&0\\0&1\end{pmatrix}
\begin{pmatrix}-2\\1\end{pmatrix}
=
\begin{pmatrix}-4\\1\end{pmatrix}.
$$

## 4. Verification and Consistency Checks

The two results are different:

$$
RSx=
\begin{pmatrix}-2\\2\end{pmatrix}
\ne
\begin{pmatrix}-4\\1\end{pmatrix}
=SRx.
$$

Geometrically, the rotation transformation maps

$$
R\begin{pmatrix}x\\y\end{pmatrix}
=
\begin{pmatrix}-y\\x\end{pmatrix}.
$$

This is a $90^\circ$ counterclockwise rotation.

- **For $RSx$:** The original horizontal coordinate is doubled first. The resulting vector is then rotated. Its horizontal and vertical coordinates change positions, with one sign changing.
- **For $SRx$:** The vector is rotated first. The scaling transformation then doubles the new horizontal coordinate while leaving the vertical coordinate unchanged.

Because the scaling is nonuniform (horizontal coordinates are doubled, while vertical coordinates remain unchanged), changing the order of the transformations changes the result.

## 5. Final Answer

The two compositions produce

$$
\boxed{RSx=\begin{pmatrix}-2\\2\end{pmatrix}}
$$

and

$$
\boxed{SRx=\begin{pmatrix}-4\\1\end{pmatrix}}.
$$

Therefore,

$$
\boxed{RSx\ne SRx}.
$$

**Conclusion:** Matrix transformations do not generally commute. In this example, the nonuniform scaling and rotation produce different results depending on their order.
