# Exercise 1. Line Through Two Points

## 1. Problem Statement

Find the equation of the line through

\[
A=(1,2),\qquad B=(4,-1)
\]

in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation.

## 2. Theoretical Background

A line in the plane can be described using a point and a direction vector:

\[
(x,y)=A+t\,v,\qquad t\in\mathbb R.
\]

If two points \(A\) and \(B\) are given, a direction vector is

\[
v=B-A.
\]

A general equation of a line is

\[
ax+by+c=0.
\]

The vector \(n=(a,b)\) is a normal vector because it is perpendicular to every direction vector of the line.

## 3. Detailed Step-by-Step Solution

**Step 1: Find a direction vector.**

Subtract the coordinates of \(A\) from \(B\):

\[
\begin{aligned}
v&=B-A\\
&=(4,-1)-(1,2)\\
&=(3,-3).
\end{aligned}
\]

We can use \(v=(3,-3)\), or its simpler scalar multiple \((1,-1)\).

**Step 2: Write the parametric equation.**

Using point \(A=(1,2)\) and direction vector \((1,-1)\),

\[
(x,y)=(1,2)+t(1,-1).
\]

Therefore,

\[
\boxed{
\begin{cases}
x=1+t,\\
y=2-t.
\end{cases}}
\]

**Step 3: Convert to general form.**

From the parametric equations,

\[
t=x-1
\]

and

\[
t=2-y.
\]

Equating these expressions gives

\[
x-1=2-y.
\]

Rearrange:

\[
x+y-3=0.
\]

Thus, the general equation is

\[
\boxed{x+y-3=0}.
\]

**Step 4: Identify a normal vector.**

The coefficients of the general equation give a normal vector:

\[
n=(1,1).
\]

Check that it is perpendicular to the direction vector:

\[
\begin{aligned}
n\cdot v
&=(1,1)\cdot(1,-1)\\
&=1-1\\
&=0.
\end{aligned}
\]

Therefore, \(n=(1,1)\) is a valid normal vector.

## 4. Verification and Consistency Checks

Substitute \(A=(1,2)\) into the general equation:

\[
1+2-3=0.
\]

Substitute \(B=(4,-1)\):

\[
4-1-3=0.
\]

Both points satisfy the equation.

We can also verify the parametric form:

- For \(t=0\), we obtain \(A=(1,2)\).
- For \(t=3\), we obtain \(B=(4,-1)\).

The parametric and general forms therefore describe the same line.

## 5. Final Answer

A direction vector is

\[
\boxed{v=(1,-1)}.
\]

The parametric equation is

\[
\boxed{
\begin{cases}
x=1+t,\\
y=2-t.
\end{cases}}
\]

The general equation is

\[
\boxed{x+y-3=0}.
\]

An example of a normal vector is

\[
\boxed{n=(1,1)}.
\]

Both given points satisfy the general equation.
