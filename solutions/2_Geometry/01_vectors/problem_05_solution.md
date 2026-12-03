# Exercise 5. Angle Between Vectors

## 1. Problem Statement

Given

\[
u=(1,1,0),\qquad v=(1,0,1),
\]

perform the following tasks:

1. Use the sign of \(u\cdot v\) to predict the type of angle.
2. Compute the angle between the vectors.
3. Compare the result with the prediction.

## 2. Theoretical Background

The dot product is related to the angle \(\theta\) between two nonzero vectors by

\[
u\cdot v=\|u\|\|v\|\cos\theta.
\]

Rearranging gives

\[
\cos\theta=
\frac{u\cdot v}{\|u\|\|v\|}.
\]

The sign of the dot product provides an initial geometric prediction:

- If \(u\cdot v>0\), the angle is acute.
- If \(u\cdot v=0\), the angle is \(90^\circ\).
- If \(u\cdot v<0\), the angle is obtuse.

The exact angle can then be found by applying the inverse cosine function.

## 3. Detailed Step-by-Step Solution

**Step 1: Calculate the dot product.**

\[
\begin{aligned}
u\cdot v
&=(1)(1)+(1)(0)+(0)(1)\\
&=1+0+0\\
&=1.
\end{aligned}
\]

Since \(1>0\), the angle must be acute.

**Step 2: Calculate the lengths of both vectors.**

For \(u=(1,1,0)\),

\[
\begin{aligned}
\|u\|
&=\sqrt{1^2+1^2+0^2}\\
&=\sqrt2.
\end{aligned}
\]

For \(v=(1,0,1)\),

\[
\begin{aligned}
\|v\|
&=\sqrt{1^2+0^2+1^2}\\
&=\sqrt2.
\end{aligned}
\]

**Step 3: Calculate the cosine of the angle.**

Use the dot-product formula:

\[
\cos\theta=
\frac{u\cdot v}{\|u\|\|v\|}.
\]

Substitute the calculated values:

\[
\begin{aligned}
\cos\theta
&=\frac{1}{\sqrt2\cdot\sqrt2}\\
&=\frac12.
\end{aligned}
\]

**Step 4: Calculate the angle.**

Apply the inverse cosine:

\[
\theta=\arccos\left(\frac12\right).
\]

Therefore,

\[
\theta=60^\circ=\frac{\pi}{3}.
\]

## 4. Verification and Consistency Checks

The dot product is positive:

\[
u\cdot v=1>0.
\]

The calculated angle is

\[
60^\circ,
\]

which is between \(0^\circ\) and \(90^\circ\). Therefore, it is acute, exactly as predicted.

We can also verify the cosine value:

\[
\cos60^\circ=\frac12.
\]

This agrees with the value obtained from the dot-product formula.

## 5. Final Answer

\[
\boxed{u\cdot v=1}
\]

The positive dot product predicts an acute angle.

The exact angle is

\[
\boxed{\theta=60^\circ=\frac{\pi}{3}}.
\]

The calculation agrees with the initial geometric prediction.
