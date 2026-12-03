# Exercise 7. Linear Dependence Without Heavy Computation

## 1. Problem Statement

Given

\[
u=(1,2,3),\qquad
v=(2,4,6),\qquad
w=(0,1,1),
\]

identify a specific relation between \(u\) and \(v\), decide whether the three vectors can be linearly independent, and explain why no long calculation is needed.

## 2. Theoretical Background

A collection of vectors is linearly dependent if at least one vector can be expressed as a linear combination of the others.

Equivalently, vectors \(u,v,w\) are linearly dependent if there are scalars \(a,b,c\), not all zero, such that

\[
au+bv+cw=0.
\]

A particularly simple way to recognize dependence is to check whether one vector is a scalar multiple of another.

If

\[
v=ku
\]

for some scalar \(k\), then \(u\) and \(v\) already form a linearly dependent pair. Adding more vectors cannot make the entire collection linearly independent.

## 3. Detailed Step-by-Step Solution

**Step 1: Compare \(u\) and \(v\).**

The vectors are

\[
u=(1,2,3),\qquad v=(2,4,6).
\]

Multiply \(u\) by \(2\):

\[
\begin{aligned}
2u
&=2(1,2,3)\\
&=(2,4,6).
\end{aligned}
\]

This is exactly \(v\). Therefore,

\[
v=2u.
\]

**Step 2: Write an explicit dependence relation.**

Rearrange the relation \(v=2u\):

\[
2u-v=0.
\]

This is a nontrivial linear relation because its coefficients \(2\) and \(-1\) are not both zero.

For the three-vector collection, we can write

\[
2u-v+0w=0.
\]

The coefficients are not all zero, so the three vectors are linearly dependent.

**Step 3: Explain why \(w\) does not change the conclusion.**

The vector \(w=(0,1,1)\) does not remove the existing dependence between \(u\) and \(v\).

Linear independence requires every nontrivial linear combination that equals zero to be impossible. Since we have already found one nontrivial relation, the full collection cannot be independent.

No determinant or system of equations is necessary.

## 4. Verification and Consistency Checks

Substitute the vectors into the relation:

\[
\begin{aligned}
2u-v
&=2(1,2,3)-(2,4,6)\\
&=(2,4,6)-(2,4,6)\\
&=(0,0,0).
\end{aligned}
\]

The relation is verified directly.

## 5. Final Answer

The specific relation is

\[
\boxed{v=2u}.
\]

Equivalently,

\[
\boxed{2u-v+0w=0}.
\]

Therefore,

\[
\boxed{\{u,v,w\}\text{ is linearly dependent}.}
\]

The dependence is immediately visible because \(v\) is twice \(u\). No lengthy calculation is needed.
