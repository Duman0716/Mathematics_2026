# Exercise 5. Relative Position of Two Lines

## 1. Problem Statement

Analyze the relative position of the lines

\[
L_1:(x,y,z)=(1,1,0)+t(1,2,1)
\]

and

\[
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
\]

If they intersect, give the intersection point. If they do not intersect, determine whether they are parallel or skew. Justify the classification.

## 2. Theoretical Background

Two lines in three-dimensional space can have three different relationships:

- They intersect at one point.
- They are parallel and distinct.
- They are skew: they are neither parallel nor intersecting.

Two direction vectors determine whether the lines are parallel. If one is a scalar multiple of the other, the lines are parallel.

If their direction vectors are not parallel, we can test for intersection by equating their coordinate expressions and checking whether a common pair of parameter values exists.

If the direction vectors are not parallel and no common point exists, the lines are skew.

## 3. Detailed Step-by-Step Solution

**Step 1: Identify the direction vectors.**

For the first line,

\[
v_1=(1,2,1).
\]

For the second line,

\[
v_2=(0,1,-1).
\]

These vectors are not scalar multiples because their first components differ: \(v_1\) has first component \(1\), while \(v_2\) has first component \(0\).

Therefore, the lines are not parallel.

**Step 2: Write the coordinate equations.**

For \(L_1\),

\[
\begin{cases}
x=1+t,\\
y=1+2t,\\
z=t.
\end{cases}
\]

For \(L_2\),

\[
\begin{cases}
x=2,\\
y=s,\\
z=1-s.
\end{cases}
\]

**Step 3: Test whether the lines intersect.**

If the lines intersect, their coordinates must be equal.

From the \(x\)-coordinates,

\[
1+t=2
\quad\Longrightarrow\quad t=1.
\]

From the \(y\)-coordinates,

\[
1+2t=s.
\]

Substitute \(t=1\):

\[
s=1+2=3.
\]

Now check the \(z\)-coordinates.

For \(L_1\),

\[
z=t=1.
\]

For \(L_2\),

\[
z=1-s=1-3=-2.
\]

Since

\[
1\ne-2,
\]

the coordinates cannot all agree. There is no intersection point.

**Step 4: Classify the lines.**

The direction vectors are not parallel, and the lines do not intersect.

Therefore, the lines are skew.

## 4. Verification and Consistency Checks

The candidate parameter values forced by the first two coordinate equations are

\[
t=1,\qquad s=3.
\]

Substituting these into the complete line equations gives

\[
L_1=(2,3,1)
\]

and

\[
L_2=(2,3,-2).
\]

These are different points, confirming that the lines do not intersect.

The direction vectors are not scalar multiples, confirming that the lines are not parallel.

Both conditions are necessary for the classification as skew lines.

## 5. Final Answer

The direction vectors are

\[
\boxed{v_1=(1,2,1),\qquad v_2=(0,1,-1)}.
\]

They are not parallel, and the coordinate equations have no common solution.

Therefore,

\[
\boxed{L_1\text{ and }L_2\text{ are skew lines}.}
\]

There is no intersection point.
