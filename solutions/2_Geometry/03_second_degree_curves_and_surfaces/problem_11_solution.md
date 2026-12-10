### Exercise 11. Two Similar Surfaces

Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

#### Solution

1. **First surface:** $x^2+y^2-z^2=1$ (Hyperboloid of one sheet)
   - Setting $z=c$ gives the horizontal cross-section equation

$$
x^2+y^2 = 1+c^2.
$$

   - Because $1+c^2 \ge 1 > 0$ for every real number $c \in \mathbb{R}$, a circular cross-section exists at **every height** $z=c$, with radius $r(c)=\sqrt{1+c^2}$:
     - At $c=0$: $x^2+y^2=1$, a circle of radius $r(0)=1$ (the narrowest waist).
     - At $c=\pm 1$: $x^2+y^2=2$, a circle of radius $r(\pm 1)=\sqrt{2}$.
     - At $c=\pm 2$: $x^2+y^2=5$, a circle of radius $r(\pm 2)=\sqrt{5}$.
   - **Qualitative description and sketch:** A single connected, infinite hourglass-like tube symmetric around the $z$-axis. It is narrowest at $z=0$ (radius $1$) and flares outward symmetrically in both the $+z$ and $-z$ directions.

2. **Second surface:** $x^2+y^2-z^2=-1$ (Hyperboloid of two sheets)
   - Setting $z=c$ gives the horizontal cross-section equation

$$
x^2+y^2 = c^2-1.
$$

   - A real solution exists if and only if $c^2-1 \ge 0$, i.e., $|c| \ge 1$:
     - At $c=0$ (and for all $|c|<1$, such as $c=\pm\frac{1}{2}$): $x^2+y^2 = c^2-1 < 0$, so **no cross-section exists** (there is a gap between $z=-1$ and $z=1$).
     - At $c=\pm 1$: $x^2+y^2=0$, so the cross-section degenerates to a single vertex point: $(0,0,1)$ and $(0,0,-1)$.
     - At $c=\pm 2$: $x^2+y^2=3$, a circle of radius $r(\pm 2)=\sqrt{3}$.
     - At $c=\pm 3$: $x^2+y^2=8$, a circle of radius $r(\pm 3)=\sqrt{8}=2\sqrt{2}$.
   - **Qualitative description and sketch:** Two separate bowl-shaped sheets symmetric around the $z$-axis with no points in the strip $-1 < z < 1$. The upper sheet starts at the vertex $(0,0,1)$ and opens upward for $z \ge 1$; the lower sheet starts at the vertex $(0,0,-1)$ and opens downward for $z \le -1$.

3. **Key comparison:**
   - Changing the right-hand side from $+1$ to $-1$ changes the topology of the surface from **one connected sheet** (present at all heights $z$, minimal radius $1$ at $z=0$) to **two disconnected sheets** separated by an empty gap $-1 < z < 1$ (starting from point vertices at $z=\pm 1$).
