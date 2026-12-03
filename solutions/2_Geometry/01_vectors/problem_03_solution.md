# Exercise 3. Vector Normalization

## 1. Problem Statement

Given

\[
v=(3,4),
\]

find a unit vector \(e\) with the same direction and orientation.

Then:

1. Check that \(\|e\|=1\).
2. Reconstruct \(v\) in the form \(v=\|v\|e\).
3. Explain what changes during normalization and what remains unchanged.

## 2. Theoretical Background

A unit vector is a vector whose length is exactly \(1\).

For a nonzero vector \(v\), its unit vector in the same direction is obtained by dividing the vector by its length:

\[
e=\frac{v}{\|v\|}.
\]

For \(v=(x,y)\), the Euclidean norm is

\[
\|v\|=\sqrt{x^2+y^2}.
\]

Normalization changes the length of a nonzero vector to \(1\), while preserving its direction and orientation. It does not reverse the vector because the divisor \(\|v\|\) is positive.

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate the length of \(v\).**

For \(v=(3,4)\),

\[
\begin{aligned}
\|v\|
&=\sqrt{3^2+4^2}\\
&=\sqrt{9+16}\\
&=\sqrt{25}\\
&=5.
\end{aligned}
\]

**Step 2: Divide the vector by its length.**

The unit vector is

\[
e=\frac{v}{\|v\|}.
\]

Substitute \(v=(3,4)\) and \(\|v\|=5\):

\[
\begin{aligned}
e
&=\frac{1}{5}(3,4)\\
&=\left(\frac35,\frac45\right).
\end{aligned}
\]

**Step 3: Verify that \(e\) is a unit vector.**

Calculate its norm:

\[
\begin{aligned}
\|e\|
&=\sqrt{\left(\frac35\right)^2+
\left(\frac45\right)^2}\\
&=\sqrt{\frac9{25}+\frac{16}{25}}\\
&=\sqrt{\frac{25}{25}}\\
&=1.
\end{aligned}
\]

Thus, \(e\) has unit length.

**Step 4: Reconstruct \(v\).**

The required representation is

\[
v=\|v\|e.
\]

Using the values found above:

\[
\begin{aligned}
\|v\|e
&=5\left(\frac35,\frac45\right)\\
&=(3,4)\\
&=v.
\end{aligned}
\]

The original vector is therefore recovered exactly.

**Step 5: Interpret normalization.**

Before normalization, the vector has length \(5\). After normalization, it has length \(1\).

The direction and orientation remain unchanged because both components are multiplied by the same positive factor \(1/5\). Only the magnitude changes.

## 4. Verification and Consistency Checks

The unit-length condition is satisfied:

\[
\|e\|=1.
\]

The reconstruction condition is also satisfied:

\[
5e=(3,4)=v.
\]

These checks confirm that the vector has been normalized correctly and that its original magnitude can be recovered.

## 5. Final Answer

The length of the original vector is

\[
\boxed{\|v\|=5}.
\]

The unit vector in the same direction and orientation is

\[
\boxed{e=\left(\frac35,\frac45\right)}.
\]

It satisfies

\[
\boxed{\|e\|=1}
\]

and

\[
\boxed{v=5e=(3,4)}.
\]

Normalization changes the length but preserves the direction and orientation of a nonzero vector.
