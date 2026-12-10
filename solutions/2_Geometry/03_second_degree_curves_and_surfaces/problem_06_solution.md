### Exercise 6. Shifted Ellipse

Reduce

$$
4x^2+9y^2-16x+18y-11=0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

#### Solution

Group the $x$-terms and $y$-terms, move the constant term to the right-hand side, and factor out the leading coefficients:

$$
4(x^2-4x) + 9(y^2+2y) = 11.
$$

Complete the square inside each pair of parentheses by adding $\left(\frac{-4}{2}\right)^2 = 4$ inside the first and $\left(\frac{2}{2}\right)^2 = 1$ inside the second, balancing the right-hand side with $4 \cdot 4 = 16$ and $9 \cdot 1 = 9$:

$$
4(x^2-4x+4) + 9(y^2+2y+1) = 11 + 16 + 9.
$$

Rewrite each trinomial as a square:

$$
4(x-2)^2 + 9(y+1)^2 = 36.
$$

Divide both sides by $36$ to obtain the canonical form of a shifted ellipse:

$$
\frac{(x-2)^2}{9} + \frac{(y+1)^2}{4} = 1.
$$

Comparing this with $\frac{(x-x_0)^2}{a^2} + \frac{(y-y_0)^2}{b^2} = 1$ gives:

- **Center:** $(2,-1)$
- **Semiaxis lengths:** $a = \sqrt{9} = 3$ (along the $x$-axis) and $b = \sqrt{4} = 2$ (along the $y$-axis)

To check consistency at the center $(2,-1)$, substitute $x=2$ and $y=-1$ into the left-hand side of the original equation:

$$
4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 = 16 + 9 - 32 - 18 - 11 = -36.
$$

This agrees with the completed-square identity $4(x-2)^2 + 9(y+1)^2 - 36 = 0$, which evaluates to $0 + 0 - 36 = -36$ at $(x,y)=(2,-1)$.
