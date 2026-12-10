### Exercise 2. Different Growth Rates

Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

#### Solution

**First limit:**

Divide both the numerator and the denominator by $n^2$ (the highest power in the denominator):

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
= \lim_{n\to\infty}\frac{\frac{3}{n}+\frac{1}{n^2}}{1+\frac{4}{n^2}}
= \frac{0+0}{1+0}
= 0.
$$

**Second limit:**

Factor out $n^3$ from the numerator and $n^2$ from the denominator (or divide both by $n^2$):

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
= \lim_{n\to\infty}\frac{n\left(2-\frac{1}{n^2}\right)}{5+\frac{1}{n^2}}.
$$

As $n \to \infty$, we have $n \to \infty$ and $\frac{2-\frac{1}{n^2}}{5+\frac{1}{n^2}} \to \frac{2}{5} > 0$, so the sequence diverges to $+\infty$:

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = +\infty.
$$

**Comparison and general observation:**

In the first case, the denominator grows faster than the numerator ($\deg P = 1 < \deg Q = 2$), pulling the ratio to $0$. In the second case, the numerator grows faster than the denominator ($\deg P = 3 > \deg Q = 2$), causing the ratio to grow without bound.

In general, for a rational expression $\frac{P(n)}{Q(n)}$ where $P(n) = a_p n^p + \dots + a_0$ ($a_p \neq 0$) and $Q(n) = b_q n^q + \dots + b_0$ ($b_q \neq 0$):

- **If $p < q$:** $\lim_{n\to\infty}\frac{P(n)}{Q(n)} = 0$.
- **If $p = q$:** $\lim_{n\to\infty}\frac{P(n)}{Q(n)} = \frac{a_p}{b_q}$ (a finite nonzero limit).
- **If $p > q$:** $\lim_{n\to\infty}\frac{P(n)}{Q(n)} = \pm\infty$ (diverges to $+\infty$ if $\frac{a_p}{b_q} > 0$ and to $-\infty$ if $\frac{a_p}{b_q} < 0$).
