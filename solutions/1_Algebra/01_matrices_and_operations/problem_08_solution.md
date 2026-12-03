# Exercise 8 — Row Operations and Their Reversibility

## 1. Problem Statement

Starting with

$$
A=\begin{pmatrix}
1&2&-1\\
2&4&1\\
-1&1&3
\end{pmatrix},
$$

perform the following row operations in order:

1. \(R_2\leftarrow R_2-2R_1\)
2. \(R_3\leftarrow R_3+R_1\)
3. Interchange \(R_2\) and \(R_3\).

Show the matrix after each operation, identify the inverse operation for each step, and give the complete sequence of inverse operations needed to recover the original matrix.

## 2. Theoretical Background and Concepts

An elementary row operation changes one or more rows according to a reversible rule.

- Adding a multiple of one row to another is reversed by subtracting the same multiple.
- Interchanging two rows is reversed by performing the same interchange again.

To reverse a sequence of row operations, the inverse operations must be applied in **reverse order**.

## 3. Detailed Step-by-Step Solution

### Step 1: \(R_2\leftarrow R_2-2R_1\)

The new second row is

$$
(2,4,1)-2(1,2,-1)=(0,0,3).
$$

Thus,

$$
A_1=
\begin{pmatrix}
1&2&-1\\
0&0&3\\
-1&1&3
\end{pmatrix}.
$$

**Inverse operation:** \(R_2\leftarrow R_2+2R_1\).

### Step 2: \(R_3\leftarrow R_3+R_1\)

The new third row is

$$
(-1,1,3)+(1,2,-1)=(0,3,2).
$$

Thus,

$$
A_2=
\begin{pmatrix}
1&2&-1\\
0&0&3\\
0&3&2
\end{pmatrix}.
$$

**Inverse operation:** \(R_3\leftarrow R_3-R_1\).

### Step 3: Interchange \(R_2\) and \(R_3\)

Swapping the second and third rows gives

$$
A_3=
\boxed{
\begin{pmatrix}
1&2&-1\\
0&3&2\\
0&0&3
\end{pmatrix}
}.
$$

**Inverse operation:** Interchange \(R_2\) and \(R_3\) again.

## 4. Verification and Consistency Checks

Each operation changes only the specified row or row positions.

For Step 1, applying the inverse operation restores the original second row:

$$
(R_2-2R_1)+2R_1=R_2.
$$

For Step 2, the same cancellation principle applies:

$$
(R_3+R_1)-R_1=R_3.
$$

For Step 3, swapping the same two rows twice restores their original positions.

Therefore, all three elementary row operations are reversible.

## 5. Reverse the Full Sequence

Starting from \(A_3\), undo the operations in reverse order:

1. First, interchange \(R_2\) and \(R_3\) again.
2. Then apply \(R_3\leftarrow R_3-R_1\).
3. Finally, apply \(R_2\leftarrow R_2+2R_1\).

The complete inverse sequence is

$$
R_2\leftrightarrow R_3,\qquad
R_3\leftarrow R_3-R_1,\qquad
R_2\leftarrow R_2+2R_1.
$$

Applying these operations in this order recovers the original matrix \(A\).

## 6. Final Answer

The matrices obtained after the three row operations are

$$
A_1=
\begin{pmatrix}
1&2&-1\\
0&0&3\\
-1&1&3
\end{pmatrix},
$$

$$
A_2=
\begin{pmatrix}
1&2&-1\\
0&0&3\\
0&3&2
\end{pmatrix},
$$

and

$$
A_3=
\begin{pmatrix}
1&2&-1\\
0&3&2\\
0&0&3
\end{pmatrix}.
$$

The inverse operations are, respectively,

- \(R_2\leftarrow R_2+2R_1\)
- \(R_3\leftarrow R_3-R_1\)
- Interchange \(R_2\) and \(R_3\) again.

**Conclusion:** Every elementary row operation is reversible. To reverse a sequence of operations, apply the corresponding inverse operations in reverse order.
