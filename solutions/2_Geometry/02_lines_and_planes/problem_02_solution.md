# Exercise 2. A Line in Space

## 1. Problem Statement

Given the line

\[
L:(x,y,z)=(2,-1,3)+t(1,2,-2),
\]

state a point on the line and its direction vector.

Determine whether \(P=(4,3,-1)\) lies on \(L\), and find the point corresponding to \(t=-1\).

## 2. Theoretical Background

A line in three-dimensional space can be written as

\[
(x,y,z)=P_0+t\,v,
\]

where:

- \(P_0\) is a fixed point on the line.
- \(v\) is the direction vector.
- \(t\in\mathbb R\) is a parameter.

In coordinate form,

\[
x=x_0+tv_1,\quad
y=y_0+tv_2,\quad
z=z_0+tv_3.
\]

To test whether a point lies on the line, we check whether one common parameter value satisfies all three coordinate equations.

## 3. Detailed Step-by-Step Solution

**Step 1: Identify a point and direction vector.**

Comparing the given equation with the standard form,

\[
(x,y,z)=P_0+tv,
\]

we obtain

\[
\boxed{P_0=(2,-1,3)}
\]

and

\[
\boxed{v=(1,2,-2)}.
\]

**Step 2: Write the coordinate equations.**

Expanding the vector equation gives

\[
\begin{cases}
x=2+t,\\
y=-1+2t,\\
z=3-2t.
\end{cases}
\]

**Step 3: Test whether \(P=(4,3,-1)\) lies on the line.**

Substitute its coordinates into the equations.

From the first coordinate,

\[
4=2+t
\quad\Longrightarrow\quad t=2.
\]

Check the second coordinate:

\[
-1+2(2)=3.
\]

Check the third coordinate:

\[
3-2(2)=-1.
\]

All three coordinates are satisfied by the same value \(t=2\). Therefore, \(P\) lies on the line.

**Step 4: Find the point corresponding to \(t=-1\).**

Substitute \(t=-1\):

\[
\begin{aligned}
x&=2-1=1,\\
y&=-1+2(-1)=-3,\\
z&=3-2(-1)=5.
\end{aligned}
\]

The required point is

\[
(1,-3,5).
\]

## 4. Verification and Consistency Checks

For \(t=2\), the line gives

\[
\begin{aligned}
(x,y,z)
&=(2,-1,3)+2(1,2,-2)\\
&=(2,-1,3)+(2,4,-4)\\
&=(4,3,-1).
\end{aligned}
\]

This reproduces \(P\) exactly.

For \(t=-1\),

\[
(2,-1,3)-(1,2,-2)=(1,-3,5),
\]

confirming the second result.

## 5. Final Answer

A point on the line is

\[
\boxed{P_0=(2,-1,3)}.
\]

Its direction vector is

\[
\boxed{v=(1,2,-2)}.
\]

The point \(P=(4,3,-1)\) lies on the line because it corresponds to

\[
\boxed{t=2}.
\]

For \(t=-1\), the point is

\[
\boxed{(1,-3,5)}.
\]
