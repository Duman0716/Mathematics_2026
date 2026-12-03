# Exercise 11. Plane Containing a Line and a Point

## 1. Problem Statement

Find the equation of the plane containing the line

\[
L:(x,y,z)=(1,0,2)+t(1,1,-1)
\]

and the point

\[
P=(0,2,1).
\]

Check that both the entire line and the given point lie in the plane.

## 2. Theoretical Background

A plane can be determined by two linearly independent direction vectors and one point.

If a line is contained in the plane, its direction vector lies in the plane. A second direction vector can be constructed by connecting a point on the line to another point that must belong to the plane.

Let \(A\) be a point on the line, \(v\) its direction vector, and \(P\) the additional point. Define

\[
w=P-A.
\]

The cross product

\[
n=v\times w
\]

produces a normal vector, provided \(v\) and \(w\) are not parallel.

The plane equation is then

\[
n\cdot(X-A)=0.
\]

## 3. Detailed Step-by-Step Solution

**Step 1: Identify a point and direction vector of the line.**

From the line equation,

\[
A=(1,0,2)
\]

and

\[
v=(1,1,-1).
\]

**Step 2: Construct a second direction vector.**

Connect the point \(A\) to the additional point \(P=(0,2,1)\):

\[
\begin{aligned}
w
&=P-A\\
&=(0,2,1)-(1,0,2)\\
&=(-1,2,-1).
\end{aligned}
\]

Both \(v\) and \(w\) must lie in the required plane.

**Step 3: Calculate a normal vector using the cross product.**

Calculate

\[
n=v\times w.
\]

Substitute:

\[
\begin{aligned}
n
&=(1,1,-1)\times(-1,2,-1)\\
&=\left(
1(-1)-(-1)(2),\,
(-1)(-1)-1(-1),\,
1(2)-1(-1)
\right)\\
&=(1,2,3).
\end{aligned}
\]

Therefore,

\[
n=(1,2,3).
\]

**Step 4: Construct the plane equation.**

Use point \(A=(1,0,2)\) and normal vector \(n=(1,2,3)\):

\[
1(x-1)+2(y-0)+3(z-2)=0.
\]

Expand:

\[
x-1+2y+3z-6=0.
\]

Simplify:

\[
\boxed{x+2y+3z-7=0}.
\]

## 4. Verification and Consistency Checks

**Check 1: Verify the additional point.**

Substitute \(P=(0,2,1)\):

\[
0+2(2)+3(1)-7=0+4+3-7=0.
\]

Thus, \(P\) lies in the plane.

**Check 2: Verify the entire line.**

The line has parametric coordinates

\[
x=1+t,\qquad y=t,\qquad z=2-t.
\]

Substitute them into the plane equation:

\[
\begin{aligned}
x+2y+3z-7
&=(1+t)+2t+3(2-t)-7\\
&=1+t+2t+6-3t-7\\
&=0.
\end{aligned}
\]

The result is zero for every \(t\in\mathbb R\). Therefore, every point on the line belongs to the plane.

**Check 3: Verify the normal vector.**

Calculate the dot products:

\[
\begin{aligned}
n\cdot v
&=(1,2,3)\cdot(1,1,-1)\\
&=1+2-3=0,
\end{aligned}
\]

and

\[
\begin{aligned}
n\cdot w
&=(1,2,3)\cdot(-1,2,-1)\\
&=-1+4-3=0.
\end{aligned}
\]

The normal vector is perpendicular to both plane directions.

## 5. Final Answer

The normal vector is

\[
\boxed{n=(1,2,3)}.
\]

The required plane equation is

\[
\boxed{x+2y+3z-7=0}.
\]

The additional point satisfies the equation, and substituting the entire parametric line gives zero for every parameter value. Hence, the plane contains both the line and the point.
