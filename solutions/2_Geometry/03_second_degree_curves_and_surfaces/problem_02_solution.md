### Exercise 2. Circle by Completing the Square

Reduce

$$
x^2+y^2-6x+4y-3=0
$$

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

#### Solution

Group the $x$-terms and $y$-terms and move the constant term to the right-hand side:

$$
(x^2-6x) + (y^2+4y) = 3.
$$

Complete the square for each variable by adding $\left(\frac{-6}{2}\right)^2 = 9$ and $\left(\frac{4}{2}\right)^2 = 4$ to both sides:

$$
(x^2-6x+9) + (y^2+4y+4) = 3 + 9 + 4.
$$

Rewriting each trinomial as a square yields the canonical form

$$
(x-3)^2 + (y+2)^2 = 16.
$$

Comparing this with $(x-x_0)^2+(y-y_0)^2=r^2$ gives:

- **Center:** $(3,-2)$
- **Radius:** $r = \sqrt{16} = 4$

To verify with two simple points on the circle, choose points obtained by moving $r=4$ units horizontally from the center $(3,-2)$, namely $P_1=(7,-2)$ and $P_2=(-1,-2)$:

1. **Check for $P_1=(7,-2)$:**
   - Canonical form: $(7-3)^2 + (-2+2)^2 = 4^2 + 0^2 = 16$, which matches the right-hand side.
   - General form: $7^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 0$, which satisfies the original equation.

2. **Check for $P_2=(-1,-2)$:**
   - Canonical form: $(-1-3)^2 + (-2+2)^2 = (-4)^2 + 0^2 = 16$, which matches the right-hand side.
   - General form: $(-1)^2 + (-2)^2 - 6(-1) + 4(-2) - 3 = 1 + 4 + 6 - 8 - 3 = 0$, which satisfies the original equation.
