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
<img src="https://github.com/user-attachments/assets/d1f9fb8e-dcad-4e36-a0b4-abd05a39c607" alt="phase1" width="330">
<img src="https://github.com/user-attachments/assets/c39c8564-ac68-48c0-989a-7b489244cb72" alt="Sol1" width="330">
</div>

#Sketching a Phase Portrait

We will be asked to create sketches of phase portraits. The video below shows how to do this for 

$$\large \vec{x}'=\begin{bmatrix}
1 & 1 \\
4 & 1 \\
\end{bmatrix}
\vec{x}
$$

VIDEO

We will see another example in class. 

# Types of Portraits for Linear Systems

The following series of gifs show side-by-side solutions in the phase plane and vs. time for the types of phase portraits that exist for linear systems of DEs:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/5b2a8b9f-2e49-46e9-b0d8-f1d35425bba7" alt="spiralGif" width="800">
</div>

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/65b038c4-b4d9-4449-9a5d-32d23560f07d" alt="saddleGif" width="800">
</div>

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/d7191d04-dc54-4fee-b4e0-b005c3e6c97a" alt="centerGif" width="800">
</div>

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/44cc95a0-0bf2-4c57-9fd9-3d06aa8a8ac7" alt="nodeGif" width="800">
</div>

>[!NOTE]
>This site does a nice job of creating phase portraits for both linear and nonlinear systems: [Geogebra PhaseMaker](https://www.geogebra.org/m/utcMvuUy)



# Section Outcomes

I can:
* Sketch a phase portrait for a linear system of 2 DEs.
* Interpret a phase portrait by matching solution trajectories to solutions vs. time.