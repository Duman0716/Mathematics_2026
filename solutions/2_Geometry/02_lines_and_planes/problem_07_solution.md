# Exercise 7. A Line Relative to a Plane

## 1. Problem Statement

Given the line

\[
L:(x,y,z)=(1,1,0)+t(1,-1,0)
\]

and the plane

\[
\Pi:x+y+z=2,
\]

determine whether the line intersects the plane at one point, is parallel to it, or lies entirely in it.

Explain the role of the dot product of the line's direction vector and the plane's normal vector.

## 2. Theoretical Background

A plane

\[
ax+by+cz=d
\]

has normal vector

\[
n=(a,b,c).
\]

A line

\[
x=p+tv
\]

has direction vector \(v\).

The dot product \(n\cdot v\) determines how the line's direction relates to the plane:

- If \(n\cdot v\ne0\), the line is not parallel to the plane and intersects it at exactly one point.
- If \(n\cdot v=0\), the line is parallel to the plane or lies entirely in it.

When the dot product is zero, the position of one point on the line distinguishes the two possibilities.

## 3. Detailed Step-by-Step Solution

**Step 1: Identify the direction and normal vectors.**

From the line equation,

\[
v=(1,-1,0).
\]

From the plane equation,

\[
n=(1,1,1).
\]

**Step 2: Calculate their dot product.**

\[
\begin{aligned}
n\cdot v
&=(1)(1)+(1)(-1)+(1)(0)\\
&=1-1+0\\
&=0.
\end{aligned}
\]

This means that the line's direction is parallel to the plane.

However, this does not yet tell us whether the line is outside the plane or contained in it.

**Step 3: Check a point on the line.**

The line passes through

\[
P_0=(1,1,0).
\]

Substitute this point into the plane equation:

\[
1+1+0=2.
\]

The point satisfies the plane equation.

**Step 4: Determine the final relationship.**

The line has a direction parallel to the plane, and one point on the line belongs to the plane.

Every point obtained by moving along the line therefore remains in the plane.

To see this directly, substitute the parametric coordinates:

\[
x=1+t,\quad y=1-t,\quad z=0.
\]

Then

\[
x+y+z=(1+t)+(1-t)+0=2
\]

for every real value of \(t\).

Thus, the entire line lies in the plane.

## 4. Verification and Consistency Checks

Substituting the complete line into the plane equation gives

\[
(1+t)+(1-t)+0=2.
\]

The equality is true for every \(t\in\mathbb R\), not merely for one parameter value.

This independently confirms that the line is contained in the plane.

## 5. Final Answer

The direction vector is

\[
\boxed{v=(1,-1,0)}.
\]

The plane's normal vector is

\[
\boxed{n=(1,1,1)}.
\]

Their dot product is

\[
\boxed{n\cdot v=0}.
\]

The base point \((1,1,0)\) also satisfies the plane equation.

Therefore,

\[
\boxed{L\text{ lies entirely in }\Pi.}
\]
