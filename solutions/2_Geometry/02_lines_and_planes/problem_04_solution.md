# Exercise 4. Plane Through Three Points

## 1. Problem Statement

Find the equation of the plane through

\[
A=(1,0,0),\quad
B=(0,1,0),\quad
C=(0,0,1).
\]

First construct two vectors lying in the plane, then use the cross product. Check the resulting equation on all three points.

## 2. Theoretical Background

Three non-collinear points determine a unique plane.

Two direction vectors in the plane can be constructed by subtracting one point from the other two:

\[
u=B-A,\qquad v=C-A.
\]

Their cross product gives a normal vector:

\[
n=u\times v.
\]

If \(n=(a,b,c)\) and the plane passes through \(A=(x_0,y_0,z_0)\), its equation is

\[
a(x-x_0)+b(y-y_0)+c(z-z_0)=0.
\]

This method combines point differences, the cross product, and the point-normal equation.

## 3. Detailed Step-by-Step Solution

**Step 1: Construct two vectors in the plane.**

Calculate

\[
\begin{aligned}
u&=\overrightarrow{AB}=B-A\\
&=(0,1,0)-(1,0,0)\\
&=(-1,1,0).
\end{aligned}
\]

Similarly,

\[
\begin{aligned}
v&=\overrightarrow{AC}=C-A\\
&=(0,0,1)-(1,0,0)\\
&=(-1,0,1).
\end{aligned}
\]

**Step 2: Find a normal vector using the cross product.**

Calculate

\[
n=u\times v.
\]

Using the component formula,

\[
\begin{aligned}
n
&=(-1,1,0)\times(-1,0,1)\\
&=(1\cdot1-0\cdot0,\,
0\cdot(-1)-(-1)\cdot1,\,
(-1)\cdot0-1\cdot(-1))\\
&=(1,1,1).
\end{aligned}
\]

Thus,

\[
n=(1,1,1).
\]

**Step 3: Construct the plane equation.**

Use point \(A=(1,0,0)\) and normal vector \(n=(1,1,1)\):

\[
1(x-1)+1(y-0)+1(z-0)=0.
\]

Simplifying,

\[
x-1+y+z=0.
\]

Therefore,

\[
\boxed{x+y+z=1}.
\]

## 4. Verification and Consistency Checks

Check point \(A=(1,0,0)\):

\[
1+0+0=1.
\]

Check point \(B=(0,1,0)\):

\[
0+1+0=1.
\]

Check point \(C=(0,0,1)\):

\[
0+0+1=1.
\]

All three points satisfy the plane equation.

We can also check that the normal vector is perpendicular to both direction vectors:

\[
(1,1,1)\cdot(-1,1,0)=-1+1=0,
\]

\[
(1,1,1)\cdot(-1,0,1)=-1+1=0.
\]

Thus, the cross product has produced a valid normal vector.

## 5. Final Answer

The two direction vectors are

\[
\boxed{u=(-1,1,0)}
\]

and

\[
\boxed{v=(-1,0,1)}.
\]

A normal vector is

\[
\boxed{n=(1,1,1)}.
\]

The plane equation is

\[
\boxed{x+y+z=1}.
\]

All three given points satisfy the equation.
