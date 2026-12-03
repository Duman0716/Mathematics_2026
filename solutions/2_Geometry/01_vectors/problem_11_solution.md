# Exercise 11. Decomposition into Parallel and Perpendicular Components

## 1. Problem Statement

Decompose

\[
u=(3,4)
\]

into components parallel and perpendicular to

\[
v=(1,2).
\]

Check that

\[
u=u_{\parallel}+u_{\perp},
\qquad
u_{\perp}\cdot v=0.
\]

Explain why these are two independent checks of correctness.

## 2. Theoretical Background

Every vector \(u\) can be decomposed into a component parallel to a nonzero vector \(v\) and a component perpendicular to it.

The parallel component is the projection:

\[
u_{\parallel}
=
\operatorname{proj}_v u
=
\frac{u\cdot v}{v\cdot v}v.
\]

The perpendicular component is the difference between the original vector and its projection:

\[
u_{\perp}=u-u_{\parallel}.
\]

The decomposition must satisfy two conditions:

\[
u=u_{\parallel}+u_{\perp}
\]

and

\[
u_{\perp}\cdot v=0.
\]

The first condition checks that the two components reconstruct the original vector. The second checks that the remaining component is genuinely perpendicular to \(v\).

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate \(u\cdot v\).**

Given

\[
u=(3,4),\qquad v=(1,2),
\]

we obtain

\[
\begin{aligned}
u\cdot v
&=(3)(1)+(4)(2)\\
&=3+8\\
&=11.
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

**Step 3: Find the parallel component.**

Apply the projection formula:

\[
u_{\parallel}
=
\frac{u\cdot v}{v\cdot v}v.
\]

Substitute the values:

\[
\begin{aligned}
u_{\parallel}
&=\frac{11}{5}(1,2)\\
&=\left(\frac{11}{5},\frac{22}{5}\right).
\end{aligned}
\]

**Step 4: Find the perpendicular component.**

Subtract the parallel component from \(u\):

\[
u_{\perp}=u-u_{\parallel}.
\]

Therefore,

\[
\begin{aligned}
u_{\perp}
&=(3,4)-\left(\frac{11}{5},\frac{22}{5}\right)\\
&=\left(3-\frac{11}{5},4-\frac{22}{5}\right)\\
&=\left(\frac{15}{5}-\frac{11}{5},
\frac{20}{5}-\frac{22}{5}\right)\\
&=\left(\frac45,-\frac25\right).
\end{aligned}
\]

**Step 5: Check that the components reconstruct \(u\).**

Add the two components:

\[
\begin{aligned}
u_{\parallel}+u_{\perp}
&=\left(\frac{11}{5},\frac{22}{5}\right)
+\left(\frac45,-\frac25\right)\\
&=\left(\frac{15}{5},\frac{20}{5}\right)\\
&=(3,4)\\
&=u.
\end{aligned}
\]

**Step 6: Check perpendicularity.**

Calculate the dot product of \(u_{\perp}\) and \(v\):

\[
\begin{aligned}
u_{\perp}\cdot v
&=\left(\frac45,-\frac25\right)\cdot(1,2)\\
&=\frac45-\frac45\\
&=0.
\end{aligned}
\]

Thus, the perpendicular component is indeed perpendicular to \(v\).

**Step 7: Explain the two checks.**

The reconstruction check verifies that no part of the original vector has been lost or added.

The dot-product check verifies the geometric relationship between the perpendicular component and \(v\).

These conditions test different properties. A pair of components could add up to \(u\) without being perpendicular and therefore would not necessarily be the required projection decomposition. Both checks are needed.

## 4. Verification and Consistency Checks

The reconstruction condition is satisfied:

\[
\left(\frac{11}{5},\frac{22}{5}\right)
+
\left(\frac45,-\frac25\right)
=(3,4).
\]

The perpendicularity condition is also satisfied:

\[
\left(\frac45,-\frac25\right)\cdot(1,2)=0.
\]

Therefore, both defining properties of the decomposition hold.

## 5. Final Answer

The parallel component is

\[
\boxed{u_{\parallel}=\left(\frac{11}{5},\frac{22}{5}\right)}.
\]

The perpendicular component is

\[
\boxed{u_{\perp}=\left(\frac45,-\frac25\right)}.
\]

They satisfy

\[
\boxed{u=u_{\parallel}+u_{\perp}=(3,4)}
\]

and

\[
\boxed{u_{\perp}\cdot v=0}.
\]

The first check confirms reconstruction, while the second confirms perpendicularity.
