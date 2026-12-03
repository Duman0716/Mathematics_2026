# Exercise 12. Intersection Line of Two Planes

## 1. Problem Statement

Find a parametric equation of the line that is the intersection of the planes

\[
x+y+z=3
\]

and

\[
x-y+z=1.
\]

Find its direction vector in two ways:

1. From the system of equations.
2. From the cross product of the normal vectors.

Compare the results.

## 2. Theoretical Background

Two non-parallel planes in three-dimensional space intersect in a line.

A point on the intersection line must satisfy both plane equations simultaneously.

The direction vector of the intersection line is perpendicular to both plane normal vectors. Therefore, it can be found using their cross product:

\[
v=n_1\times n_2.
\]

Alternatively, solving the two plane equations simultaneously produces a family of points described by one free parameter. The coefficient of that parameter gives a direction vector.

## 3. Detailed Step-by-Step Solution

**Step 1: Identify the normal vectors.**

For the first plane,

\[
x+y+z=3,
\]

the normal vector is

\[
n_1=(1,1,1).
\]

For the second plane,

\[
x-y+z=1,
\]

the normal vector is

\[
n_2=(1,-1,1).
\]

**Step 2: Find the intersection line using the system of equations.**

The two equations are

\[
\begin{cases}
x+y+z=3,\\
x-y+z=1.
\end{cases}
\]

Subtract the second equation from the first:

\[
(x+y+z)-(x-y+z)=3-1.
\]

Simplify:

\[
2y=2.
\]

Therefore,

\[
y=1.
\]

Substitute \(y=1\) into the first plane equation:

\[
x+1+z=3.
\]

Thus,

\[
x+z=2.
\]

Let \(x=t\). Then

\[
z=2-t.
\]

The parametric equations are

\[
\begin{cases}
x=t,\\
y=1,\\
z=2-t.
\end{cases}
\]

In vector form,

\[
\boxed{(x,y,z)=(0,1,2)+t(1,0,-1)}.
\]

Therefore, a point on the line is \((0,1,2)\), and a direction vector is

\[
v=(1,0,-1).
\]

**Step 3: Find the direction vector using the cross product.**

Calculate

\[
n_1\times n_2.
\]

Substitute the normal vectors:

\[
\begin{aligned}
n_1\times n_2
&=(1,1,1)\times(1,-1,1)\\
&=\left(
1(1)-1(-1),\,
1(1)-1(1),\,
1(-1)-1(1)
\right)\\
&=(2,0,-2).
\end{aligned}
\]

This is a scalar multiple of

\[
(1,0,-1).
\]

Dividing by \(2\) gives the simpler direction vector

\[
v=(1,0,-1).
\]

**Step 4: Compare the two methods.**

The system of equations gives

\[
v=(1,0,-1).
\]

The cross product gives

\[
(2,0,-2)=2(1,0,-1).
\]

Both vectors describe the same direction. A nonzero scalar multiple of a direction vector represents the same line direction.

## 4. Verification and Consistency Checks

**Check 1: Verify the intersection point.**

Use the point \((0,1,2)\):

\[
0+1+2=3
\]

and

\[
0-1+2=1.
\]

It satisfies both plane equations.

**Check 2: Verify the entire parametric line.**

For

\[
(x,y,z)=(t,1,2-t),
\]

the first plane expression becomes

\[
t+1+(2-t)=3.
\]

The second becomes

\[
t-1+(2-t)=1.
\]

Both equations hold for every \(t\).

**Check 3: Verify the cross-product direction.**

The direction vector is perpendicular to both normals:

\[
(1,1,1)\cdot(1,0,-1)=1-1=0,
\]

\[
(1,-1,1)\cdot(1,0,-1)=1-1=0.
\]

Thus, the direction vector is valid.

## 5. Final Answer

The intersection line is

\[
\boxed{(x,y,z)=(0,1,2)+t(1,0,-1)}.
\]

Its coordinate equations are

\[
\boxed{
\begin{cases}
x=t,\\
y=1,\\
z=2-t.
\end{cases}}
\]

The system method gives the direction vector

\[
\boxed{v=(1,0,-1)}.
\]

The cross-product method gives

\[
\boxed{n_1\times n_2=(2,0,-2)}.
\]

These vectors are scalar multiples and therefore describe the same direction.
