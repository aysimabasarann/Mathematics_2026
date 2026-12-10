### Exercise 1. Dominant Terms in a Sequence

Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

#### Solution

Divide the numerator and the denominator by $n^2$ (valid for $n \ge 1$):

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}
= \lim_{n\to\infty}\frac{4-\frac{3}{n}+\frac{1}{n^2}}{2+\frac{5}{n}-\frac{7}{n^2}}.
$$

As $n \to \infty$, each term with a positive power of $n$ in the denominator approaches $0$:

$$
\lim_{n\to\infty}\frac{3}{n}=0, \qquad
\lim_{n\to\infty}\frac{1}{n^2}=0, \qquad
\lim_{n\to\infty}\frac{5}{n}=0, \qquad
\lim_{n\to\infty}\frac{7}{n^2}=0.
$$

Applying the limit laws for quotients, sums, and differences gives

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}
= \frac{4-0+0}{2+0-0}
= \frac{4}{2}
= 2.
$$

**Why the highest-degree terms determine the result:** For large $n$, the quadratic terms $4n^2$ and $2n^2$ grow much faster than the linear and constant terms $-3n+1$ and $5n-7$. After factoring out or dividing by $n^2$, lower-degree terms become negligible ($\frac{1}{n^k} \to 0$ for $k \ge 1$), so the asymptotic behavior of the ratio is governed by the leading terms $\frac{4n^2}{2n^2} = 2$.
