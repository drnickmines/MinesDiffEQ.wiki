Last time, we learned about step functions and their Laplace transforms. We are now ready to solve IVPs that have step function forcing terms.

# Differential Equations

We now have the tools to solve DEs with step functions in the forcing terms. In the video, we solve $\large y''+4y=U(t-\pi)\sin(t-\pi)$ with $\large y(0)=0$ and $\large y'(0)=0$.

>[!NOTE]
>Let's think about this problem before we jump in...there is no initial position or initial velocity. If this is a mass-spring problem, the mass will start at equilibrium and stay there. But there is a forcing term to make it move. That force "turns on" at time $\large t=\pi$, so we should expect to see something in our solution turn on at $\large t=\pi$.

VIDEO

Here's a plot of the solution. We see that there is no motion until the forcing turns on at time $\large t=\pi$, at which point the forcing causes the solution to be a sum of the natural oscillations and the forced oscillations:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/ac987392-5b7e-45e4-ba89-2c1bb999ee7d" alt="StepSol" width="400">
</div>



# Section Outcomes

I can:
* Solve IVPs with step functions in the the forcing term.

