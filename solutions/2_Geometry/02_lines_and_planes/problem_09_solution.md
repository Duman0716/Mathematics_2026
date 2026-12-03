# Exercise 9. Distances

## 1. Problem Statement

Compute:

1. The distance from \(P=(2,3)\) to the line
   \[
   3x+4y-10=0.
   \]
2. The distance from \(Q=(2,-1,3)\) to the plane
   \[
   2x-2y+z-4=0.
   \]

Compare the two formulas and explain their common connection with the normal direction.

## 2. Theoretical Background

For a point \(P=(x_0,y_0)\) and a line

\[
ax+by+c=0,
\]

the perpendicular distance is

\[
d(P,L)=
\frac{|ax_0+by_0+c|}{\sqrt{a^2+b^2}}.
\]

For a point \(Q=(x_0,y_0,z_0)\) and a plane

\[
ax+by+cz+d=0,
\]

the perpendicular distance is

\[
d(Q,\Pi)=
\frac{|ax_0+by_0+cz_0+d|}
{\sqrt{a^2+b^2+c^2}}.
\]

In both formulas, the numerator measures the signed displacement in the normal direction, while the denominator accounts for the length of the normal vector.

The absolute value ensures that distance is nonnegative.

## 3. Detailed Step-by-Step Solution

**Part 1: Distance from \(P=(2,3)\) to the line.**

The line is

\[
3x+4y-10=0.
\]

Its coefficients are

\[
a=3,\qquad b=4,\qquad c=-10.
\]

Substitute \(P=(2,3)\) into the distance formula:

\[
d(P,L)=
\frac{|3(2)+4(3)-10|}
{\sqrt{3^2+4^2}}.
\]

Simplify the numerator:

\[
|6+12-10|=|8|=8.
\]

Simplify the denominator:

\[
\sqrt{9+16}=\sqrt{25}=5.
\]

Therefore,

\[
\boxed{d(P,L)=\frac85}.
\]

**Part 2: Distance from \(Q=(2,-1,3)\) to the plane.**

The plane is

\[
2x-2y+z-4=0.
\]

Its coefficients are

\[
a=2,\quad b=-2,\quad c=1,\quad d=-4.
\]

Substitute \(Q=(2,-1,3)\):

\[
d(Q,\Pi)=
\frac{|2(2)-2(-1)+3-4|}
{\sqrt{2^2+(-2)^2+1^2}}.
\]

Simplify the numerator:

\[
|4+2+3-4|=|5|=5.
\]

Simplify the denominator:

\[
\sqrt{4+4+1}=\sqrt9=3.
\]

Therefore,

\[
\boxed{d(Q,\Pi)=\frac53}.
\]

**Part 3: Compare the formulas geometrically.**

The line's normal vector is

\[
n_L=(3,4),
\]

and the plane's normal vector is

\[
n_\Pi=(2,-2,1).
\]

In both cases, the shortest distance is measured along a direction perpendicular to the geometric object.

The formulas have the same structure: evaluate the defining linear equation at the point, take the absolute value, and divide by the norm of the normal vector.

## 4. Verification and Consistency Checks

For the line, the normal vector has length

\[
\sqrt{3^2+4^2}=5.
\]

The absolute value of the line expression at \(P\) is \(8\), giving \(8/5\).

For the plane, the normal vector has length

\[
\sqrt{2^2+(-2)^2+1^2}=3.
\]

The absolute value of the plane expression at \(Q\) is \(5\), giving \(5/3\).

Both distances are positive, as required.

## 5. Final Answer

The distance from \(P=(2,3)\) to the line is

\[
\boxed{\frac85}.
\]

The distance from \(Q=(2,-1,3)\) to the plane is

\[
\boxed{\frac53}.
\]

Both formulas measure perpendicular distance using the normal direction of the line or plane.
