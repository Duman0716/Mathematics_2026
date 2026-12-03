# Exercise 6. Angle Between Planes

## 1. Problem Statement

Given the planes

\[
\Pi_1:x+y+z=1
\]

and

\[
\Pi_2:x-y=2,
\]

use their normal vectors to determine whether the planes are parallel. If they are not parallel, compute the angle between them and explain why the normal vectors are sufficient.

## 2. Theoretical Background

The coefficients of a plane equation determine its normal vector.

For

\[
ax+by+cz=d,
\]

the normal vector is

\[
n=(a,b,c).
\]

Two planes are parallel if their normal vectors are scalar multiples of one another.

The angle between two planes is conventionally taken as the acute or right angle between their normal directions. It can be computed using

\[
\cos\theta=
\frac{|n_1\cdot n_2|}
{\|n_1\|\|n_2\|}.
\]

The absolute value accounts for the fact that reversing a normal vector does not change the geometric plane.

## 3. Detailed Step-by-Step Solution

**Step 1: Identify the normal vectors.**

For the first plane,

\[
x+y+z=1,
\]

the normal vector is

\[
n_1=(1,1,1).
\]

For the second plane,

\[
x-y=2,
\]

the normal vector is

\[
n_2=(1,-1,0).
\]

**Step 2: Determine whether the planes are parallel.**

The vectors are not scalar multiples.

For example, the first components are both \(1\), which would require a scalar multiple factor of \(1\). But the second components are \(1\) and \(-1\), so that factor cannot work.

Therefore, the planes are not parallel.

**Step 3: Calculate the dot product.**

\[
\begin{aligned}
n_1\cdot n_2
&=(1)(1)+(1)(-1)+(1)(0)\\
&=1-1+0\\
&=0.
\end{aligned}
\]

**Step 4: Calculate the normal lengths.**

For the first normal vector,

\[
\|n_1\|=\sqrt{1^2+1^2+1^2}=\sqrt3.
\]

For the second,

\[
\|n_2\|=\sqrt{1^2+(-1)^2+0^2}=\sqrt2.
\]

**Step 5: Calculate the angle between the planes.**

Using the angle formula,

\[
\cos\theta=
\frac{|0|}{\sqrt3\sqrt2}=0.
\]

Therefore,

\[
\theta=\arccos(0)=90^\circ.
\]

The planes are perpendicular.

**Step 6: Explain why normal vectors are sufficient.**

The orientation of a plane is completely determined by its normal direction.

Therefore, the angle between two planes depends only on the angle between their normal vectors. Their positions in space affect where the planes are located, but not the angle between them.

## 4. Verification and Consistency Checks

The dot product is zero:

\[
n_1\cdot n_2=0.
\]

Thus, the normal vectors are perpendicular.

Two planes with perpendicular normal vectors meet at a right angle, so the calculated angle of \(90^\circ\) is consistent.

The normal vectors are also not scalar multiples, confirming that the planes are not parallel.

## 5. Final Answer

The normal vectors are

\[
\boxed{n_1=(1,1,1)}
\]

and

\[
\boxed{n_2=(1,-1,0)}.
\]

They are not scalar multiples, so the planes are not parallel.

Their dot product is

\[
\boxed{n_1\cdot n_2=0}.
\]

The angle between the planes is

\[
\boxed{\theta=90^\circ}.
\]

The planes are perpendicular.
