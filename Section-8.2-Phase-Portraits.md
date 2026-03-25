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

In a phase portrait, instead of plotting solutions vs $\large t$, we plot $\large x(t)$ and $\large y(t)$ on the $\large xy$ plane. Technically, the phase portrait is the collection of all the parametric plots $\large \left< x(t),y(t)\right>$. We do this for solutions starting at many different ICs, and it gives us a picture of what all the possible solutions do.  

As a first example, here's the phase portrait for the system we looked at above:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/3c5076cc-0014-43ef-a647-7d22d9be16b4" alt="phasePortrait" width="400">
</div>

These things look a little strange at first. How do we read this?

* Pick an $\large (x,y)$ point. Think of this an ICs for the system of DEs.
* The arrows represent the flow of time.
* The arrows will show where the solution goes: up/down for $\large y$ increasing/decreasing and right/left for $\large x$. Trace a <ins>trajectory</ins> with your finger and think "x is increasing (moving right), now it's decreasing (moving left), ...". That gives us an idea of what the $\large x(t)$ does. We do the same for $\large y(t)$.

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

<div align="center">
      <a href="https://youtu.be/7DR4C5velOA">
     <img 
      src="https://img.youtube.com/vi/7DR4C5velOA/0.jpg" 
      alt="Phase Portrait" 
      style="width:100%;">
      </a>
    </div>

We will see another example in class. 

# Types of Portraits for Linear Systems

The following series of gifs show side-by-side solutions in the phase plane and vs. time for the types of phase portraits that exist for linear systems of DEs:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/d138ac76-b128-4565-9f27-52126ce06991" alt="spiralGif" width="800">
</div>

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/b84c1eb3-1eaa-4fc9-9cda-990df90a07ad" alt="saddleGif" width="800">
</div>

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/2af62944-f800-460d-8631-42a82e7bc1a4" alt="centerGif" width="800">
</div>

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/a6d70217-f16c-4074-a061-0f4c60e487a1" alt="nodeGif" width="800">
</div>

>[!NOTE]
>The following site does a nice job of creating phase portraits for both linear and nonlinear systems: [Geogebra PhaseMaker](https://www.geogebra.org/m/utcMvuUy)


# Section Outcomes

I can:
* Sketch a phase portrait for a linear system of 2 DEs.
* Interpret a phase portrait by matching solution trajectories to solutions vs. time.