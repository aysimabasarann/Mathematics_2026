### Exercise 5. Hyperbola and Asymptotes

For

$$
\frac{x^2}{16}-\frac{y^2}{9}=1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

#### Solution

Comparing the given equation with the canonical form

$$
\frac{x^2}{a^2}-\frac{y^2}{b^2}=1
$$

gives $a^2=16$ ($a=4$) and $b^2=9$ ($b=3$).

1. **Intercepts with the $x$-axis:**
   - Setting $y=0$ yields $\frac{x^2}{16}=1$, so $x^2=16$ and $x=\pm 4$.
   - The $x$-intercepts (vertices) are $(-4,0)$ and $(4,0)$.

2. **Asymptotes:**
   - Replacing the right-hand side $1$ by $0$ gives

$$
\frac{x^2}{16}-\frac{y^2}{9}=0,
$$

   so $\frac{y^2}{9}=\frac{x^2}{16}$ and thus $y=\pm \frac{3}{4}x$.

3. **Behavior far from the center:**
   - Solving the hyperbola equation for $y^2$ gives

$$
y^2 = \frac{9}{16}(x^2-16) = \frac{9}{16}x^2\left(1-\frac{16}{x^2}\right).
$$

   - Far from the center $(0,0)$, $|x|$ is very large, so $\frac{16}{x^2} \to 0$ and $1-\frac{16}{x^2} \approx 1$. Consequently, $y \approx \pm \frac{3}{4}x$, meaning the branches of the hyperbola approach the lines $y=\pm \frac{3}{4}x$ arbitrarily closely without touching them.

4. **Sketch description:**
   - Draw the two dashed asymptote lines $y=\frac{3}{4}x$ and $y=-\frac{3}{4}x$ intersecting at $(0,0)$.
   - Plot the vertices at $(-4,0)$ and $(4,0)$, then draw two symmetric branches opening left and right that stay outside the strip $-4 < x < 4$ and approach the asymptotes as $|x| \to \infty$.
