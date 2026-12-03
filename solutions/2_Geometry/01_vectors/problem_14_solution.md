# Exercise 14. Closest Point on a Line

## 1. Problem Statement

Given the point

\[
P=(4,1)
\]

and a line through the origin with direction vector

\[
v=(1,2),
\]

use projection to find:

1. The closest point on the line to \(P\).
2. The distance from \(P\) to the line.
3. A verification that the appropriate vector is perpendicular to the direction of the line.

## 2. Theoretical Background

A line through the origin with direction vector \(v\) consists of all scalar multiples of \(v\):

\[
L=\{tv:t\in\mathbb R\}.
\]

The closest point on this line to a point \(P\) is the projection of \(P\) onto the direction vector \(v\):

\[
Q=\operatorname{proj}_v P
=\frac{P\cdot v}{v\cdot v}v.
\]

The shortest displacement from the line to \(P\) is the residual vector

\[
r=P-Q.
\]

At the closest point, this residual must be perpendicular to the line's direction. Therefore,

\[
r\cdot v=0.
\]

The distance from \(P\) to the line is the length of the residual:

\[
d(P,L)=\|P-Q\|.
\]

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate \(P\cdot v\).**

Given

\[
P=(4,1),\qquad v=(1,2),
\]

we obtain

\[
\begin{aligned}
P\cdot v
&=(4)(1)+(1)(2)\\
&=4+2\\
&=6.
\end{aligned}
\]

**Step 2: Calculate \(v\cdot v\).**

\[
\begin{aligned}
v\cdot v
&=(1)(1)+(2)(2)\\
&=1+4\\
&=5.
\end{aligned}
\]

**Step 3: Find the closest point using projection.**

Apply the projection formula:

\[
Q=\frac{P\cdot v}{v\cdot v}v.
\]

Substitute the values:

\[
\begin{aligned}
Q
&=\frac65(1,2)\\
&=\left(\frac65,\frac{12}{5}\right).
\end{aligned}
\]

This point belongs to the line because it is a scalar multiple of \(v\).

**Step 4: Calculate the residual vector.**

The vector from the closest point \(Q\) to \(P\) is

\[
r=P-Q.
\]

Therefore,

\[
\begin{aligned}
r
&=(4,1)-\left(\frac65,\frac{12}{5}\right)\\
&=\left(4-\frac65,1-\frac{12}{5}\right)\\
&=\left(\frac{20}{5}-\frac65,
\frac55-\frac{12}{5}\right)\\
&=\left(\frac{14}{5},-\frac75\right).
\end{aligned}
\]

**Step 5: Calculate the distance.**

The distance is the length of \(r\):

\[
\begin{aligned}
d(P,L)
&=\|r\|\\
&=\sqrt{\left(\frac{14}{5}\right)^2+
\left(-\frac75\right)^2}\\
&=\sqrt{\frac{196}{25}+\frac{49}{25}}\\
&=\sqrt{\frac{245}{25}}\\
&=\frac{\sqrt{245}}5\\
&=\frac{7\sqrt5}{5}.
\end{aligned}
\]

**Step 6: Check perpendicularity.**

Calculate the dot product of the residual and the line direction:

\[
\begin{aligned}
r\cdot v
&=\left(\frac{14}{5},-\frac75\right)\cdot(1,2)\\
&=\frac{14}{5}-\frac{14}{5}\\
&=0.
\end{aligned}
\]

Thus, the shortest displacement is perpendicular to the line.

## 4. Verification and Consistency Checks

First, verify that the closest point lies on the line:

\[
Q=\frac65(1,2).
\]

It is a scalar multiple of \(v\), so \(Q\in L\).

Second, verify perpendicularity:

\[
\left(\frac{14}{5},-\frac75\right)\cdot(1,2)=0.
\]

This confirms that the residual is perpendicular to the line. In Euclidean geometry, the perpendicular segment from a point to a line is the shortest segment connecting them.

Finally, the distance is positive:

\[
\frac{7\sqrt5}{5}>0,
\]

which is consistent with the fact that \(P\) does not lie on the line.

## 5. Final Answer

The closest point on the line is

\[
\boxed{Q=\left(\frac65,\frac{12}{5}\right)}.
\]

The distance from \(P\) to the line is

\[
\boxed{d(P,L)=\frac{7\sqrt5}{5}}.
\]

The residual vector is

\[
\boxed{r=\left(\frac{14}{5},-\frac75\right)}.
\]

It satisfies

\[
\boxed{r\cdot v=0},
\]

confirming that the shortest displacement is perpendicular to the line.
