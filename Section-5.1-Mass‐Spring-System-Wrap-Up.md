To wrap up this section, we want to look at two  two interesting physical phenomena that can occur in these systems and one similar physical system that is not mass-spring.

To simplify things, we will look at forced, *undamped* motion. Our equation is:

$$\large y''(t) + \omega^2 y(t) = F_0\cos(\gamma t)$$

Remember, $\large \omega$ is the *natural frequency* of motion for the system, and $\large \gamma$ is the *forcing frequency* with which we are driving the system. 

>[!NOTE]
>Everything we see in this section can also occur with damping, but the mathematics is far more complicated!

# Case 1 ($\large \omega\ne \gamma$): Beats

We get the following $\large y_p(t)$ solution of our equation from MUC:

$$\large y_p(t) = \frac{F_0\cos(\gamma t)}{\omega^2-\gamma^2}$$

With some tricky trig identities, we can rewrite this as:

$$\large y_p(t) = \frac{2F_0}{\omega^2-\gamma^2}\sin\left(\frac{(\omega-\gamma)t}{2}\right)\sin\left(\frac{(\omega+\gamma)t}{2}\right)$$

There is nothing noteworthy about this solution...unless the natural frequency $\large \omega$ is close to the forcing frequency $\large \gamma$. If $\large \omega \approx \gamma$, then $\large \omega-\gamma$ is much smaller than $\large \omega+\gamma$. We can look at our solution differently:

$$\large 
\begin{align}
y_p(t) &= \left[\frac{2F_0}{\omega^2-\gamma^2}\sin\left(\frac{(\omega-\gamma)t}{2}\right)\right]\sin\left(\frac{(\omega+\gamma)t}{2}\right)\\
&=\left[\text{Slowly Varying Amplitude}\right]\sin\left(\frac{(\omega+\gamma)t}{2}\right)\\
\end{align}

$$





