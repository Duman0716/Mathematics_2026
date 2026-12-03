# Exercise 6. Projection and Perpendicular Component

## 1. Problem Statement

Given

\[
u=(4,2),\qquad v=(1,1),
\]

find the projection of \(u\) onto the direction of \(v\).

Then calculate

\[
r=u-\operatorname{proj}_v u
\]

and verify that

\[
r\cdot v=0.
\]

Explain the geometric meaning of the result.

## 2. Theoretical Background

The vector projection of \(u\) onto a nonzero vector \(v\) is

\[
\operatorname{proj}_v u
=
\frac{u\cdot v}{v\cdot v}v.
\]

This formula extracts the component of \(u\) that lies in the direction of \(v\).

The remaining component is

\[
r=u-\operatorname{proj}_v u.
\]

This remainder is perpendicular to \(v\). Therefore, projection decomposes \(u\) into two components:

\[
u=\operatorname{proj}_v u+r,
\]

where one component is parallel to \(v\) and the other is perpendicular to \(v\).

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate \(u\cdot v\).**

\[
\begin{aligned}
u\cdot v
&=(4)(1)+(2)(1)\\
&=4+2\\
&=6.
\end{aligned}
\]

**Step 2: Calculate \(v\cdot v\).**

\[
\begin{aligned}
v\cdot v
&=(1)(1)+(1)(1)\\
&=1+1\\
&=2.
\end{aligned}
\]

**Step 3: Calculate the projection.**

Apply the projection formula:

\[
\operatorname{proj}_v u
=
\frac{u\cdot v}{v\cdot v}v.
\]

Substitute the values:

\[
\begin{aligned}
\operatorname{proj}_v u
&=\frac62(1,1)\\
&=3(1,1)\\
&=(3,3).
\end{aligned}
\]

**Step 4: Calculate the perpendicular component.**

By definition,

\[
r=u-\operatorname{proj}_v u.
\]

Therefore,

\[
\begin{aligned}
r
&=(4,2)-(3,3)\\
&=(1,-1).
\end{aligned}
\]

**Step 5: Verify perpendicularity.**

Calculate the dot product:

\[
\begin{aligned}
r\cdot v
&=(1)(1)+(-1)(1)\\
&=1-1\\
&=0.
\end{aligned}
\]

Thus, \(r\) is perpendicular to \(v\).

**Step 6: Interpret the decomposition.**

The original vector can be written as

\[
u=(3,3)+(1,-1).
\]

The vector \((3,3)\) is parallel to \(v=(1,1)\), while \((1,-1)\) is perpendicular to \(v\).

The projection gives the part of \(u\) along the specified direction. The remainder accounts for the displacement away from that direction.

## 4. Verification and Consistency Checks

First, check that the components reconstruct the original vector:

\[
(3,3)+(1,-1)=(4,2)=u.
\]

Second, check perpendicularity:

\[
(1,-1)\cdot(1,1)=1-1=0.
\]

Both conditions are satisfied. The decomposition is therefore correct.

## 5. Final Answer

The projection is

\[
\boxed{\operatorname{proj}_v u=(3,3)}.
\]

The perpendicular component is

\[
\boxed{r=(1,-1)}.
\]

The perpendicularity check gives

\[
\boxed{r\cdot v=0}.
\]

Geometrically, \(u\) is decomposed into a component parallel to \(v\) and a component perpendicular to \(v\).
