# Exercise 2. Distance as the Length of a Vector

## 1. Problem Statement

Given the points

\[
A=(1,2,3),\qquad B=(4,-2,6),
\]

perform the following tasks:

1. Construct \(\overrightarrow{AB}\).
2. Compute its length.
3. Compute the distance between the points using the coordinate formula.
4. Explain why both calculations give the same result.

## 2. Theoretical Background

The vector from a point \(A\) to a point \(B\) is obtained by subtracting the coordinates of \(A\) from those of \(B\):

\[
\overrightarrow{AB}=B-A.
\]

For a vector \(v=(x,y,z)\) in \(\mathbb R^3\), its Euclidean length is

\[
\|v\|=\sqrt{x^2+y^2+z^2}.
\]

The distance between two points is the Euclidean length of their difference vector:

\[
d(A,B)=\sqrt{(x_B-x_A)^2+(y_B-y_A)^2+(z_B-z_A)^2}.
\]

These are two descriptions of the same quantity: the first uses vector notation, while the second writes out the coordinate differences.

## 3. Detailed Step-by-Step Solution

**Step 1: Construct \(\overrightarrow{AB}\).**

Subtract the coordinates of \(A\) from the coordinates of \(B\):

\[
\begin{aligned}
\overrightarrow{AB}
&=B-A\\
&=(4,-2,6)-(1,2,3)\\
&=(4-1,-2-2,6-3)\\
&=(3,-4,3).
\end{aligned}
\]

**Step 2: Compute the length of \(\overrightarrow{AB}\).**

Use the Euclidean norm formula:

\[
\begin{aligned}
\|\overrightarrow{AB}\|
&=\sqrt{3^2+(-4)^2+3^2}\\
&=\sqrt{9+16+9}\\
&=\sqrt{34}.
\end{aligned}
\]

Therefore,

\[
\|\overrightarrow{AB}\|=\sqrt{34}.
\]

**Step 3: Compute the distance using the coordinate formula.**

Substitute the coordinates directly:

\[
\begin{aligned}
d(A,B)
&=\sqrt{(4-1)^2+(-2-2)^2+(6-3)^2}\\
&=\sqrt{3^2+(-4)^2+3^2}\\
&=\sqrt{9+16+9}\\
&=\sqrt{34}.
\end{aligned}
\]

**Step 4: Explain why the results agree.**

The difference vector \(\overrightarrow{AB}\) contains exactly the coordinate changes needed to move from \(A\) to \(B\).

Its length measures the magnitude of this displacement. The coordinate distance formula squares and adds those same coordinate changes. Consequently, both procedures calculate the same Euclidean distance.

## 4. Verification and Consistency Checks

The vector calculation gives

\[
\overrightarrow{AB}=(3,-4,3).
\]

Starting at \(A\) and adding this vector gives

\[
\begin{aligned}
A+\overrightarrow{AB}
&=(1,2,3)+(3,-4,3)\\
&=(4,-2,6)\\
&=B.
\end{aligned}
\]

This confirms that the constructed vector points from \(A\) to \(B\).

The two distance calculations independently give \(\sqrt{34}\), so they are consistent.

## 5. Final Answer

\[
\boxed{\overrightarrow{AB}=(3,-4,3)}
\]

\[
\boxed{\|\overrightarrow{AB}\|=\sqrt{34}}
\]

\[
\boxed{d(A,B)=\sqrt{34}}
\]

The distance formula is precisely the length formula applied to the difference vector \(B-A\).
