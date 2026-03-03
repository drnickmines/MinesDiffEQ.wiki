This section introduces us to a classic application of 2nd order DEs, the mass-spring system:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/6b39b28a-7d1b-4d36-93fc-4bb529cd54f3" alt="springGIF" width="100">

<sup><sup>Image from: https://commons.wikimedia.org/wiki/File:Animated-mass-spring-faster.gif</sub></sub>
</div>

This is a simple mechanical system, but the mathematics is rich. We will look at different aspects of this system over the next three class days. Many mechanical systems in engineering are modeled as a series of connected mass-spring systems, from the walls of the heart in biomechanical engineering problems to the swaying motion of a skyscraper in construction engineering!

>[!NOTE]
> There are no new solution techniques in this section. What's new here is the vocabulary of the mass-spring system and the physical interpretation. We've already done all the mathematics in Chapter 4.

# Mass Spring Physics

An object of mass $\large m$ is attached to the spring. The object is pushed or pulled away from the resting position and released. We are interested in the resulting motion. When does the system oscillate? When does the mass quickly and directly return to equilibrium? 

There are ultimately three constants involved in this problem: the mass $\large m$, the <ins>spring constant</ins> $\large k$, and the <damping constant> $\large \beta$. 

The spring constant is a measure of how stiff the spring is or how much force is necessary to extend or compress the spring. The spring on the left has a small spring constant relative to the spring on the right:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/69840607-6ae1-4955-bcdf-8d5d97157b35" alt="slinky" width="200">
<img src="https://github.com/user-attachments/assets/bcd9326c-6ea3-41b9-bd4f-c0a80cbdb9e6" alt="slinky" width="200">

<sup><sup>Images from: https://commons.wikimedia.org/wiki/File:2006-02-04_Metal_spiral.jpg and https://commons.wikimedia.org/wiki/File:Shock_absorber.png</sub></sub>
</div>

Damping in a mass-spring system is something added to the system to reduce oscillations. This buggy is using shock absorbers to dampen oscillations (so the ride is smooth):

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/b04395d5-87a5-433b-83fb-170bbf5e31d4" alt="buggyShock" width="300">

<sup><sup>Image from: https://commons.wikimedia.org/wiki/File:Buggy_shock_tower.jpg</sub></sub>
</div>

Even in the absence of an actual physical damper, simple friction in the system will act as a damper. 

# Mass Spring Differential Equation

In class, we will derive the differential equation to model the mass-spring system. It is a 2nd order, linear, constant coefficient, homogeneous equation:

$$\large my''(t)+\beta y'(t)+ky(t)=0$$

We've already learned how to solve equations like this one! 

In class, we will see that, since $\large m$, $\large \beta$, and $\large k$ are all positive, all solutions to this DE will decay to zero as $\large t\to \infty$. This is consistent with our phsyical intuition...the mass must stop oscillating after a while. 


# Undamped Ideal Case

It can be useful to consider an idealized case of no damping (no friction): $\large my''+ky=0$. This is not physically possible, but it is a nice, simple model that we can use with good results in situations where the damping is low. In this case, the solution (from the techniques of Section 4.3) is:

$$\large y(t) = c_1\cos(\omega t)+c_2\sin(\omega t), \text{  with  } \omega = \sqrt{\frac{k}{m}}$$

The new constant $\large \omega$ is called the <ins>natural frequency</ins> of the system. This is the frequency the system would like to oscillate at in the absence of any friction or external forces, and, as we see, it depends on the relative sizes of both the mass and spring constant.

It may be preferred to write the solution with a single trig function. The general solution above is equivalent (via various trig identities) to this:

$$\large y(t) = A\sin(\omega t+\phi) \text{,   with  } A = \sqrt{c_1^2+c_2^2} \text{   and  }  \phi = \arctan(c1/c2)$$

This solution is sometimes called *simple harmonic motion*. It is just pure oscillation for all time, as shown here:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/cedf5bc6-f590-47ea-bb7e-f86fbde7b949" alt="SHM" width="300">

</div>

>[!NOTE]
>In HW word problems, if the damping is not explicitly mentioned, we will assume we are in this ideal case. 

# Damped Cases

When we add damping, our solution (according to Section 4.3) will depend on the roots of the characteristic polynomial:

$$\large r_{1,2} = \frac{-\beta\pm \sqrt{\beta^2-4km}}{2m}$$

There are three cases that correspond to the three types of solutions we've seen for these types of problems. 

## Case 1: Overdampled $\large \beta^2-4km>0$

In this case, the damping $\large \beta$ is large relative to the other constants. The quadratic equation will return two negative, real roots $\large r_1$ and $\large r_2$, and our general solution will be:

$$\large y(t)=c_1e^{r_1t}+c_2e^{r_2t}$$

This solution decays quickly to zero. Physically, the mass returns quickly to equilibrium. This case is called <ins>overdamping</ins>. Here are some plots illustrating overdamped systems:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/151cb4b2-7de3-40f7-b4ec-f81797cace5f" alt="overdamped1" width="300">
<img src="https://github.com/user-attachments/assets/4ba33884-43c4-4e04-b782-56d4cb9820c4" alt="overdamped2" width="300">
</div>

## Case 2: Critically Damped $\large \beta^2-4km=0$

In this case, the quadratic equation will return a real, negative, repeated root $\large r$. Our general solution will be:

$$\large y(t)=c_1e^{rt}+c_2te^{rt}$$

This solution also decays quickly to zero. Physically, the mass returns quickly to equilibrium. This case is called <ins>critical damping</ins>. It is a boundary case between the other two cases. Here are some plots illustrating critically damped systems:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/e488f530-cab5-42b6-8c97-72c8cad94fc8" alt="CritDamped1" width="300">
<img src="https://github.com/user-attachments/assets/bd712f06-618f-4e8b-a2f1-955b3780b1ac" alt="CritDamped2" width="300">
</div>

It's not often easy (or even possible) to recognize the difference between overdamped and critically damped systems just from plots. We will not ask you to do this in HW or on tests!

## Case 3: Underdamped $\large \beta^2-4km<0$

In this case, the damping is small relative to $\large m$ and $\large k$. The roots we get are complex conjugates with a negative real part $\large a\pm bi$. The general solution is:

$$\large y(t)=c_1e^{at}\cos(bt)+c_2e^{at}\sin(bt)$$

These solutions also approach zero (the mass must eventually come to rest!), but they oscillate as they approach zero. This case is called <ins>underdamping</ins>. Here are some plots illustrating underdamped systems:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/3b66613e-163c-4ab5-8a2d-055b0b0b2e11" alt="underdamped1" width="300">
<img src="https://github.com/user-attachments/assets/3446e276-e5b7-4bf2-a161-7bd76b6f38f3" alt="underdamped2" width="300">
</div>


# Section Outcomes

I can:
* Correctly identify, from the DE, mass spring systems as simple harmonic motion, overdamped, critically damped, or underdamped.
* Correctly identify, from plots or descriptions of motion, mass spring systems as simple harmonic motion, over/critically damped, or underdamped.
* Describe the motion of a mass spring system.
* Anticpate changes in motion caused by changes in the constants $\large m$, $\large \beta$, and $\large k$, i.e. "What would happen if this mass were replaced by a larger mass?".
* Compute the natural frequency of motion for an undamped mass spring system. 
* Solve an undamped mass spring system, and write it in the form of a single sine function.
