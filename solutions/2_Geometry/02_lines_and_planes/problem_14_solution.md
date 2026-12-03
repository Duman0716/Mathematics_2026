# Exercise 14. Contrast: Intersection and Parallelism

## 1. Problem Statement

From the point

\[
P=(0,0,1),
\]

consider two lines with direction vectors

\[
v_1=(2,1,-1),\qquad v_2=(2,1,0).
\]

For each line, analyze its position relative to the plane

\[
z=0.
\]

For the line that intersects the plane, find the intersection point. For the other line, explain how parallelism can be recognized without solving an equation.

## 2. Theoretical Background

The plane

\[
z=0
\]

has normal vector

\[
n=(0,0,1).
\]

A line through \(P\) with direction vector \(v\) has the form

\[
L:P+tv.
\]

The dot product \(n\cdot v\) determines whether the line direction is parallel to the plane:

- If \(n\cdot v\ne0\), the line intersects the plane at one point.
- If \(n\cdot v=0\), the line is parallel to the plane or contained in it.

If the starting point does not belong to the plane, a line parallel to the plane has no intersection with it.

## 3. Detailed Step-by-Step Solution

**Part 1: Analyze the line with direction \(v_1=(2,1,-1)\).**

**Step 1: Write its parametric equation.**

The line starts at \(P=(0,0,1)\), so

\[
\begin{aligned}
(x,y,z)
&=(0,0,1)+t(2,1,-1).
\end{aligned}
\]

Thus,

\[
\begin{cases}
x=2t,\\
y=t,\\
z=1-t.
\end{cases}
\]

**Step 2: Test the direction using the normal vector.**

The plane normal is \(n=(0,0,1)\).

Calculate

\[
\begin{aligned}
n\cdot v_1
&=(0,0,1)\cdot(2,1,-1)\\
&=-1.
\end{aligned}
\]

Since the dot product is nonzero, the line is not parallel to the plane. It must intersect the plane at one point.

**Step 3: Find the intersection point.**

The plane equation is \(z=0\). Substitute the line coordinate:

\[
1-t=0.
\]

Therefore,

\[
t=1.
\]

Substitute this parameter into the line:

\[
(x,y,z)=(2,1,0).
\]

The intersection point is

\[
\boxed{(2,1,0)}.
\]

**Part 2: Analyze the line with direction \(v_2=(2,1,0)\).**

**Step 4: Write its parametric equation.**

\[
\begin{aligned}
(x,y,z)
&=(0,0,1)+t(2,1,0).
\end{aligned}
\]

Thus,

\[
\begin{cases}
x=2t,\\
y=t,\\
z=1.
\end{cases}
\]

**Step 5: Test the direction using the normal vector.**

Calculate

\[
\begin{aligned}
n\cdot v_2
&=(0,0,1)\cdot(2,1,0)\\
&=0.
\end{aligned}
\]

Therefore, the direction vector is parallel to the plane.

However, the starting point \(P=(0,0,1)\) does not belong to the plane because its \(z\)-coordinate is \(1\), not \(0\).

The entire line remains at \(z=1\), so it cannot intersect the plane \(z=0\).

## 4. Verification and Consistency Checks

For the first line, substituting \(t=1\) gives

\[
(0,0,1)+(2,1,-1)=(2,1,0).
\]

Its final \(z\)-coordinate is zero, confirming the intersection.

For the second line, the third coordinate is always

\[
z=1.
\]

It can never equal zero, so the line has no intersection with the plane.

The dot-product tests also agree with these conclusions:

\[
n\cdot v_1=-1\ne0,
\]

\[
n\cdot v_2=0.
\]

## 5. Final Answer

For the first line,

\[
\boxed{L_1:(x,y,z)=(0,0,1)+t(2,1,-1)}
\]

the line intersects the plane at

\[
\boxed{(2,1,0)}.
\]

For the second line,

\[
\boxed{L_2:(x,y,z)=(0,0,1)+t(2,1,0)},
\]

the direction vector is parallel to the plane, and the starting point is not on the plane.

Therefore,

\[
\boxed{L_2\text{ is parallel to the plane and has no common points with it}.}
\]

Parallelism is recognized directly from the zero dot product with the plane's normal vector.
