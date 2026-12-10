### Exercise 9. Ellipsoid and Its Cross-Sections

Consider

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
$$

Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $|c|<4$.

#### Solution

Comparing the given equation with the canonical form of an ellipsoid

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c_0^2}=1
$$

gives $a^2=9$, $b^2=4$, and $c_0^2=16$.

1. **Semiaxis lengths:**
   - Along the $x$-axis: $a = \sqrt{9} = 3$.
   - Along the $y$-axis: $b = \sqrt{4} = 2$.
   - Along the $z$-axis: $c_0 = \sqrt{16} = 4$.

2. **Cross-section at $z=0$:**
   - Setting $z=0$ in the ellipsoid equation gives

$$
\frac{x^2}{9}+\frac{y^2}{4}=1.
$$

   - In the $xy$-plane ($z=0$), this is an ellipse centered at $(0,0,0)$ with semimajor axis $a=3$ along the $x$-axis and semiminor axis $b=2$ along the $y$-axis.

3. **Behavior of the cross-sections $z=c$ for $|c|<4$:**
   - Substituting $z=c$ into the equation gives

$$
\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c^2}{16}.
$$

   - For $|c|<4$, the right-hand side $k(c) = 1 - \frac{c^2}{16}$ is strictly positive ($0 < k(c) \le 1$). Dividing through by $k(c)$ puts the horizontal cross-section in canonical form:

$$
\frac{x^2}{9\left(1-\frac{c^2}{16}\right)} + \frac{y^2}{4\left(1-\frac{c^2}{16}\right)} = 1.
$$

   - For every $c \in (-4,4)$, the cross-section in the plane $z=c$ is an ellipse centered at $(0,0,c)$ with semiaxes

$$
a(c) = 3\sqrt{1-\frac{c^2}{16}}, \qquad b(c) = 2\sqrt{1-\frac{c^2}{16}}.
$$

   - The cross-section is largest at the equator $c=0$ (where $a(0)=3$ and $b(0)=2$). As $|c|$ increases toward $4$, both semiaxes shrink continuously while preserving the same aspect ratio $\frac{a(c)}{b(c)} = \frac{3}{2}$, degenerating to the single apex points $(0,0,4)$ and $(0,0,-4)$ at $|c|=4$ (and becoming empty for $|c|>4$).
