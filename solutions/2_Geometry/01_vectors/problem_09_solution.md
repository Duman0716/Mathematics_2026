# Exercise 9. Cross Product as a Perpendicular Direction

## 1. Problem Statement

Given

\[
u=(1,2,0),\qquad v=(0,1,3),
\]

compute \(u\times v\).

Then:

1. Use dot products to check that the result is perpendicular to both vectors.
2. Compute \(v\times u\).
3. Compare the two cross products.

## 2. Theoretical Background

The cross product of two vectors in \(\mathbb R^3\) produces another vector that is perpendicular to both original vectors.

For

\[
u=(u_1,u_2,u_3),\qquad
v=(v_1,v_2,v_3),
\]

the cross product is

\[
u\times v=
\left(
u_2v_3-u_3v_2,\,
u_3v_1-u_1v_3,\,
u_1v_2-u_2v_1
\right).
\]

The cross product is anti-commutative:

\[
v\times u=-(u\times v).
\]

Thus, reversing the order of the vectors reverses the direction of the resulting perpendicular vector, while preserving its length.

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate \(u\times v\).**

Substitute

\[
u=(1,2,0),\qquad v=(0,1,3).
\]

Using the component formula,

\[
u\times v=
\left(
2\cdot3-0\cdot1,\,
0\cdot0-1\cdot3,\,
1\cdot1-2\cdot0
\right).
\]

Calculate each component:

\[
u\times v=(6,-3,1).
\]

**Step 2: Check perpendicularity to \(u\).**

A vector is perpendicular to \(u\) if their dot product is zero.

Calculate:

\[
\begin{aligned}
(u\times v)\cdot u
&=(6,-3,1)\cdot(1,2,0)\\
&=6-6+0\\
&=0.
\end{aligned}
\]

Therefore, \(u\times v\) is perpendicular to \(u\).

**Step 3: Check perpendicularity to \(v\).**

Calculate:

\[
\begin{aligned}
(u\times v)\cdot v
&=(6,-3,1)\cdot(0,1,3)\\
&=0-3+3\\
&=0.
\end{aligned}
\]

Therefore, \(u\times v\) is also perpendicular to \(v\).

**Step 4: Calculate \(v\times u\).**

Reverse the order:

\[
\begin{aligned}
v\times u
&=\left(
1\cdot0-3\cdot2,\,
3\cdot1-0\cdot0,\,
0\cdot2-1\cdot1
\right)\\
&=(-6,3,-1).
\end{aligned}
\]

**Step 5: Compare the results.**

We found

\[
u\times v=(6,-3,1)
\]

and

\[
v\times u=(-6,3,-1).
\]

Therefore,

\[
v\times u=-(u\times v).
\]

The two vectors have the same length but point in opposite directions.

## 4. Verification and Consistency Checks

Both perpendicularity conditions have been checked:

\[
(6,-3,1)\cdot(1,2,0)=0,
\]

\[
(6,-3,1)\cdot(0,1,3)=0.
\]

The reversed cross product also satisfies the anti-commutative property:

\[
-(6,-3,1)=(-6,3,-1)=v\times u.
\]

All checks agree with the cross-product rules.

## 5. Final Answer

\[
\boxed{u\times v=(6,-3,1)}
\]

\[
\boxed{(u\times v)\cdot u=0}
\]

\[
\boxed{(u\times v)\cdot v=0}
\]

Reversing the order gives

\[
\boxed{v\times u=(-6,3,-1)=-(u\times v)}.
\]

The cross product produces a direction perpendicular to both original vectors, and reversing the order reverses its orientation.
