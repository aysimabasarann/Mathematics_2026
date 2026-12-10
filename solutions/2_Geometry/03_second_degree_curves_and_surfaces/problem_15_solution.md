### Exercise 15. Recognition and Sketch Without a Given Name

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

#### Solution

**Part 1: First equation**

Group the $x$-terms and $y$-terms, move the constant term to the right-hand side, and factor out the leading coefficients:

$$
4(x^2-2x) + 9(y^2+4y) = -4.
$$

Complete the square inside each pair of parentheses by adding $\left(\frac{-2}{2}\right)^2 = 1$ inside the first and $\left(\frac{4}{2}\right)^2 = 4$ inside the second, adding $4(1) + 9(4) = 4 + 36 = 40$ to the right-hand side:

$$
4(x^2-2x+1) + 9(y^2+4y+4) = -4 + 4 + 36.
$$

Rewrite each trinomial as a square:

$$
4(x-1)^2 + 9(y+2)^2 = 36.
$$

Divide both sides by $36$ to obtain the canonical form

$$
\frac{(x-1)^2}{9} + \frac{(y+2)^2}{4} = 1.
$$

- **Curve type:** Shifted ellipse.
- **Center:** $(1,-2)$.
- **Semiaxis lengths:** $a = \sqrt{9} = 3$ (parallel to the $x$-axis) and $b = \sqrt{4} = 2$ (parallel to the $y$-axis).
- **Vertices and covertices:** Horizontal endpoints at $(1 \pm 3, -2)$, namely $(-2,-2)$ and $(4,-2)$; vertical endpoints at $(1, -2 \pm 2)$, namely $(1,-4)$ and $(1,0)$ (so the ellipse is tangent to the $x$-axis at $(1,0)$).
- **Sketch description:** A smooth closed oval centered at $(1,-2)$, elongated horizontally between $x=-2$ and $x=4$, touching the $x$-axis at $(1,0)$ and reaching down to $y=-4$ at $(1,-4)$.

---

**Part 2: Second equation**

Consider the equation

$$
4x^2+y^2=z^2.
$$

1. **Horizontal cross-sections $z=c$:**
   - Setting $z=c$ gives $4x^2+y^2=c^2$.
   - For $c=0$, the equation $4x^2+y^2=0$ has the unique real solution $(x,y,z)=(0,0,0)$, so the cross-section is a single point at the origin.
   - For $c \neq 0$, dividing both sides by $c^2$ yields the canonical ellipse equation

$$
\frac{x^2}{\left(\frac{|c|}{2}\right)^2} + \frac{y^2}{|c|^2} = 1.
$$

   - Thus every horizontal slice at height $z=c$ ($c \neq 0$) is an ellipse centered at $(0,0,c)$ with semiaxis $a(c)=\frac{|c|}{2}$ along the $x$-direction and semiaxis $b(c)=|c|$ along the $y$-direction. Because $b(c) = 2a(c)$, each cross-section is stretched twice as much along the $y$-axis as along the $x$-axis, and its size scales linearly with $|c|$.

2. **Cross-section by the plane $x=0$ (in the $yz$-plane):**
   - Setting $x=0$ gives $y^2=z^2$, or $(y-z)(y+z)=0$.
   - This consists of two intersecting straight lines $z=y$ and $z=-y$ (slope $\pm 1$ in the $yz$-plane) meeting at $(0,0,0)$.

3. **Cross-section by the plane $y=0$ (in the $xz$-plane):**
   - Setting $y=0$ gives $4x^2=z^2$, or $(2x-z)(2x+z)=0$.
   - This consists of two steeper intersecting straight lines $z=2x$ and $z=-2x$ (slope $\pm 2$ in the $xz$-plane) meeting at $(0,0,0)$.

4. **Identification and sketch:**
   - Because all cross-sections through the $z$-axis are pairs of straight lines meeting at $(0,0,0)$ and all horizontal slices $z=c$ ($c \neq 0$) are homothetic ellipses whose semiaxes scale linearly with $|z|$, the surface is a **double elliptic cone** with vertex at $(0,0,0)$ and axis along the $z$-axis.
   - **Sketch description:** A double-napped cone with apex at $(0,0,0)$ opening symmetrically upward ($z>0$) and downward ($z<0$). Its horizontal cross-sections are ellipses elongated in the $y$-direction with a $2:1$ axis ratio ($y$-radius twice the $x$-radius), bounded by the steeper lines $z=\pm 2x$ in the $xz$-plane and the wider-angled lines $z=\pm y$ in the $yz$-plane.
