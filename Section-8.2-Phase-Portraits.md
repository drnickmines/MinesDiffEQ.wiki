We now know how to solve the linear system $\large \vec{x}'(t) = A\vec{x}(t)$. Add two ICs, and we can pin down a single solution for $\large x(t)$ and one for $\large y(t)$. We can visualize those solutions with a plot. 

For example, the solution of the IVP

$$\large \vec{x}'=\begin{bmatrix}
1 & -4 \\
1 & 0 \\
\end{bmatrix}
\vec{x} \hspace{.2in} \text{with} \hspace{.2in} \vec{x}(0)=\begin{bmatrix}
1\\
-2\\
\end{bmatrix}
$$

is

$$\large \begin{align}
x(t) &= \frac{1}{15}e^{t/2}\left(15\cos\left(\frac{\sqrt{15}}{2}t\right)+17\sqrt{15}\sin\left(\frac{\sqrt{15}}{2}t\right)\right)\\
y(t) &= \frac{2}{15}e^{t/2}\left(-15\cos\left(\frac{\sqrt{15}}{2}t\right)+2\sqrt{15}\sin\left(\frac{\sqrt{15}}{2}t\right)\right)\\
\end{align}
$$

Here is a plot of the $\large x(t)$ and $\large y(t)$ solutions:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/e87d5309-e223-4280-b72e-f07b2bafe096" alt="complexSol" width="400">
</div>

# Phase Portraits

The <ins>phase portrait</ins> is another way to visualize solutions of $\large \vec{x}'(t) = A\vec{x}(t)$. **It allows us to the general behavior of all possible solutions at once** (rather than a single set of solutions to a single IVP). This allows us to see differences in solution behaviors based on different IC locations. 

In a phase portrait, instead of plotting solutions vs $\large t$, we plot $\large x(t)$ and $\large y(t)$ on the $\large xy$ plane. We do this for solutions starting at many different ICs, and it gives us a picture of what all the possible solutions do.  

As a first example, here's the phase portrait for the system we looked at above:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/3c5076cc-0014-43ef-a647-7d22d9be16b4" alt="phasePortrait" width="400">
</div>

These things look a little strange at first. How do we read this?

* Pick an $\large (x,y)$ point. Think of this an ICs for the system of DEs.
* The arrows will show where the solution goes: up/down for $\large y$ increasing/decreasing and right/left for $\large x$.
* The arrows represent the flow of time.
* Trace a <ins>trajectory</ins> with your finger and think "x is increasing, now it's decreasing, now it's increasing again". That gives us an idea of what the $\large x(t)$ does. We do the same for $\large y(t)$.

A single <ins>trajectory</ins> is shown for the solution we plotted above with ICs $\large x(0)=1$ and $\large y(0)=-2$. The plots below show the same solutions: one in the phase plane (this is both $\large x$ and $\large y$) and one as functions of $\large t$ (where we plot $\large x$ and $\large y$ separately).

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/7b0db7a2-e6df-49fd-877e-931f656f7958" alt="phase1" width="330">
<img src="https://github.com/user-attachments/assets/c39c8564-ac68-48c0-989a-7b489244cb72" alt="Sol1" width="330">
</div>

- Show a phase portrait and interpret it

- Show video of how to construct one, a saddle (promise to show another in class tomorrow, a node)

- Show a series of phase portraits and solutions side by side as gifs

- Give link to phase portrait maker in geogebra or whatever



- Key: increasing/decreasing = right/left for x, = up/down for y



The images below show the types of phase portraits we can see out of a system like $\large \vec{x}'(t)=A\vec{x}$. 



IMAGES

We