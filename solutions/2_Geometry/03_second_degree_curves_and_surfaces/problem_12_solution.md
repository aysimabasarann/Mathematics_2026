### Exercise 12. Recognizing a Surface from Cross-Sections

A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

#### Solution

A simple equation for this surface is the circular paraboloid

$$
z = x^2 + y^2.
$$

(More generally, any surface of the form $z = k(x^2+y^2)$ with $k>0$ satisfies the same conditions.)

**Justification of each property:**

1. **Cross-section at $z=0$ is a point:**
   - Substituting $z=0$ gives $x^2+y^2=0$. Since $x^2 \ge 0$ and $y^2 \ge 0$ for all real $x,y$, the only real solution is $x=0$ and $y=0$. Hence the cross-section is the single point $(0,0,0)$.

2. **Horizontal cross-sections $z=\mathrm{const}$ for $z>0$ are circles with increasing radius:**
   - Setting $z=c$ with $c>0$ gives

$$
x^2+y^2 = c,
$$

   - which is a circle centered on the $Oz$ axis at $(0,0,c)$ with radius $r(c)=\sqrt{c}$. Because $\sqrt{c}$ is strictly increasing for $c>0$, the radius grows as $z=c$ increases (and for $z<0$ the cross-section is empty).

3. **Vertical cross-sections through the $Oz$ axis are parabolas:**
   - Any vertical plane containing the $Oz$ axis is given by $x = r\cos\theta$, $y = r\sin\theta$ for a fixed angle $\theta$ and signed radial coordinate $r \in \mathbb{R}$ (in particular, $y=0$ gives $z=x^2$ and $x=0$ gives $z=y^2$).
   - Substituting into $z=x^2+y^2$ gives

$$
z = r^2(\cos^2\theta + \sin^2\theta) = r^2,
$$

   - which is an upward-opening parabola with vertex at the origin $(0,0,0)$ in every vertical plane through the $Oz$ axis.
