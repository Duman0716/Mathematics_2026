# Exercise 12. A Normal Vector to a Plane

## 1. Problem Statement

Given the points

\[
A=(1,0,2),\qquad
B=(2,1,0),\qquad
C=(0,3,1),
\]

construct two vectors lying in the plane determined by the points.

Then find a vector perpendicular to both and check perpendicularity using dot products.

## 2. Theoretical Background

Two vectors lying in a plane can be constructed by taking differences of points in that plane.

For example,

\[
\overrightarrow{AB}=B-A,
\qquad
\overrightarrow{AC}=C-A.
\]

A normal vector to the plane is a vector perpendicular to every direction lying in that plane. In particular, it must be perpendicular to both \(\overrightarrow{AB}\) and \(\overrightarrow{AC}\).

The cross product provides such a vector:

\[
n=\overrightarrow{AB}\times\overrightarrow{AC}.
\]

The result can be verified using the dot-product conditions

\[
n\cdot\overrightarrow{AB}=0,
\qquad
n\cdot\overrightarrow{AC}=0.
\]

## 3. Detailed Step-by-Step Solution

**Step 1: Construct the first vector in the plane.**

Subtract the coordinates of \(A\) from \(B\):

\[
\begin{aligned}
\overrightarrow{AB}
&=B-A\\
&=(2,1,0)-(1,0,2)\\
&=(1,1,-2).
\end{aligned}
\]

**Step 2: Construct the second vector in the plane.**

Subtract the coordinates of \(A\) from \(C\):

\[
\begin{aligned}
\overrightarrow{AC}
&=C-A\\
&=(0,3,1)-(1,0,2)\\
&=(-1,3,-1).
\end{aligned}
\]

**Step 3: Calculate the cross product.**

Let

\[
u=(1,1,-2),\qquad v=(-1,3,-1).
\]

Then

\[
u\times v=
\left(
1(-1)-(-2)(3),\,
(-2)(-1)-1(-1),\,
1(3)-1(-1)
\right).
\]

Calculate each component:

\[
\begin{aligned}
1(-1)-(-2)(3)&=-1+6=5,\\
(-2)(-1)-1(-1)&=2+1=3,\\
1(3)-1(-1)&=3+1=4.
\end{aligned}
\]

Therefore,

\[
n=(5,3,4).
\]

**Step 4: Check perpendicularity to \(\overrightarrow{AB}\).**

Calculate

\[
\begin{aligned}
n\cdot\overrightarrow{AB}
&=(5,3,4)\cdot(1,1,-2)\\
&=5+3-8\\
&=0.
\end{aligned}
\]

Thus, \(n\) is perpendicular to \(\overrightarrow{AB}\).

**Step 5: Check perpendicularity to \(\overrightarrow{AC}\).**

Calculate

\[
\begin{aligned}
n\cdot\overrightarrow{AC}
&=(5,3,4)\cdot(-1,3,-1)\\
&=-5+9-4\\
&=0.
\end{aligned}
\]

Thus, \(n\) is also perpendicular to \(\overrightarrow{AC}\).

## 4. Verification and Consistency Checks

The two dot products are both zero:

\[
(5,3,4)\cdot(1,1,-2)=0,
\]

\[
(5,3,4)\cdot(-1,3,-1)=0.
\]

These checks confirm that the calculated vector is perpendicular to both directions in the plane.

The two original direction vectors are not scalar multiples of one another, so their cross product is nonzero. Therefore, they determine a plane with a well-defined normal direction.

## 5. Final Answer

Two vectors lying in the plane are

\[
\boxed{\overrightarrow{AB}=(1,1,-2)}
\]

and

\[
\boxed{\overrightarrow{AC}=(-1,3,-1)}.
\]

A normal vector is

\[
\boxed{n=(5,3,4)}.
\]

The perpendicularity checks give

\[
\boxed{n\cdot\overrightarrow{AB}=0}
\]

and

\[
\boxed{n\cdot\overrightarrow{AC}=0}.
\]

Therefore, \(n\) is a valid normal vector to the plane.
