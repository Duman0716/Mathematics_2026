# Exercise 15. Comparing Directions Using the Cosine of the Angle

## 1. Problem Statement

Given

\[
a=(1,2,1),\qquad
b=(2,4,2),\qquad
c=(2,0,3),
\]

for each pair of vectors, compute

\[
\frac{u\cdot v}{\|u\|\|v\|}.
\]

Order the pairs by increasing angle between the vectors.

Explain why the value for \(a\) and \(b\) is \(1\), even though the vectors have different lengths.

## 2. Theoretical Background

The cosine of the angle between two nonzero vectors is given by

\[
\cos\theta=\frac{u\cdot v}{\|u\|\|v\|}.
\]

This expression measures the relationship between the directions of the vectors, independently of their lengths.

The cosine function decreases as the angle increases from \(0\) to \(\pi\). Therefore:

- A larger cosine corresponds to a smaller angle.
- A smaller cosine corresponds to a larger angle.
- A cosine of \(1\) corresponds to an angle of \(0^\circ\).
- A cosine of \(0\) corresponds to an angle of \(90^\circ\).

If two nonzero vectors point in exactly the same direction, one is a positive scalar multiple of the other. Their angle is zero, so the cosine of the angle is \(1\), even if their magnitudes differ.

## 3. Detailed Step-by-Step Solution

There are three distinct pairs:

\[
(a,b),\qquad(a,c),\qquad(b,c).
\]

**Step 1: Calculate the lengths of the vectors.**

For \(a=(1,2,1)\),

\[
\begin{aligned}
\|a\|
&=\sqrt{1^2+2^2+1^2}\\
&=\sqrt{1+4+1}\\
&=\sqrt6.
\end{aligned}
\]

For \(b=(2,4,2)\),

\[
\begin{aligned}
\|b\|
&=\sqrt{2^2+4^2+2^2}\\
&=\sqrt{4+16+4}\\
&=\sqrt{24}\\
&=2\sqrt6.
\end{aligned}
\]

For \(c=(2,0,3)\),

\[
\begin{aligned}
\|c\|
&=\sqrt{2^2+0^2+3^2}\\
&=\sqrt{4+9}\\
&=\sqrt{13}.
\end{aligned}
\]

**Step 2: Calculate the cosine for the pair \((a,b)\).**

First, calculate the dot product:

\[
\begin{aligned}
a\cdot b
&=(1)(2)+(2)(4)+(1)(2)\\
&=2+8+2\\
&=12.
\end{aligned}
\]

Now substitute into the cosine formula:

\[
\begin{aligned}
\cos\theta_{ab}
&=\frac{a\cdot b}{\|a\|\|b\|}\\
&=\frac{12}{\sqrt6\cdot2\sqrt6}\\
&=\frac{12}{12}\\
&=1.
\end{aligned}
\]

Therefore,

\[
\theta_{ab}=\arccos(1)=0^\circ.
\]

**Step 3: Calculate the cosine for the pair \((a,c)\).**

First, calculate the dot product:

\[
\begin{aligned}
a\cdot c
&=(1)(2)+(2)(0)+(1)(3)\\
&=2+0+3\\
&=5.
\end{aligned}
\]

Then,

\[
\begin{aligned}
\cos\theta_{ac}
&=\frac{a\cdot c}{\|a\|\|c\|}\\
&=\frac{5}{\sqrt6\sqrt{13}}\\
&=\frac{5}{\sqrt{78}}.
\end{aligned}
\]

Thus,

\[
\theta_{ac}=\arccos\left(\frac{5}{\sqrt{78}}\right).
\]

**Step 4: Calculate the cosine for the pair \((b,c)\).**

First, calculate the dot product:

\[
\begin{aligned}
b\cdot c
&=(2)(2)+(4)(0)+(2)(3)\\
&=4+0+6\\
&=10.
\end{aligned}
\]

Then,

\[
\begin{aligned}
\cos\theta_{bc}
&=\frac{b\cdot c}{\|b\|\|c\|}\\
&=\frac{10}{2\sqrt6\sqrt{13}}\\
&=\frac{10}{2\sqrt{78}}\\
&=\frac{5}{\sqrt{78}}.
\end{aligned}
\]

Therefore,

\[
\theta_{bc}=\arccos\left(\frac{5}{\sqrt{78}}\right).
\]

**Step 5: Compare the angles.**

The cosine values are

\[
\cos\theta_{ab}=1,
\]

\[
\cos\theta_{ac}=\frac{5}{\sqrt{78}},
\]

\[
\cos\theta_{bc}=\frac{5}{\sqrt{78}}.
\]

Since

\[
\frac{5}{\sqrt{78}}<1,
\]

the angle for \((a,b)\) is smaller than the other two angles.

The other two cosine values are equal, so their angles are equal.

The increasing order is therefore

\[
\theta_{ab}<\theta_{ac}=\theta_{bc}.
\]

**Step 6: Explain why the cosine for \(a\) and \(b\) is \(1\).**

Observe that

\[
b=(2,4,2)=2(1,2,1)=2a.
\]

The vector \(b\) is a positive scalar multiple of \(a\). This changes the length but not the direction or orientation.

Consequently, the angle between them is \(0^\circ\), and

\[
\cos0^\circ=1.
\]

Different magnitudes do not imply different directions.

## 4. Verification and Consistency Checks

The relationship between \(a\) and \(b\) can be checked directly:

\[
b=2a.
\]

Their lengths satisfy

\[
\|b\|=2\|a\|=2\sqrt6,
\]

which agrees with the direct norm calculation.

For the other two pairs, both cosine values are

\[
\frac{5}{\sqrt{78}}.
\]

This number is positive and less than \(1\), so both corresponding angles are acute and equal.

The approximate value is

\[
\frac{5}{\sqrt{78}}\approx0.5661,
\]

which gives an angle of approximately

\[
55.5^\circ.
\]

Thus, the angle ordering is approximately

\[
0^\circ<55.5^\circ=55.5^\circ.
\]

## 5. Final Answer

The three cosine values are

\[
\boxed{\cos\theta_{ab}=1}
\]

\[
\boxed{\cos\theta_{ac}=\frac{5}{\sqrt{78}}}
\]

\[
\boxed{\cos\theta_{bc}=\frac{5}{\sqrt{78}}}.
\]

The pairs ordered by increasing angle are

\[
\boxed{(a,b)<(a,c)=(b,c)}.
\]

The angle between \(a\) and \(b\) is \(0^\circ\), because \(b=2a\). Their lengths differ, but their directions and orientations are identical.
