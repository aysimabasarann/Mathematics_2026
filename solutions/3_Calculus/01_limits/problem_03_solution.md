### Exercise 3. A Square Root and Removing an Indeterminate Form

Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

#### Solution

As $n \to \infty$, both $\sqrt{n^2+5n}$ and $n$ grow without bound, giving an indeterminate form of type $\infty - \infty$.

Multiply and divide by the conjugate expression $\sqrt{n^2+5n}+n$ (which is positive for all $n \ge 1$):

$$
\begin{aligned}
\sqrt{n^2+5n}-n &= \frac{\left(\sqrt{n^2+5n}-n\right)\left(\sqrt{n^2+5n}+n\right)}{\sqrt{n^2+5n}+n} \\
                &= \frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n} \\
                &= \frac{5n}{\sqrt{n^2+5n}+n}.
\end{aligned}
$$

Factor out $n = \sqrt{n^2}$ (valid since $n > 0$) from the denominator and simplify:

$$
\begin{aligned}
\frac{5n}{\sqrt{n^2+5n}+n} &= \frac{5n}{n\left(\sqrt{1+\frac{5}{n}}+1\right)} \\
                           &= \frac{5}{\sqrt{1+\frac{5}{n}}+1}.
\end{aligned}
$$

Taking the limit as $n \to \infty$, since $\frac{5}{n} \to 0$, gives

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right) = \frac{5}{\sqrt{1+0}+1} = \frac{5}{2}.
$$

**Why multiplying by the conjugate removes the difficulty:** Using the identity $(A-B)(A+B) = A^2-B^2$ eliminates the square root in the numerator and cancels the leading $n^2$ terms that caused the $\infty - \infty$ cancellation. At the same time, it replaces the difference in the numerator with a sum of two positive terms $\sqrt{n^2+5n}+n$ in the denominator, where no cancellation occurs and the dominant linear growth $2n$ can be factored out cleanly.
