# Exercise 9 — Composing Transformations

## 1. Problem Statement

Let
\[
S=\begin{pmatrix}2&0\\0&1\end{pmatrix},\qquad
R=\begin{pmatrix}0&-1\\1&0\end{pmatrix},\qquad
x=\begin{pmatrix}1\\2\end{pmatrix}.
\]
Compute \(RSx\) and \(SRx\). Compare the results and explain geometrically why the order matters.

## 2. Theoretical Background

A matrix represents a linear transformation of vectors. The matrix \(S\) doubles the horizontal coordinate while leaving the vertical coordinate unchanged. The matrix \(R\) maps \((u,v)^T\) to \((-v,u)^T\), which is a \(90^\circ\) counterclockwise rotation.

In a product \(RSx\), the rightmost transformation acts first: apply \(S\), then \(R\). In \(SRx\), apply \(R\) first, then \(S\). The order of composition therefore matters whenever the transformations do not commute.

## 3. Detailed Step-by-Step Solution

### Step 1: Calculate \(Sx\)

\[
Sx=\begin{pmatrix}2&0\\0&1\end{pmatrix}
\begin{pmatrix}1\\2\end{pmatrix}
=\begin{pmatrix}2\\2\end{pmatrix}.
\]

### Step 2: Calculate \(RSx\)

Now rotate the result:
\[
RSx=R\begin{pmatrix}2\\2\end{pmatrix}
=\begin{pmatrix}0&-1\\1&0\end{pmatrix}
\begin{pmatrix}2\\2\end{pmatrix}
=\begin{pmatrix}-2\\2\end{pmatrix}.
\]

### Step 3: Calculate \(Rx\)

Apply the rotation first:
\[
Rx=\begin{pmatrix}0&-1\\1&0\end{pmatrix}
\begin{pmatrix}1\\2\end{pmatrix}
=\begin{pmatrix}-2\\1\end{pmatrix}.
\]

### Step 4: Calculate \(SRx\)

Now stretch the horizontal coordinate:
\[
SRx=\begin{pmatrix}2&0\\0&1\end{pmatrix}
\begin{pmatrix}-2\\1\end{pmatrix}
=\begin{pmatrix}-4\\1\end{pmatrix}.
\]

## 4. Verification and Consistency Checks

The two outputs are different:
\[
RSx=\begin{pmatrix}-2\\2\end{pmatrix},\qquad
SRx=\begin{pmatrix}-4\\1\end{pmatrix}.
\]
This can also be checked by multiplying the transformation matrices:
\[
RS=\begin{pmatrix}0&-1\\2&0\end{pmatrix},\qquad
SR=\begin{pmatrix}0&-2\\1&0\end{pmatrix}.
\]
Then \((RS)x=(-2,2)^T\) and \((SR)x=(-4,1)^T\), confirming the sequential calculations.

Geometrically, stretching first changes \((1,2)\) to \((2,2)\), then rotating gives \((-2,2)\). Rotating first gives \((-2,1)\), and stretching its horizontal coordinate gives \((-4,1)\). The horizontal stretch acts along a fixed coordinate axis, so rotating before versus after stretching produces different outcomes.

## 5. Final Answer

\[
\boxed{RSx=\begin{pmatrix}-2\\2\end{pmatrix}},\qquad
\boxed{SRx=\begin{pmatrix}-4\\1\end{pmatrix}}.
\]
The results differ because matrix composition is order-dependent for these transformations.
