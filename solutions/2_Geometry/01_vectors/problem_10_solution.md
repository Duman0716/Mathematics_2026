# Exercise 10. Triangle Area from Vectors

## 1. Problem Statement

The points

\[
A=(0,0,0),\qquad B=(2,1,0),\qquad C=(1,3,2)
\]

form a triangle.

1. Construct \(\overrightarrow{AB}\) and \(\overrightarrow{AC}\).
2. Compute the area of the parallelogram formed by these vectors using the cross product.
3. Find the area of the triangle.
4. Explain the factor \(\frac12\).

## 2. Theoretical Background

The area of the parallelogram formed by two vectors \(u\) and \(v\) in \(\mathbb R^3\) is the magnitude of their cross product:

\[
A_{\text{parallelogram}}=\|u\times v\|.
\]

For a vector \(n=(x,y,z)\), its length is

\[
\|n\|=\sqrt{x^2+y^2+z^2}.
\]

A diagonal divides a parallelogram into two triangles of equal area. Therefore, the area of the triangle formed by the two vectors is half the parallelogram's area:

\[
A_{\text{triangle}}=\frac12\|u\times v\|.
\]

## 3. Detailed Step-by-Step Solution

**Step 1: Construct \(\overrightarrow{AB}\).**

Subtract the coordinates of \(A\) from those of \(B\):

\[
\begin{aligned}
\overrightarrow{AB}
&=B-A\\
&=(2,1,0)-(0,0,0)\\
&=(2,1,0).
\end{aligned}
\]

**Step 2: Construct \(\overrightarrow{AC}\).**

Similarly,

\[
\begin{aligned}
\overrightarrow{AC}
&=C-A\\
&=(1,3,2)-(0,0,0)\\
&=(1,3,2).
\end{aligned}
\]

**Step 3: Calculate the cross product.**

Let

\[
u=\overrightarrow{AB}=(2,1,0),
\]

\[
v=\overrightarrow{AC}=(1,3,2).
\]

Using the cross-product formula,

\[
u\times v=
\left(
1\cdot2-0\cdot3,\,
0\cdot1-2\cdot2,\,
2\cdot3-1\cdot1
\right).
\]

Simplifying each component gives

\[
u\times v=(2,-4,5).
\]

**Step 4: Calculate the parallelogram area.**

The area is the length of the cross product:

\[
\begin{aligned}
\|u\times v\|
&=\sqrt{2^2+(-4)^2+5^2}\\
&=\sqrt{4+16+25}\\
&=\sqrt{45}\\
&=3\sqrt5.
\end{aligned}
\]

Thus, the parallelogram area is \(3\sqrt5\).

**Step 5: Calculate the triangle area.**

The triangle occupies half of the parallelogram:

\[
\begin{aligned}
A_{\text{triangle}}
&=\frac12\|u\times v\|\\
&=\frac12(3\sqrt5)\\
&=\frac{3\sqrt5}{2}.
\end{aligned}
\]

**Step 6: Explain the factor \(\frac12\).**

The two vectors form adjacent sides of a parallelogram. Its diagonal divides it into two congruent triangles.

The triangle with vertices \(A,B,C\) is one of those two equal parts. That is why its area is exactly half the parallelogram area.

## 4. Verification and Consistency Checks

The cross product is

\[
u\times v=(2,-4,5).
\]

Its squared length is

\[
2^2+(-4)^2+5^2=4+16+25=45.
\]

Therefore, its length is indeed

\[
\sqrt{45}=3\sqrt5.
\]

Since the triangle is one half of the parallelogram, the result must be half of \(3\sqrt5\), which is exactly \(\frac{3\sqrt5}{2}\).

## 5. Final Answer

The two vectors are

\[
\boxed{\overrightarrow{AB}=(2,1,0)}
\]

and

\[
\boxed{\overrightarrow{AC}=(1,3,2)}.
\]

Their cross product is

\[
\boxed{\overrightarrow{AB}\times\overrightarrow{AC}=(2,-4,5)}.
\]

The parallelogram area is

\[
\boxed{3\sqrt5}.
\]

The triangle area is

\[
\boxed{\frac{3\sqrt5}{2}}.
\]

The factor \(\frac12\) appears because a diagonal divides a parallelogram into two equal-area triangles.
