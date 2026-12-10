### Exercise 10. Paraboloids

Compare

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2.
$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

#### Solution

1. **Elliptic (Circular) Paraboloid:** $z=x^2+y^2$
   - **Cross-section $x=0$ (in the $yz$-plane):** Setting $x=0$ yields $z=y^2$, which is an upward-opening parabola with vertex at $(0,0,0)$.
   - **Cross-section $y=0$ (in the $xz$-plane):** Setting $y=0$ yields $z=x^2$, which is an upward-opening parabola with vertex at $(0,0,0)$.
   - **Horizontal cross-sections $z=c$:** Setting $z=c$ yields $x^2+y^2=c$:
     - For $c<0$, there are no real solutions (the cross-section is empty).
     - For $c=0$, the cross-section consists of a single point at the origin $(0,0,0)$.
     - For $c>0$, the cross-section is a circle of radius $\sqrt{c}$ centered at $(0,0,c)$.
   - **Qualitative sketch:** A smooth bowl-shaped surface with vertex at $(0,0,0)$ lying entirely in the half-space $z \ge 0$, opening upward along the positive $z$-axis with circular horizontal cross-sections that widen as $z$ increases.

2. **Hyperbolic Paraboloid:** $z=x^2-y^2$
   - **Cross-section $x=0$ (in the $yz$-plane):** Setting $x=0$ yields $z=-y^2$, which is a downward-opening parabola with vertex at $(0,0,0)$.
   - **Cross-section $y=0$ (in the $xz$-plane):** Setting $y=0$ yields $z=x^2$, which is an upward-opening parabola with vertex at $(0,0,0)$.
   - **Horizontal cross-sections $z=c$:** Setting $z=c$ yields $x^2-y^2=c$:
     - For $c>0$, the cross-section is a hyperbola opening along the $x$-direction with vertices $(\pm\sqrt{c},0,c)$.
     - For $c=0$, the equation factors as $(x-y)(x+y)=0$, giving two intersecting lines $y=x$ and $y=-x$ in the plane $z=0$.
     - For $c<0$, rewriting as $y^2-x^2=-c>0$ shows that the cross-section is a hyperbola opening along the $y$-direction with vertices $(0,\pm\sqrt{-c},c)$.
   - **Qualitative sketch:** A saddle-shaped surface centered at the saddle point $(0,0,0)$ that curves upward along the $x$-axis and downward along the $y$-axis.

3. **Comparison:**
   - Both surfaces share the same upward-opening parabola $z=x^2$ in the $xz$-plane, but they differ in the sign of $y^2$.
   - For $z=x^2+y^2$, both vertical coordinate slices open upward and horizontal slices are closed circles for $z>0$, giving a bowl with a global minimum at $(0,0,0)$.
   - For $z=x^2-y^2$, the vertical slices open in opposite directions ($z=x^2$ upward, $z=-y^2$ downward) and horizontal slices are hyperbolas (except at $z=0$, where they degenerate into two lines), creating a saddle geometry.
