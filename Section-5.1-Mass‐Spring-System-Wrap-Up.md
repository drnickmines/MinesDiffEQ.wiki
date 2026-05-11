To wrap up this section, we want to look at two  two interesting physical phenomena that can occur in these systems and one similar physical system that is not mass-spring.

To simplify things, we will look at forced, *undamped* motion. Our equation is:

$$\large my''(t) + k y(t) = F_0\cos(\gamma t)$$

which we write as

$$\large y''(t) + \omega^2 y(t) = F_0\cos(\gamma t)\hspace{.2in}\text{  with  }\hspace{.2in}\omega = \sqrt{\frac{k}{m}}$$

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
\end{align}$$

We have slowly varying sine oscillations modulated by a slowly varying amplitude. This has a very distinctive form:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/c7befed8-3a44-465a-8c28-6e98a702f052" alt="beats" width="600">
</div>

We call this phenomenon <ins>beats</ins>. Beats are found in whenever the forcing frequency and natural frequency are close. We will see some examples in class. 

# Case 2 ($\large \omega=\gamma$): Resonance

What if we force the system to move at its own natural frequency? In this case, the solution from MUC must have an extra $\large t$. We end up with: 

$$\large y_p(t) = \frac{F_0t}{2\omega}\cos(\omega t)$$

Here, we have an increasing amplitude on our cosine oscillations! Here's a plot of this type of solution:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/09781db8-6b22-4b00-97ac-10aaf5f587a7" alt="resonance" width="600">
</div>

The oscillations get larger and larger; we call this <ins>resonance</ins>. Eventually, the spring will break! This phenomenon occurs in various systems. We will see some examples in class. Resonance can also occur (with a slightly different solution also characterized by linear growth in the amplitude of oscillation) if we have a sine forcing term rather than a cosine.

# RLC Circuits

A simple LRC circuit consists of a battery, a resistor, a capacitor, and an inductor:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/403814e9-61c7-4dbf-a70e-9e650577f91c" alt="RLC" width="200">

<sup><sup>Image from: https://commons.wikimedia.org/wiki/File:RLC_series_circuit_v1.svg</sub></sub>
</div>

Kirchoff Laws tell us the potential drop around the circuit must be 0. If we write the drop across each element (using Ohm's Law,...) we get a 2nd order, linear, constant coefficient differential equation for the charge $\large q(t)$ in the circuit:

$$\large Lq''(t)+Rq'(t)+\frac{1}{C}q(t)=V(t)$$

This means the LRC circuit has the same dynamics as the mass-spring system! We can talk of overdamped and underdamped circuits, we can create beats or resonance by forcing the circuit at frequencies close to the natural frequency. 

# Section Outcomes

I can:
* Correctly identify when a mass-spring system will experience beats or resonance.
* Determine whether an RLC circuit is overdamped, critically damped, or underdamped.





