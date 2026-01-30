In part 1 of this section, we investigated physical interpretations of the mass-spring system:

$$\large my''+\beta y' + ky =0$$

We will now investigate the system when it is *forced*:

$$\large my''+\beta y' + ky =F(t)$$

The nonhomogeneous term in this context is called a <ins>forcing term</ins>. It represents any external forcing we add to the system - such as a motor attached to force the mass to move in a certain way, a collisions with potholes in the case of a shock absorber on a car, or wind causing a skyscraper to oscillate.

We will take $\large F(t) = F_0\cos(\omega_0 t)$, so our equation is:

$$\large my''+\beta y' + ky =F_0\cos(\omega_0 t)$$

We call $\large \omega_0$ the <ins>forcing frequency</ins>. It is the frequency at which we are pushing the mass. 

# Mathematics of the forcing term

The forcing term causes our DE to be nonhomogeneous. We learned in Section 4.4 how to deal with this mathematically; we use the method of undetermined coefficients (MUC). From that method, we know the solutions to our forced mass-spring model will be:

$$\large y(t) = y_h(t)+y_p(t) = y_h(t) + A\cos(\omega_0 t)+B\sin(\omega_0 t)$$

# Transient and Steady State solutions

Something we learned last time is that, since $\large m$, $\large \beta$, and $\large k$ are all positive, the $\large y_h(t)$ solution approaches 0 as $\large t\to \infty$. Because this behavior/motion dies out in time, we call it the <ins>transient</ins> solution. The transient solution represents what the mass-spring system would do without any forcing based only on the initial position and velocity of the mass. 

The other part of the solution, the $\large y_p(t) = A\cos(\omega_0 t)+B\sin(\omega_0 t)$, on the other hand, oscillates forever (or, for as long as we continue to force the motion of the system). We call this solution the <ins>steady state solution</ins>. The steady state represents what the mass-pring system does once the energy from initial conditions is damped out.

Here we see the solution of a mass-spring system $\large \displaystyle 3y''+4y'+9y=\cos(t)$. We've have the full solution on the left. On the right, we've split the full solution into the transient and steady state solutions. 

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/9e80dbf2-4b7b-4e55-af6b-12cb18c1af03" alt="transientSteady" width="800">
</div>

# Section Outcomes

I can:
* Correctly identify the transient and steady state solutions for a forced mass-spring system.
* Describe the effect of forcing on a mass-spring system.