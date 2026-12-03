# Exercise 10. Projection of a Point onto a Plane

## 1. Problem Statement

Find the orthogonal projection of

\[
P=(2,1,3)
\]

onto the plane

\[
x+y+z=3.
\]

Then find the reflection of \(P\) across this plane. Check that the midpoint of the segment joining \(P\) and its reflection lies on the plane.

## 2. Theoretical Background

The normal vector of the plane

\[
ax+by+cz=d
\]

is

\[
n=(a,b,c).
\]

The orthogonal projection of a point \(P\) onto the plane is found by moving from \(P\) along the normal direction until the plane is reached.

For a point \(P\), the projection \(H\) is

\[
H=P-\frac{n\cdot P-d}{\|n\|^2}n.
\]

The reflection \(P'\) of \(P\) across the plane is obtained by continuing the same perpendicular displacement on the opposite side:

\[
P'=2H-P.
\]

Equivalently,

\[
P'=P-2\frac{n\cdot P-d}{\|n\|^2}n.
\]

The projection is the midpoint of the segment joining the original point and its reflection.

## 3. Detailed Step-by-Step Solution

**Step 1: Identify the normal vector.**

The plane is

\[
x+y+z=3.
\]

Therefore,

\[
n=(1,1,1)
\]

and

\[
d=3.
\]

**Step 2: Calculate \(n\cdot P\) and \(\|n\|^2\).**

For \(P=(2,1,3)\),

\[
\begin{aligned}
n\cdot P
&=(1)(2)+(1)(1)+(1)(3)\\
&=2+1+3\\
&=6.
\end{aligned}
\]

Also,

\[
\|n\|^2=1^2+1^2+1^2=3.
\]

**Step 3: Find the orthogonal projection.**

Use

\[
H=P-\frac{n\cdot P-d}{\|n\|^2}n.
\]

Substitute:

\[
\begin{aligned}
H
&=(2,1,3)-\frac{6-3}{3}(1,1,1)\\
&=(2,1,3)-(1,1,1)\\
&=(1,0,2).
\end{aligned}
\]

Thus, the projection is

\[
H=(1,0,2).
\]

**Step 4: Find the reflection.**

Use

\[
P'=2H-P.
\]

Then

\[
\begin{aligned}
P'
&=2(1,0,2)-(2,1,3)\\
&=(2,0,4)-(2,1,3)\\
&=(0,-1,1).
\end{aligned}
\]

**Step 5: Calculate the midpoint.**

The midpoint of \(P\) and \(P'\) is

\[
M=\frac{P+P'}2.
\]

Substitute:

\[
\begin{aligned}
M
&=\frac{(2,1,3)+(0,-1,1)}2\\
&=\frac{(2,0,4)}2\\
&=(1,0,2).
\end{aligned}
\]

This is exactly the projection point \(H\).

## 4. Verification and Consistency Checks

**Check 1: The projection lies on the plane.**

Substitute \(H=(1,0,2)\):

\[
1+0+2=3.
\]

Thus, \(H\) belongs to the plane.

**Check 2: The displacement is perpendicular to the plane.**

The displacement from \(H\) to \(P\) is

\[
P-H=(2,1,3)-(1,0,2)=(1,1,1).
\]

This is exactly the normal vector \(n\). Therefore, the segment is perpendicular to the plane.

**Check 3: The midpoint lies on the plane.**

The midpoint is \(M=(1,0,2)\), and

\[
1+0+2=3.
\]

The midpoint condition is satisfied.

## 5. Final Answer

The orthogonal projection is

\[
\boxed{H=(1,0,2)}.
\]

The reflection across the plane is

\[
\boxed{P'=(0,-1,1)}.
\]

Their midpoint is

\[
\boxed{M=(1,0,2)},
\]

which lies on the plane. The segment joining \(P\) to its projection is parallel to the plane's normal vector.
