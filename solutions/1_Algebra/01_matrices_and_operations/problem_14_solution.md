# Exercise 14 — Rotation Matrices

## 1. Problem Statement

For

$$
R(\theta)=
\begin{pmatrix}
\cos\theta & -\sin\theta\\
\sin\theta & \cos\theta
\end{pmatrix},
$$

compute $R(\alpha)R(\beta)$ and show, using angle-sum identities, that it equals $R(\alpha+\beta)$. Explain the geometric meaning of this result.

## 2. Theoretical Background and Concepts

A two-dimensional rotation through an angle $\theta$ is represented by the matrix $R(\theta)$.

The following trigonometric identities are used to simplify the matrix product:

$$
\cos(\alpha+\beta)
=
\cos\alpha\cos\beta-\sin\alpha\sin\beta,
$$

$$
\sin(\alpha+\beta)
=
\sin\alpha\cos\beta+\cos\alpha\sin\beta.
$$

## 3. Detailed Step-by-Step Solution

Multiply the matrices:

$$
\begin{aligned}
R(\alpha)R(\beta)
&=
\begin{pmatrix}
\cos\alpha & -\sin\alpha\\
\sin\alpha & \cos\alpha
\end{pmatrix}
\begin{pmatrix}
\cos\beta & -\sin\beta\\
\sin\beta & \cos\beta
\end{pmatrix}\\[6pt]
&=
\begin{pmatrix}
\cos\alpha\cos\beta-\sin\alpha\sin\beta
&
-\cos\alpha\sin\beta-\sin\alpha\cos\beta\\
\sin\alpha\cos\beta+\cos\alpha\sin\beta
&
-\sin\alpha\sin\beta+\cos\alpha\cos\beta
\end{pmatrix}.
\end{aligned}
$$

Using the angle-sum identities, we obtain

$$
\begin{aligned}
R(\alpha)R(\beta)
&=
\begin{pmatrix}
\cos(\alpha+\beta) & -\sin(\alpha+\beta)\\
\sin(\alpha+\beta) & \cos(\alpha+\beta)
\end{pmatrix}\\[6pt]
&=R(\alpha+\beta).
\end{aligned}
$$

## 4. Verification and Consistency Checks

The resulting matrix has exactly the standard form of a rotation matrix with angle $\alpha+\beta$.

For example, setting $\beta=0$ gives

$$
R(\alpha)R(0)
=
R(\alpha)I
=
R(\alpha),
$$

which is consistent with the fact that a rotation by zero degrees is the identity transformation.

## 5. Final Answer

$$
\boxed{R(\alpha)R(\beta)=R(\alpha+\beta)}
$$

Geometrically, applying a rotation by $\beta$ and then a rotation by $\alpha$ is equivalent to applying a single rotation by their sum, $\alpha+\beta$. Since matrix multiplication applies the rightmost transformation first, the rotation by $\beta$ occurs before the rotation by $\alpha$.
