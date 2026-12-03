# Exercise 4. Dot Product and Perpendicularity

## 1. Problem Statement

Given

\[
u=(1,2,-1),\qquad v=(2,-1,3),
\]

compute \(u\cdot v\) and determine whether the vectors are perpendicular.

Then find \(a\) such that

\[
w=(2,-1,a)
\]

is perpendicular to \(u\), and check the result.

## 2. Theoretical Background

The dot product of two vectors in \(\mathbb R^3\) is defined by

\[
u\cdot v=u_1v_1+u_2v_2+u_3v_3.
\]

Two nonzero vectors are perpendicular if and only if their dot product is zero:

\[
u\cdot v=0.
\]

This condition is useful not only for testing perpendicularity but also for finding unknown vector components. If an unknown vector must be perpendicular to a known vector, its components must satisfy a dot-product equation equal to zero.

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate \(u\cdot v\).**

Substitute the components:

\[
\begin{aligned}
u\cdot v
&=(1)(2)+(2)(-1)+(-1)(3)\\
&=2-2-3\\
&=-3.
\end{aligned}
\]

**Step 2: Determine whether \(u\) and \(v\) are perpendicular.**

The dot product is

\[
u\cdot v=-3.
\]

Since

\[
-3\ne0,
\]

the vectors are not perpendicular.

**Step 3: Find \(a\) so that \(w\perp u\).**

The vector is

\[
w=(2,-1,a).
\]

For perpendicularity, impose the condition

\[
u\cdot w=0.
\]

Substitute \(u=(1,2,-1)\):

\[
\begin{aligned}
u\cdot w
&=(1)(2)+(2)(-1)+(-1)(a)\\
&=2-2-a\\
&=-a.
\end{aligned}
\]

Set the expression equal to zero:

\[
-a=0.
\]

Therefore,

\[
a=0.
\]

**Step 4: Write the resulting vector.**

With \(a=0\),

\[
w=(2,-1,0).
\]

## 4. Verification and Consistency Checks

Check the dot product using the resulting vector:

\[
\begin{aligned}
u\cdot w
&=(1)(2)+(2)(-1)+(-1)(0)\\
&=2-2+0\\
&=0.
\end{aligned}
\]

The dot product is zero, so \(u\) and \(w\) are perpendicular. This confirms the value of \(a\).

The original pair has dot product \(-3\), not zero, confirming that \(u\) and \(v\) are not perpendicular.

## 5. Final Answer

The dot product of the original vectors is

\[
\boxed{u\cdot v=-3}.
\]

Therefore, \(u\) and \(v\) are not perpendicular.

The required value is

\[
\boxed{a=0}.
\]

The resulting vector is

\[
\boxed{w=(2,-1,0)},
\]

and it satisfies

\[
\boxed{u\cdot w=0}.
\]
