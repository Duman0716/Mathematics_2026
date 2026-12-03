# Exercise 8. Linear Combination and Checking the Result

## 1. Problem Statement

Determine whether

\[
w=(5,1)
\]

can be written as

\[
w=au+bv,
\]

where

\[
u=(1,1),\qquad v=(2,-1).
\]

If such coefficients exist, find \(a\) and \(b\), reconstruct \(w\), and explain the geometric meaning of the coefficients.

## 2. Theoretical Background

A linear combination of vectors \(u\) and \(v\) is an expression of the form

\[
au+bv,
\]

where \(a\) and \(b\) are scalars.

For two vectors in \(\mathbb R^2\), the equation

\[
w=au+bv
\]

can be solved by comparing the coordinates of both sides.

If the equation has a solution, then \(w\) belongs to the span of \(u\) and \(v\). The span is the set of all possible linear combinations of those vectors.

## 3. Detailed Step-by-Step Solution

**Step 1: Substitute the vectors into the equation.**

We have

\[
(5,1)=a(1,1)+b(2,-1).
\]

Multiply the vectors by their respective scalars:

\[
(5,1)=(a,a)+(2b,-b).
\]

Add the components:

\[
(5,1)=(a+2b,a-b).
\]

**Step 2: Create a system of equations.**

Compare the first coordinates:

\[
a+2b=5.
\]

Compare the second coordinates:

\[
a-b=1.
\]

Thus, the system is

\[
\begin{cases}
a+2b=5,\\
a-b=1.
\end{cases}
\]

**Step 3: Solve for \(a\) and \(b\).**

From the second equation,

\[
a=1+b.
\]

Substitute this into the first equation:

\[
\begin{aligned}
(1+b)+2b&=5\\
1+3b&=5\\
3b&=4\\
b&=\frac43.
\end{aligned}
\]

Now calculate \(a\):

\[
\begin{aligned}
a&=1+b\\
&=1+\frac43\\
&=\frac73.
\end{aligned}
\]

Therefore,

\[
a=\frac73,\qquad b=\frac43.
\]

**Step 4: Reconstruct \(w\) from the coefficients.**

Substitute the coefficients:

\[
w=\frac73(1,1)+\frac43(2,-1).
\]

Calculate each scalar multiple:

\[
\frac73(1,1)=\left(\frac73,\frac73\right),
\]

\[
\frac43(2,-1)=\left(\frac83,-\frac43\right).
\]

Add the vectors:

\[
\begin{aligned}
w
&=\left(\frac73+\frac83,\frac73-\frac43\right)\\
&=\left(\frac{15}{3},\frac33\right)\\
&=(5,1).
\end{aligned}
\]

This reproduces the required vector.

**Step 5: Interpret the result geometrically.**

The coefficients describe how much of each given vector is used to construct \(w\).

Here, the vector \(w\) is obtained by combining \(\frac73\) copies of \(u\) and \(\frac43\) copies of \(v\).

Since such coefficients exist, \(w\) belongs to the span of \(u\) and \(v\).

## 4. Verification and Consistency Checks

Substitute the coefficients into the coordinate equations:

\[
a+2b=\frac73+2\left(\frac43\right)
=\frac{15}{3}=5,
\]

\[
a-b=\frac73-\frac43=\frac33=1.
\]

Both original equations are satisfied.

The direct reconstruction also gives

\[
\frac73u+\frac43v=(5,1)=w.
\]

Thus, the solution is consistent.

## 5. Final Answer

The vector \(w\) can be expressed as a linear combination of \(u\) and \(v\).

The coefficients are

\[
\boxed{a=\frac73,\qquad b=\frac43}.
\]

The resulting representation is

\[
\boxed{w=\frac73u+\frac43v=(5,1)}.
\]

Geometrically, \(w\) belongs to the span of the two given vectors.
