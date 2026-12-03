# Exercise 1. Vector Operations and Their Meaning

## 1. Problem Statement

For the vectors

\[
u=(2,-1,3),\qquad v=(-1,4,2),
\]

compute:

\[
u+v,\qquad u-v,\qquad 3u-2v.
\]

Then verify that

\[
(u+v)-v=u,
\]

and explain geometrically what adding two vectors means.

## 2. Theoretical Background

Vectors in \(\mathbb R^3\) are added and subtracted component by component. Scalar multiplication multiplies every component by the same scalar.

For \(u=(u_1,u_2,u_3)\) and \(v=(v_1,v_2,v_3)\),

\[
u+v=(u_1+v_1,u_2+v_2,u_3+v_3),
\]

\[
u-v=(u_1-v_1,u_2-v_2,u_3-v_3),
\]

\[
ku=(ku_1,ku_2,ku_3).
\]

These operations preserve the vector structure: the result is another vector in the same space.

Geometrically, vector addition can be represented by placing the tail of the second vector at the head of the first. The resulting vector runs from the starting point of the first vector to the ending point of the second. This is called the head-to-tail rule.

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate \(u+v\).**

Add corresponding components:

\[
\begin{aligned}
u+v
&=(2,-1,3)+(-1,4,2)\\
&=(2-1,-1+4,3+2)\\
&=(1,3,5).
\end{aligned}
\]

**Step 2: Calculate \(u-v\).**

Subtract corresponding components:

\[
\begin{aligned}
u-v
&=(2,-1,3)-(-1,4,2)\\
&=(2+1,-1-4,3-2)\\
&=(3,-5,1).
\end{aligned}
\]

**Step 3: Calculate \(3u-2v\).**

First multiply each vector by its scalar:

\[
3u=3(2,-1,3)=(6,-3,9),
\]

\[
2v=2(-1,4,2)=(-2,8,4).
\]

Now subtract:

\[
\begin{aligned}
3u-2v
&=(6,-3,9)-(-2,8,4)\\
&=(6+2,-3-8,9-4)\\
&=(8,-11,5).
\end{aligned}
\]

**Step 4: Verify that \((u+v)-v=u\).**

Using the result from Step 1:

\[
\begin{aligned}
(u+v)-v
&=(1,3,5)-(-1,4,2)\\
&=(1+1,3-4,5-2)\\
&=(2,-1,3).
\end{aligned}
\]

Since

\[
(2,-1,3)=u,
\]

the identity is verified.

**Step 5: Interpret vector addition geometrically.**

The vector \(u+v\) represents the combined displacement obtained by first moving according to \(u\), then moving according to \(v\). The resulting displacement is

\[
(1,3,5).
\]

The same result can be represented by the diagonal of the parallelogram whose adjacent sides are \(u\) and \(v\).

## 4. Verification and Consistency Checks

The subtraction check gives

\[
(1,3,5)-(-1,4,2)=(2,-1,3)=u.
\]

We can also verify the third result directly by components:

\[
3u-2v
=(6,-3,9)-(-2,8,4)
=(8,-11,5).
\]

Both calculations agree with the results above.

## 5. Final Answer

\[
\boxed{u+v=(1,3,5)}
\]

\[
\boxed{u-v=(3,-5,1)}
\]

\[
\boxed{3u-2v=(8,-11,5)}
\]

Also,

\[
\boxed{(u+v)-v=u}.
\]

Geometrically, vector addition combines displacements. The sum is represented by the diagonal of the parallelogram formed by the two vectors.
