Our second nonlinear application will be the pendulum. This is a simple mechanical system that turns out to be fairly complex mathematically. Our set up is shown in the free body diagram:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/7323f08c-91b4-4980-8084-39c8cbf8100b" alt="PendyFreeBody" width="300">
</div>



Newton's Second Law applied to this diagram leads to the pendulum equation:

$$\large \theta''(t)+\frac{g}{L}\sin(\theta(t))=0$$

The equation looks pretty simple, but that $\large \sin(\theta)$ term is nonlinear. This is actually a very difficult equation to solve. We can't solve it with any of our MATH225 techniques! There are some more advanced techniques we can use, but even those only give us the solution in terms of an integral we can't integrate!

Even without the solution, though, we can still use the techniques we've learned to explore the dynamics of the pendulum.

# Get a System

The first thing we want to do is turn this DE into a system. See [Section 8.1](https://github.com/drnickmines/MinesDiffEQ/wiki/Section-8.1-Systems-of-linear-DEs) for a reminder on how we do this. We get the following system:

$$\large \begin{align}
\theta'(t) &= \omega(t)\\
\omega'(t) &= -\frac{g}{L}\sin(\theta(t))\\ 
\end{align}
$$

Our dependent variables are angle $\large \theta$ and angular velocity $\large \omega$.

# Find and Classify Equilibrium Solutions

Now that we have our system, we will do the analysis we've learned in Chapter 10. Finding the equilibrium solutions is relatively straightforward. They are $\large \left<0,\pm n\pi\right>$ for any integer $\large n$.

The Jacobian is:

$$\large J = \begin{bmatrix}
0 & 1\\
-\frac{g}{L}\cos(\theta) & 0 \\
\end{bmatrix}
$$

We will classify these equilibrium solutions in class, and we will see that for $\large n$ even, we get a stable equilibrium. For $\large n$ odd, we get an unstable equilibrium (a saddle). 

# Phase portraits

We can see the stable and unstable equilibria here in the phase portraits. In the animations below, we see the phase portrait for the pendulum and how to interpret it in terms of the actual physical system. First, we have a trajectory that is periodic:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/97b7ba91-3f42-4836-b6dc-d3551aa60f12" alt="PendyGIF" width="800">
</div>

If we start with more angular velocity, the pendulum just spins around forever. Here's what that looks like in the phase portrait:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/b2902a54-d5d7-47c4-855a-2512b940c09d" alt="PendyGIF2" width="800">
</div>

# Adding friction

Our model to this point is an idealized model with no friction. If we add friction proportional to the angular velocity, the equation becomes $$\large \theta''(t)+\beta \theta'(t) +\frac{g}{L}\sin(\theta(t))=0$$. As a system, this is

$$\large \begin{align}
\theta'(t) &= \omega(t)\\
\omega'(t) &= -\frac{g}{L}\sin(\theta(t))-\beta\omega(t)\\ 
\end{align}
$$

The Jacobian for this system is:

$$\large J = \begin{bmatrix}
0 & 1\\
-\frac{g}{L}\cos(\theta) & -\beta \\
\end{bmatrix}
$$

We will do the analysis in class and will see that we still have a series of stable and unstable equilibrium solutions. The stable solutions are now spirals, though.

The animation below is for a low level of damping:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/589eb86b-ee53-486b-986c-8b97224dfa20" alt="PendyGIF3" width="800">
</div>

Here, we increase the damping a bit:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/c89eb409-d476-4a09-8af6-60c2c3d46c6a" alt="PendyGIF4" width="800">
</div>

And, finally, pretty high damping:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/36a9f899-d08e-4863-a8af-c95e86f76a64" alt="PendyGIF5" width="800">
</div>

# Section Outcomes

I can:
* Find the classify the equilibrium solutions for the pendulum equation.
* Interpret pendulum phase portraits.