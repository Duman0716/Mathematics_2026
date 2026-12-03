# Exercise 3. Plane Through a Point with a Given Normal Vector

## 1. Problem Statement

Find the equation of the plane through

\[
P=(1,-2,3)
\]

and perpendicular to the normal vector

\[
n=(2,1,-1).
\]

Check the result by substituting \(P\), and explain the role of the normal vector.

## 2. Theoretical Background

A plane can be described by a point \(P_0\) and a normal vector \(n\).

If \(X=(x,y,z)\) is any point on the plane, then the displacement \(X-P_0\) lies in the plane and is perpendicular to the normal vector.

Therefore,

\[
n\cdot(X-P_0)=0.
\]

For \(n=(a,b,c)\) and \(P_0=(x_0,y_0,z_0)\), this becomes

\[
a(x-x_0)+b(y-y_0)+c(z-z_0)=0.
\]

The normal vector determines the orientation of the plane, while the point determines its position.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the point-normal equation.**

We have

\[
P_0=(1,-2,3),\qquad n=(2,1,-1).
\]

Substitute these values into

\[
n\cdot(X-P_0)=0:
\]

\[
2(x-1)+(y+2)-(z-3)=0.
\]

**Step 2: Expand the equation.**

\[
2x-2+y+2-z+3=0.
\]

Combine the constant terms:

\[
-2+2+3=3.
\]

Thus,

\[
\boxed{2x+y-z+3=0}.
\]

**Step 3: Explain the role of the normal vector.**

The vector \(n=(2,1,-1)\) is perpendicular to every direction contained in the plane.

It determines the plane's orientation. Any nonzero scalar multiple of this normal vector describes the same orientation, but a different point would generally produce a parallel plane.

## 4. Verification and Consistency Checks

Substitute the given point \(P=(1,-2,3)\) into the equation:

\[
\begin{aligned}
2(1)+(-2)-3+3
&=2-2-3+3\\
&=0.
\end{aligned}
\]

Therefore, the given point belongs to the plane.

The coefficients of the equation are \(2,1,-1\), which reproduce the given normal vector:

\[
n=(2,1,-1).
\]

This confirms that the equation has the required orientation.

## 5. Final Answer

The plane equation is

\[
\boxed{2x+y-z+3=0}.
\]

Its normal vector is

\[
\boxed{n=(2,1,-1)}.
\]

The given point satisfies the equation, and the normal vector determines the plane's orientation.
