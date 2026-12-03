# Exercise 8. Inverse of a Transformation

## 1. Problem Statement

The matrix

\[
S=
\begin{pmatrix}
2&0\\
0&\frac12
\end{pmatrix}
\]

describes a scaling of the plane. Find \(S^{-1}\), explain geometrically what the inverse transformation does, and check the action of \(S\) and \(S^{-1}\) on one simple vector.

## 2. Theoretical Background

A matrix can represent a linear transformation of vectors.

A diagonal matrix

\[
\begin{pmatrix}a&0\\0&b\end{pmatrix}
\]

scales the horizontal coordinate by \(a\) and the vertical coordinate by \(b\).

The inverse transformation reverses these changes. For a diagonal matrix with nonzero diagonal entries,

\[
\begin{pmatrix}a&0\\0&b\end{pmatrix}^{-1}
=
\begin{pmatrix}\frac1a&0\\0&\frac1b\end{pmatrix}.
\]

Applying a transformation and then its inverse returns every vector to its original position.

## 3. Detailed Step-by-Step Solution

**Step 1. Identify the scaling factors.**

The matrix is

\[
S=
\begin{pmatrix}
2&0\\
0&\frac12
\end{pmatrix}.
\]

It multiplies:

- The horizontal coordinate by \(2\).
- The vertical coordinate by \(\frac12\).

**Step 2. Find the inverse matrix.**

The inverse uses the reciprocals of the diagonal entries:

\[
S^{-1}
=
\begin{pmatrix}
\frac12&0\\
0&2
\end{pmatrix}.
\]

**Step 3. Interpret the inverse geometrically.**

The original transformation doubles horizontal distances and halves vertical distances.

The inverse transformation does the opposite:

- It halves horizontal distances.
- It doubles vertical distances.

Therefore, \(S^{-1}\) restores the original shape and coordinates after applying \(S\).

**Step 4. Apply both transformations to a simple vector.**

Choose

\[
v=\begin{pmatrix}2\\4\end{pmatrix}.
\]

First apply \(S\):

\[
Sv=
\begin{pmatrix}
2&0\\
0&\frac12
\end{pmatrix}
\begin{pmatrix}2\\4\end{pmatrix}
=
\begin{pmatrix}
2(2)+0(4)\\
0(2)+\frac12(4)
\end{pmatrix}
=
\begin{pmatrix}4\\2\end{pmatrix}.
\]

Now apply \(S^{-1}\):

\[
S^{-1}(Sv)
=
\begin{pmatrix}
\frac12&0\\
0&2
\end{pmatrix}
\begin{pmatrix}4\\2\end{pmatrix}.
\]

\[
=
\begin{pmatrix}
\frac12(4)\\
2(2)
\end{pmatrix}
=
\begin{pmatrix}2\\4\end{pmatrix}.
\]

The original vector is recovered.

## 4. Verification and Consistency Checks

Multiply the two transformation matrices:

\[
SS^{-1}
=
\begin{pmatrix}
2&0\\
0&\frac12
\end{pmatrix}
\begin{pmatrix}
\frac12&0\\
0&2
\end{pmatrix}
=
\begin{pmatrix}
1&0\\
0&1
\end{pmatrix}.
\]

The reverse product is also

\[
S^{-1}S=I,
\]

because both matrices are diagonal.

The vector calculation independently confirms that the inverse undoes the original transformation.

## 5. Final Answer

\[
\boxed{
S^{-1}=
\begin{pmatrix}
\frac12&0\\
0&2
\end{pmatrix}
}
\]

Geometrically, the inverse halves horizontal coordinates and doubles vertical coordinates, undoing the original scaling.
