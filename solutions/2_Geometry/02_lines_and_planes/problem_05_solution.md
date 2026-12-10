### Exercise 5. Relative Position of Two Lines

Analyze the position of

$$
L_1:(x,y,z)=(1,1,0)+t(1,2,1),
$$

$$
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
$$

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

#### Solution

Let $P_1=(1,1,0)$ with direction vector $v_1=(1,2,1)$, and let $P_2=(2,0,1)$ with direction vector $v_2=(0,1,-1)$.

First, check whether $L_1$ and $L_2$ are parallel. The direction vectors $v_1=(1,2,1)$ and $v_2=(0,1,-1)$ are not scalar multiples of each other because the first component of $v_2$ is $0$ whereas the first component of $v_1$ is $1$. Therefore, $L_1$ and $L_2$ are not parallel.

Next, check whether $L_1$ and $L_2$ intersect by equating their coordinates:

$$
\begin{cases}
1+t=2, \\
1+2t=s, \\
t=1-s.
\end{cases}
$$

From the first equation, $t=1$. Substituting $t=1$ into the second equation gives $s=1+2(1)=3$. Substituting $t=1$ and $s=3$ into the third equation gives $1=1-3=-2$, which is a contradiction. Thus, the system has no solution and the lines do not intersect.

Because $L_1$ and $L_2$ are neither parallel nor intersecting in $\mathbb{R}^3$, they are skew lines. Let $P_1P_2=(2-1,0-1,1-0)=(1,-1,1)$. Computing the scalar triple product gives

$$
\det
\begin{pmatrix}
1 & -1 & 1 \\
1 & 2 & 1 \\
0 & 1 & -1 \\
\end{pmatrix}
= 1(-2-1) - (-1)(-1-0) + 1(1-0) = -3 - 1 + 1 = -3 \neq 0.
$$

Since this determinant is nonzero, the vectors $v_1$, $v_2$, and $P_1P_2$ are linearly independent, confirming that $L_1$ and $L_2$ are skew.
