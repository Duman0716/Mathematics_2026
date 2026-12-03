# Exercise 13. Closest Point on a Plane

## 1. Problem Statement

Find the point on the plane

\[
x+2y+2z=4
\]

that is closest to

\[
P=(3,0,0).
\]

Calculate the distance and check that the segment joining the two points is perpendicular to the plane.

## 2. Theoretical Background

The closest point on a plane to a given point is its orthogonal projection onto that plane.

For a plane

\[
n\cdot x=d,
\]

the normal vector \(n\) determines the direction of the shortest displacement.

The projection of a point \(P\) onto the plane is

\[
H=P-\frac{n\cdot P-d}{\|n\|^2}n.
\]

The distance is the length of the displacement:

\[
d(P,\Pi)=\|P-H\|.
\]

The segment joining \(P\) and \(H\) must be parallel to the normal vector and therefore perpendicular to the plane.

## 3. Detailed Step-by-Step Solution

**Step 1: Identify the normal vector and plane constant.**

Rewrite the plane as

\[
x+2y+2z=4.
\]

Its normal vector is

\[
n=(1,2,2)
\]

and

\[
d=4.
\]

**Step 2: Calculate \(n\cdot P\).**

For \(P=(3,0,0)\),

\[
\begin{aligned}
n\cdot P
&=(1)(3)+(2)(0)+(2)(0)\\
&=3.
\end{aligned}
\]

**Step 3: Calculate \(\|n\|^2\).**

\[
\begin{aligned}
\|n\|^2
&=1^2+2^2+2^2\\
&=1+4+4\\
&=9.
\end{aligned}
\]

**Step 4: Calculate the closest point using projection.**

Apply the formula:

\[
H=P-\frac{n\cdot P-d}{\|n\|^2}n.
\]

Substitute:

\[
\begin{aligned}
H
&=(3,0,0)-\frac{3-4}{9}(1,2,2)\\
&=(3,0,0)+\frac19(1,2,2)\\
&=\left(3+\frac19,\frac29,\frac29\right)\\
&=\left(\frac{28}{9},\frac29,\frac29\right).
\end{aligned}
\]

**Step 5: Calculate the distance.**

The displacement from \(P\) to \(H\) is

\[
\begin{aligned}
H-P
&=\left(\frac{28}{9},\frac29,\frac29\right)-(3,0,0)\\
&=\left(\frac19,\frac29,\frac29\right).
\end{aligned}
\]

Its length is

\[
\begin{aligned}
d(P,\Pi)
&=\sqrt{\left(\frac19\right)^2+
\left(\frac29\right)^2+
\left(\frac29\right)^2}\\
&=\sqrt{\frac{1+4+4}{81}}\\
&=\sqrt{\frac9{81}}\\
&=\frac13.
\end{aligned}
\]

## 4. Verification and Consistency Checks

**Check 1: Verify that \(H\) lies on the plane.**

Substitute

\[
H=\left(\frac{28}{9},\frac29,\frac29\right):
\]

\[
\begin{aligned}
x+2y+2z
&=\frac{28}{9}+2\left(\frac29\right)+2\left(\frac29\right)\\
&=\frac{28}{9}+\frac49+\frac49\\
&=\frac{36}{9}\\
&=4.
\end{aligned}
\]

Thus, \(H\) belongs to the plane.

**Check 2: Verify perpendicularity.**

The displacement is

\[
H-P=\left(\frac19,\frac29,\frac29\right).
\]

This can be written as

\[
H-P=\frac19(1,2,2)=\frac19n.
\]

Therefore, it is parallel to the normal vector and perpendicular to the plane.

**Check 3: Compare with the point-to-plane distance formula.**

The distance formula gives

\[
\begin{aligned}
d(P,\Pi)
&=\frac{|3-4|}{\sqrt{1^2+2^2+2^2}}\\
&=\frac1{\sqrt9}\\
&=\frac13.
\end{aligned}
\]

This agrees with the projection calculation.

## 5. Final Answer

The closest point on the plane is

\[
\boxed{H=\left(\frac{28}{9},\frac29,\frac29\right)}.
\]

The distance is

\[
\boxed{d(P,\Pi)=\frac13}.
\]

The displacement from \(P\) to \(H\) is

\[
\boxed{H-P=\frac19(1,2,2)},
\]

which is parallel to the plane's normal vector. Hence, the segment is perpendicular to the plane.
