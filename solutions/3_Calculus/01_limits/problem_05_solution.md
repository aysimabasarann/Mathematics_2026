### Exercise 5. The Classical Limit Leading to the Number $e$

Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

#### Solution

The classical limit defining Euler's number is

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n = e \approx 2.7182818.
$$

**Sample values for increasing $n$:**

- For $n = 1$: $\left(1+\frac{1}{1}\right)^1 = 2^1 = 2$.
- For $n = 2$: $\left(1+\frac{1}{2}\right)^2 = \left(\frac{3}{2}\right)^2 = 2.25$.
- For $n = 10$: $\left(1+\frac{1}{10}\right)^{10} = (1.1)^{10} \approx 2.59374$.
- For $n = 100$: $\left(1+\frac{1}{100}\right)^{100} = (1.01)^{100} \approx 2.70481$.
- For $n = 1000$: $\left(1+\frac{1}{1000}\right)^{1000} = (1.001)^{1000} \approx 2.71692$.

**Comparison with the limit:** The computed terms increase steadily and approach $e \approx 2.7182818$ from below, while the rate of increase slows down as $n$ grows (the sequence $\left(1+\frac{1}{n}\right)^n$ is strictly increasing and bounded above).

**Why a few values do not constitute a proof:** Computing terms for specific finite indices such as $n=1,2,10,100,1000$ only observes numerical behavior up to a finite stage; it cannot rule out that a sequence eventually levels off below $e$, oscillates, or grows without bound for larger $n$. A formal proof requires showing both monotonicity (e.g., $\left(1+\frac{1}{n}\right)^n < \left(1+\frac{1}{n+1}\right)^{n+1}$) and boundedness above (e.g., $\left(1+\frac{1}{n}\right)^n < 3$ for all $n \ge 1$) for every natural number $n$, by the Monotone Convergence Theorem.
