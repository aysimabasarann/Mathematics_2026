### Exercise 14. Cone and Cylinder

Compare

$$
x^2+y^2=z^2
$$

and

$$
x^2+y^2=4.
$$

For each surface, describe the cross-sections $z=c$, $x=0$, and $y=0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

#### Solution

1. **Right Circular Cone:** $x^2+y^2=z^2$
   - **Horizontal cross-sections $z=c$:** Substituting $z=c$ yields

$$
x^2+y^2 = c^2.
$$

For $c=0$, the cross-section is the single vertex point $(0,0,0)$. For any $c \neq 0$, the cross-section is a circle centered at $(0,0,c)$ of radius $r(c)=\sqrt{c^2}=|c|$.

   - **Cross-section $x=0$ (in the $yz$-plane):** Setting $x=0$ gives $y^2=z^2$, which factors as $(y-z)(y+z)=0$. This produces two intersecting lines $z=y$ and $z=-y$ meeting at the origin.
   - **Cross-section $y=0$ (in the $xz$-plane):** Setting $y=0$ gives $x^2=z^2$, which produces two intersecting lines $z=x$ and $z=-x$ meeting at the origin.
   - **Sketch description:** A double-napped cone symmetric around the $z$-axis with apex at $(0,0,0)$, expanding linearly upward ($z>0$) and downward ($z<0$) with circular cross-sections whose radius equals $|z|$.

2. **Right Circular Cylinder:** $x^2+y^2=4$
   - **Horizontal cross-sections $z=c$:** Because $z$ does not appear in the equation, setting $z=c$ yields

$$
x^2+y^2 = 4
$$

for every $c \in \mathbb{R}$. Each horizontal slice is a circle centered at $(0,0,c)$ with constant radius $r(c)=\sqrt{4}=2$.

   - **Cross-section $x=0$ (in the $yz$-plane):** Setting $x=0$ gives $y^2=4$, i.e., $y=\pm 2$. This produces two parallel vertical lines $y=2$ and $y=-2$ parallel to the $z$-axis.
   - **Cross-section $y=0$ (in the $xz$-plane):** Setting $y=0$ gives $x^2=4$, i.e., $x=\pm 2$. This produces two parallel vertical lines $x=2$ and $x=-2$ parallel to the $z$-axis.
   - **Sketch description:** An infinite vertical tube of constant circular cross-section (radius $2$) centered along the $z$-axis, extending uniformly for all $z \in (-\infty,\infty)$.

3. **Why the cross-section radius behaves differently:**
   - In $x^2+y^2=z^2$, the variable $z$ appears explicitly on the right-hand side, coupling the distance $\sqrt{x^2+y^2}$ from the $z$-axis directly to the height $|z|$ via $\sqrt{x^2+y^2}=|z|$. As a result, moving away from $z=0$ scales the cross-section radius linearly with $|z|$.
   - In $x^2+y^2=4$, the variable $z$ is absent from the equation, imposing no restriction on $z$ and keeping the distance $\sqrt{x^2+y^2}=2$ from the $z$-axis fixed at every height $z=c$. Geometrically, translating any point $(x,y,0)$ on the base circle vertically to $(x,y,z)$ preserves $x^2+y^2=4$.
