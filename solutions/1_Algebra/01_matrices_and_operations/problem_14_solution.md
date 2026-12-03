# Exercise 14 — Rotation Matrices

## 1. Problem Statement

The rotation matrix through angle \(\theta\) is
\[
R(\theta)=\begin{pmatrix}\cos\theta&-\sin\theta\\
\sin\theta&\cos\theta\end{pmatrix}.
\]
Compute \(R(\alpha)R(\beta)\) and use the sine and cosine angle-sum formulas to show that
\(R(\alpha)R(\beta)=R(\alpha+\beta)\). Explain the result geometrically.

## 2. Theoretical Background

A counterclockwise rotation through angle \(\theta\) maps a vector in the plane to its rotated position without changing its length. The angle-sum identities are
\[
\cos(\alpha+\beta)=\cos\alpha\cos\beta-\sin\alpha\sin\beta,
\]
\[
\sin(\alpha+\beta)=\sin\alpha\cos\beta+\cos\alpha\sin\beta.
\]
Composing a rotation by \(\beta\) and then one by \(\alpha\) produces a total rotation by \(\alpha+\beta\). Matrix multiplication represents this composition, with the rightmost matrix acting first.

## 3. Detailed Step-by-Step Solution

### Step 1: Write the two matrices

\[
R(\alpha)=\begin{pmatrix}\cos\alpha&-\sin\alpha\\
\sin\alpha&\cos\alpha\end{pmatrix},\quad
R(\beta)=\begin{pmatrix}\cos\beta&-\sin\beta\\
\sin\beta&\cos\beta\end{pmatrix}.
\]

### Step 2: Multiply the matrices

Using row-column multiplication,
\[
R(\alpha)R(\beta)=
\begin{pmatrix}
\cos\alpha\cos\beta-\sin\alpha\sin\beta&
-\cos\alpha\sin\beta-\sin\alpha\cos\beta\\
\sin\alpha\cos\beta+\cos\alpha\sin\beta&
-\sin\alpha\sin\beta+\cos\alpha\cos\beta
\end{pmatrix}.
\]

### Step 3: Apply the angle-sum identities

The upper-left and lower-right entries both equal
\[
\cos\alpha\cos\beta-\sin\alpha\sin\beta
=\cos(\alpha+\beta).
\]
The lower-left entry equals
\[
\sin\alpha\cos\beta+\cos\alpha\sin\beta
=\sin(\alpha+\beta).
\]
The upper-right entry is the negative of that sine expression:
\[
-\cos\alpha\sin\beta-\sin\alpha\cos\beta
=-\sin(\alpha+\beta).
\]

Therefore,
\[
R(\alpha)R(\beta)=
\begin{pmatrix}
\cos(\alpha+\beta)&-\sin(\alpha+\beta)\\
\sin(\alpha+\beta)&\cos(\alpha+\beta)
\end{pmatrix}
=R(\alpha+\beta).
\]

## 4. Verification and Consistency Checks

The result has exactly the standard form of a rotation matrix, with angle \(\alpha+\beta\). As a consistency check, set \(\beta=0\). Since \(R(0)=I\), the formula gives \(R(\alpha)I=R(\alpha)\), as required. Also, rotations preserve lengths; the product is again a rotation matrix and therefore preserves lengths.

## 5. Final Answer

\[
\boxed{R(\alpha)R(\beta)=R(\alpha+\beta).}
\]
Geometrically, applying two counterclockwise rotations successively adds their angles. The matrix product expresses this composition, and the rightmost rotation is applied first.
