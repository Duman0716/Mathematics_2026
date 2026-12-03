# Exercise 8. Intersection Point of a Line and a Plane

## 1. Problem Statement

Find the intersection point of the line

\[
(x,y,z)=(1,0,2)+t(1,2,-1)
\]

with the plane

\[
x+y+z=4.
\]

Check the result by substituting it into both descriptions.

## 2. Theoretical Background

A line in parametric form is

\[
(x,y,z)=P_0+tv.
\]

To find its intersection with a plane, substitute the parametric coordinates into the plane equation.

If the resulting equation has exactly one solution for \(t\), the line intersects the plane at one point.

Once the parameter is known, substitute it back into the line equation to obtain the intersection coordinates.

## 3. Detailed Step-by-Step Solution

**Step 1: Write the line in coordinate form.**

From

\[
(x,y,z)=(1,0,2)+t(1,2,-1),
\]

we obtain

\[
\begin{cases}
x=1+t,\\
y=2t,\\
z=2-t.
\end{cases}
\]

**Step 2: Substitute into the plane equation.**

The plane is

\[
x+y+z=4.
\]

Substitute the three parametric expressions:

\[
(1+t)+2t+(2-t)=4.
\]

Simplify:

\[
3+2t=4.
\]

Therefore,

\[
2t=1
\]

and

\[
t=\frac12.
\]

**Step 3: Calculate the intersection point.**

Substitute \(t=\frac12\) into the line:

\[
\begin{aligned}
x&=1+\frac12=\frac32,\\
y&=2\left(\frac12\right)=1,\\
z&=2-\frac12=\frac32.
\end{aligned}
\]

Thus, the intersection point is

\[
\left(\frac32,1,\frac32\right).
\]

## 4. Verification and Consistency Checks

**Check 1: Verify the point on the line.**

Using \(t=\frac12\),

\[
\begin{aligned}
(1,0,2)+\frac12(1,2,-1)
&=\left(1+\frac12,0+1,2-\frac12\right)\\
&=\left(\frac32,1,\frac32\right).
\end{aligned}
\]

The point belongs to the line.

**Check 2: Verify the point on the plane.**

Substitute into \(x+y+z=4\):

\[
\frac32+1+\frac32=3+1=4.
\]

The point also belongs to the plane.

Both descriptions are satisfied.

## 5. Final Answer

The intersection parameter is

\[
\boxed{t=\frac12}.
\]

The intersection point is

\[
\boxed{\left(\frac32,1,\frac32\right)}.
\]

It satisfies both the line equation and the plane equation.
