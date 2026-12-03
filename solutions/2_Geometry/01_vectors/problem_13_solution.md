# Exercise 13. Do Four Points Lie in One Plane?

## 1. Problem Statement

Given

\[
A=(0,0,0),\quad
B=(1,2,0),\quad
C=(0,1,1),\quad
D=(2,5,1),
\]

perform the following tasks:

1. Construct \(\overrightarrow{AB}\) and \(\overrightarrow{AC}\).
2. Find \(n=\overrightarrow{AB}\times\overrightarrow{AC}\).
3. Construct \(\overrightarrow{AD}\) and check whether \(\overrightarrow{AD}\cdot n=0\).
4. Decide whether \(D\) lies in the plane determined by \(A,B,C\), and justify the criterion.

## 2. Theoretical Background

Three non-collinear points determine a plane. Two direction vectors in that plane can be constructed using differences from one of the points:

\[
\overrightarrow{AB}=B-A,
\qquad
\overrightarrow{AC}=C-A.
\]

Their cross product gives a normal vector:

\[
n=\overrightarrow{AB}\times\overrightarrow{AC}.
\]

A vector lies in the plane if it is perpendicular to the normal vector. Since \(\overrightarrow{AD}\) points from \(A\) to \(D\), the point \(D\) lies in the plane through \(A,B,C\) exactly when

\[
\overrightarrow{AD}\cdot n=0.
\]

This criterion works because every direction within the plane is perpendicular to its normal vector.

## 3. Detailed Step-by-Step Solution

**Step 1: Construct \(\overrightarrow{AB}\).**

\[
\begin{aligned}
\overrightarrow{AB}
&=B-A\\
&=(1,2,0)-(0,0,0)\\
&=(1,2,0).
\end{aligned}
\]

**Step 2: Construct \(\overrightarrow{AC}\).**

\[
\begin{aligned}
\overrightarrow{AC}
&=C-A\\
&=(0,1,1)-(0,0,0)\\
&=(0,1,1).
\end{aligned}
\]

**Step 3: Calculate the normal vector.**

Calculate

\[
n=\overrightarrow{AB}\times\overrightarrow{AC}.
\]

Using the cross-product formula,

\[
\begin{aligned}
n
&=(1,2,0)\times(0,1,1)\\
&=\left(
2\cdot1-0\cdot1,\,
0\cdot0-1\cdot1,\,
1\cdot1-2\cdot0
\right)\\
&=(2,-1,1).
\end{aligned}
\]

**Step 4: Construct \(\overrightarrow{AD}\).**

Subtract \(A\) from \(D\):

\[
\begin{aligned}
\overrightarrow{AD}
&=D-A\\
&=(2,5,1)-(0,0,0)\\
&=(2,5,1).
\end{aligned}
\]

**Step 5: Test the plane condition.**

Calculate the dot product:

\[
\begin{aligned}
\overrightarrow{AD}\cdot n
&=(2,5,1)\cdot(2,-1,1)\\
&=2(2)+5(-1)+1(1)\\
&=4-5+1\\
&=0.
\end{aligned}
\]

The result is zero, so \(\overrightarrow{AD}\) is perpendicular to the normal vector.

**Step 6: Decide whether \(D\) lies in the plane.**

Because

\[
\overrightarrow{AD}\cdot n=0,
\]

the vector \(\overrightarrow{AD}\) lies in the plane through \(A,B,C\). Therefore, its endpoint \(D\) also lies in that plane.

## 4. Verification and Consistency Checks

We can independently verify the result by expressing \(\overrightarrow{AD}\) as a linear combination of the two direction vectors:

\[
\overrightarrow{AD}
=2\overrightarrow{AB}+\overrightarrow{AC}.
\]

Indeed,

\[
\begin{aligned}
2(1,2,0)+(0,1,1)
&=(2,4,0)+(0,1,1)\\
&=(2,5,1)\\
&=\overrightarrow{AD}.
\end{aligned}
\]

This confirms directly that the displacement from \(A\) to \(D\) is a combination of directions within the plane.

The cross product is also nonzero:

\[
n=(2,-1,1)\ne(0,0,0),
\]

so the vectors \(\overrightarrow{AB}\) and \(\overrightarrow{AC}\) are not parallel and determine a unique plane.

## 5. Final Answer

The direction vectors are

\[
\boxed{\overrightarrow{AB}=(1,2,0)}
\]

and

\[
\boxed{\overrightarrow{AC}=(0,1,1)}.
\]

The normal vector is

\[
\boxed{n=(2,-1,1)}.
\]

The vector to the fourth point is

\[
\boxed{\overrightarrow{AD}=(2,5,1)}.
\]

The dot product gives

\[
\boxed{\overrightarrow{AD}\cdot n=0}.
\]

Therefore,

\[
\boxed{D\text{ lies in the plane determined by }A,B,C.}
\]
