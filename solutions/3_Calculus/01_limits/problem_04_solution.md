### Exercise 4. Powers and Oscillation

Analyze

$$
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

#### Solution

1. **Geometric sequence with $|r| < 1$:** $a_n = \left(\frac{2}{3}\right)^n$
   - **Behavior:** Strictly decreasing and **convergent to $0$** ($\lim_{n\to\infty}\left(\frac{2}{3}\right)^n = 0$).
   - **Justification:** Because $0 < \frac{2}{3} < 1$, each term is two-thirds of the preceding term, so $0 < a_{n+1} < a_n$. Since $|r| = \frac{2}{3} < 1$, the powers decay exponentially to $0$ as $n \to \infty$.

2. **Geometric sequence with $r > 1$:** $b_n = \left(\frac{3}{2}\right)^n$
   - **Behavior:** Strictly increasing and **divergent to $+\infty$** ($\lim_{n\to\infty}\left(\frac{3}{2}\right)^n = +\infty$).
   - **Justification:** Writing $\frac{3}{2} = 1 + \frac{1}{2}$ and applying Bernoulli's inequality yields

$$
\left(\frac{3}{2}\right)^n = \left(1 + \frac{1}{2}\right)^n \ge 1 + \frac{n}{2}.
$$

Since $1 + \frac{n}{2} \to +\infty$ as $n \to \infty$, the sequence grows without bound.

3. **Bounded alternating sequence:** $c_n = (-1)^n$
   - **Behavior:** **Oscillates finitely and diverges** (the limit does not exist).
   - **Justification:** The subsequence of even-indexed terms is constant at $c_{2k} = (-1)^{2k} = 1$ (converging to $1$), whereas the subsequence of odd-indexed terms is constant at $c_{2k+1} = (-1)^{2k+1} = -1$ (converging to $-1$). Because two subsequences have different limits ($1 \neq -1$), the sequence diverges.

4. **Damped alternating sequence:** $d_n = \frac{(-1)^n}{n}$
   - **Behavior:** **Oscillates in sign but converges to $0$** ($\lim_{n\to\infty}\frac{(-1)^n}{n} = 0$).
   - **Justification:** Although the terms alternate between positive (for even $n$) and negative (for odd $n$), their absolute values shrink to $0$. For every $n \ge 1$,

$$
-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}.
$$

Since $\lim_{n\to\infty}\left(-\frac{1}{n}\right) = 0$ and $\lim_{n\to\infty}\frac{1}{n} = 0$, the Squeeze Theorem implies $\lim_{n\to\infty}\frac{(-1)^n}{n} = 0$.
