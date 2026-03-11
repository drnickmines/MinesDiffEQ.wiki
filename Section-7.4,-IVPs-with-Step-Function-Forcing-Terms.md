Last time, we learned about step functions and their Laplace transforms. We are now ready to solve IVPs that have step function forcing terms.

# Differential Equations

We now have the tools to solve DEs with step functions in the forcing terms. In the video, we solve $\large y''+4y=U(t-\pi)\sin(t-\pi)$ with $\large y(0)=0$ and $\large y'(0)=0$.

>[!NOTE]
>Let's think about this problem before we jump in...there is no initial position or initial velocity. If this is a mass-spring problem, the mass will start at equilibrium and stay there. But there is a forcing term to make it move. That force "turns on" at time $\large t=\pi$, so we should expect to see something in our solution turn on at $\large t=\pi$.

<div align="center">
      <a href="https://youtu.be/aTzZrQHRics">
     <img 
      src="https://img.youtube.com/vi/aTzZrQHRics/0.jpg" 
      alt="IVP with Step Function" 
      style="width:100%;">
      </a>
    </div>

Here's a plot of the solution. We see that there is no motion until the forcing turns on at time $\large t=\pi$, at which point the forcing causes the solution to be a sum of the natural oscillations and the forced oscillations:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/775f5e88-de1f-4dbe-91a0-df7185555141" alt="StepSol" width="400">
</div>

As another example, let's look at $\large y''+2y'+10y=4U(t-6)\cos(t-6)$ with $\large y(0)=2$ and $\large y'(0)=-1$. This time, there is initial motion due to the initial conditions. It's an underdamped system, and we can see the decaying oscillation. Then, at time $\large t=6$, we see the forcing term kick in, and the oscillations from forcing begin. 

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/43857d45-dae4-4a3e-9749-dc9b5a54759f" alt="StepSol2" width="400">
</div>




# Section Outcomes

I can:
* Solve IVPs with step functions in the the forcing term.
* Recognize plots of solutions involving step function forcing terms.

