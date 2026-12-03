# Exercise 15. Complete Classification of a Line Relative to a Plane

## 1. Problem Statement

Let a line and a plane be described by

\[
L:p+tv,
\]

and

\[
\Pi:n\cdot x=d.
\]

State the conditions distinguishing the following cases:

1. The line intersects the plane at exactly one point.
2. The line is parallel to the plane and has no common points with it.
3. The line is entirely contained in the plane.

Illustrate each case with a simple numerical example.

## 2. Theoretical Background

A line in three-dimensional space has the parametric form

\[
x=p+tv,
\]

where:

- \(p\) is a point on the line.
- \(v\) is its direction vector.
- \(t\in\mathbb R\) is a parameter.

A plane has the equation

\[
n\cdot x=d,
\]

where \(n\) is its nonzero normal vector.

To determine the relative position, substitute the line into the plane equation:

\[
n\cdot(p+tv)=d.
\]

Using the distributive property of the dot product,

\[
n\cdot p+t(n\cdot v)=d.
\]

Rearranging gives

\[
\boxed{t(n\cdot v)=d-n\cdot p}.
\]

This single equation determines all three possible cases.

Define

\[
\alpha=n\cdot v
\]

and

\[
\beta=n\cdot p-d.
\]

The substituted equation becomes

\[
\boxed{\alpha t+\beta=0}.
\]

The values of \(\alpha\) and \(\beta\) determine the relationship between the line and the plane.

## 3. Detailed Step-by-Step Solution

**Case 1: Exactly one intersection point**

If

\[
n\cdot v\ne0,
\]

then \(\alpha\ne0\). The equation

\[
\alpha t+\beta=0
\]

has exactly one solution:

\[
t=-\frac{\beta}{\alpha}
=\frac{d-n\cdot p}{n\cdot v}.
\]

Therefore, the line intersects the plane at exactly one point.

*Example:*

Choose the plane

\[
z=0
\]

and the line

\[
L:(x,y,z)=(0,0,1)+t(1,0,-1).
\]

The normal vector is

\[
n=(0,0,1),
\]

and the line direction is

\[
v=(1,0,-1).
\]

Calculate

\[
n\cdot v=(0,0,1)\cdot(1,0,-1)=-1.
\]

Since the result is nonzero, there is exactly one intersection.

The line has coordinates

\[
x=t,\qquad y=0,\qquad z=1-t.
\]

Set \(z=0\):

\[
1-t=0
\quad\Longrightarrow\quad t=1.
\]

The intersection point is

\[
\boxed{(1,0,0)}.
\]

**Case 2: Parallel with no common points**

If

\[
n\cdot v=0
\]

but

\[
n\cdot p\ne d,
\]

then \(\alpha=0\) and \(\beta\ne0\).

The substituted equation becomes

\[
\beta=0,
\]

which is impossible because \(\beta\ne0\).

Therefore, the line is parallel to the plane but does not lie in it.

*Example:*

Choose the plane

\[
z=0
\]

and the line

\[
L:(x,y,z)=(0,0,1)+t(1,0,0).
\]

The normal vector and direction vector are

\[
n=(0,0,1),\qquad v=(1,0,0).
\]

Their dot product is

\[
n\cdot v=0.
\]

Thus, the line direction is parallel to the plane.

However, the starting point is

\[
p=(0,0,1),
\]

and

\[
n\cdot p=(0,0,1)\cdot(0,0,1)=1\ne0=d.
\]

The line is therefore parallel to the plane without intersecting it.

Indeed, every point on the line has \(z=1\), while the plane requires \(z=0\).

**Case 3: The line is contained in the plane**

If

\[
n\cdot v=0
\]

and

\[
n\cdot p=d,
\]

then \(\alpha=0\) and \(\beta=0\).

The substituted equation becomes

\[
0=0,
\]

which is true for every value of \(t\).

Therefore, every point on the line belongs to the plane.

*Example:*

Choose the plane

\[
z=0
\]

and the line

\[
L:(x,y,z)=(0,0,0)+t(1,1,0).
\]

The normal vector is

\[
n=(0,0,1).
\]

The direction vector is

\[
v=(1,1,0).
\]

Calculate

\[
n\cdot v=0.
\]

Also, for the starting point \(p=(0,0,0)\),

\[
n\cdot p=0=d.
\]

Both conditions hold.

The line has coordinates

\[
x=t,\qquad y=t,\qquad z=0.
\]

Every point satisfies the plane equation \(z=0\). Therefore, the line is entirely contained in the plane.

## 4. Verification and Consistency Checks

The three cases can be summarized by substituting the line into the plane equation:

\[
n\cdot(p+tv)=d.
\]

| Condition | Result |
|---|---|
| \(n\cdot v\ne0\) | Exactly one intersection point |
| \(n\cdot v=0\) and \(n\cdot p\ne d\) | Parallel, no common points |
| \(n\cdot v=0\) and \(n\cdot p=d\) | Line contained in the plane |

The examples satisfy these conditions:

- **Intersection example:** \(n\cdot v=-1\ne0\).
- **Parallel example:** \(n\cdot v=0\), but \(n\cdot p=1\ne0\).
- **Contained example:** \(n\cdot v=0\) and \(n\cdot p=0=d\).

These conditions are mutually exclusive and cover all possibilities for a nonzero normal vector and a valid line.

## 5. Final Answer

For the line

\[
L:p+tv
\]

and the plane

\[
\Pi:n\cdot x=d,
\]

the complete classification is:

**One intersection point:**

\[
\boxed{n\cdot v\ne0}.
\]

The unique parameter is

\[
\boxed{t=\frac{d-n\cdot p}{n\cdot v}}.
\]

**Parallel with no common points:**

\[
\boxed{n\cdot v=0,\qquad n\cdot p\ne d}.
\]

**The line is contained in the plane:**

\[
\boxed{n\cdot v=0,\qquad n\cdot p=d}.
\]

The classification follows directly from substituting the parametric line into the plane equation. The dot product with the normal vector determines the line's direction relative to the plane, while the starting point determines whether a parallel line is outside or inside the plane.
