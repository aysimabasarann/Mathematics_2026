### Exercise 8. Sphere

Reduce

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

#### Solution

Group the $x$-, $y$-, and $z$-terms and move the constant term to the right-hand side:

$$
(x^2-4x) + (y^2+2y) + (z^2-6z) = 2.
$$

Complete the square for each variable by adding $\left(\frac{-4}{2}\right)^2 = 4$, $\left(\frac{2}{2}\right)^2 = 1$, and $\left(\frac{-6}{2}\right)^2 = 9$ to both sides:

$$
(x^2-4x+4) + (y^2+2y+1) + (z^2-6z+9) = 2 + 4 + 1 + 9.
$$

Rewriting each trinomial as a square yields the canonical form

$$
(x-2)^2 + (y+1)^2 + (z-3)^2 = 16.
$$

Comparing this with $(x-x_0)^2+(y-y_0)^2+(z-z_0)^2=r^2$ gives:

- **Center:** $(2,-1,3)$
- **Radius:** $r = \sqrt{16} = 4$

To obtain two simple points on the sphere, move $r=4$ units along the $x$-axis in both directions from the center $(2,-1,3)$, giving $P_1=(6,-1,3)$ and $P_2=(-2,-1,3)$:

1. **Check for $P_1=(6,-1,3)$:**
   - Canonical form: $(6-2)^2 + (-1+1)^2 + (3-3)^2 = 4^2 + 0^2 + 0^2 = 16$.
   - General form: $6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 0$.

2. **Check for $P_2=(-2,-1,3)$:**
   - Canonical form: $(-2-2)^2 + (-1+1)^2 + (3-3)^2 = (-4)^2 + 0^2 + 0^2 = 16$.
   - General form: $(-2)^2 + (-1)^2 + 3^2 - 4(-2) + 2(-1) - 6(3) - 2 = 4 + 1 + 9 + 8 - 2 - 18 - 2 = 0$.
