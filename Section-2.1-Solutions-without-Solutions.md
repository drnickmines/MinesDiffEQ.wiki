In Chapter 2, we will learn four techniques for solving first order DEs. But first, it should be mentioned that many (most, even!) DEs cannot be solved! Today, we will study two ways in which we can find out about the behavior of a solution without knowing the solution.

# Slope Fields

The general form for a first order DE is $\large y'(t) = f(t,y)$. What does $\large y'(t) = f(t,y)$ really tell us? It gives us the slope of the solution at any point! We can use this to know the directions the solutions go in.

Here's an example: $\large y'=t+\sqrt{y}$. We don't know the solution $\large y(t)$, but we know its slope $\large y'(t)$ at any point. Let's make a table of values:

| $(t,y)$ | slope $f'(t)=t+\sqrt{y}$ |
| --- | --- |
| $(1,2)$ | $2+\sqrt{1}=3$ |
| $(4,0)$ | $0+\sqrt{4}=2$ |
| $(0,-3)$ | $-3+\sqrt{0}=-3$|
---------------------------------------

We can represent each slope with an arrow in the direction of the slope. These arrows point in the direction of the solution at that point:

<img width="450" alt="slopeField" src="https://github.com/user-attachments/assets/b58cc728-d2d8-46fb-9cab-6489b430e893" />

Now, we could do many more points this way, but it makes more sense to have a computer do this. When we plot the slope of the solution at many points, we call the picture a <ins>direction field</ins> or <ins>slope field<ins>.

The site [Geogebra Slope Field Generator](https://www.geogebra.org/m/Pd4Hn4BR) will create a slope field for us, and it will also superimpose an approximation of the actual solution. This helps us see how the slope field can be used to visualize solutions even when we don't have solutions!

Here is an example from the Geogebra site for $\large y'=\cos(y)$:

<img width="700" alt="slopeField2" src="https://github.com/user-attachments/assets/ac659b6d-87e4-4ea6-b0d6-299d75b9b541" />

# Autonomous Equations

In general, a first order DE looks like this: $\large y'=f(t,y)$. But remember our models from Section 1.3:

* $\large y'=ky$
* $\large T'=k(T-T_{\text{surrounding}})$
* $\large y'=ky(N-y)$

Notice, there are no explicit $\large t$'s in these DEs, just $\large y$'s! A DE with the form $\large y'=f(y)$ is called an <ins>autonomous</ins> DE. There is a process we can follow to get information about how solutions of autonomous DEs behave. The process has four steps:

1. Find the equilibrium solutions
2. Draw a phase line
3. Classify the equilibriums solutions
4. Sketch the family of solutions

Steps 1, 2, and 3 are illustrated in this video:

<div align="center">
      <a href="https://youtu.be/MSiHFQb21NA">
     <img 
      src="https://img.youtube.com/vi/MSiHFQb21NA/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

Step 4 is shown in this video:


<div align="center">
      <a href="https://youtu.be/aINrfMuSN7E">
     <img 
      src="https://img.youtube.com/vi/aINrfMuSN7E/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>


Do we get a perfect representation of the solutions in this way? No! But we get a good idea of the qualitative behaviors of the solutions, which is often all we need. 

In particular, we can know the limit as $\large t\to \infty$ for any solution if we know the IC. 

## Stability

Just a word on our stability classifications. Let's say we have an equilibrium solution $\large y(t)=1$ (so, if our IC is $\large y(0)=1$, we'll stay with $\large y(t)=1$ for all time). 

* If we have an IC near $\large y(0)=1$, and if the solution stays near $\large y(t)=1$ for all $\large t$, the $\large y(t)=1$ equilibrium solution is <ins>stable</ins>. 
* If we have an IC near $\large y(0)=1$, and if the solution moves away from $\large y(t)=1$ as $\large t$ increases, the $\large y(t)=1$ equilibrium solution is <ins>unstable</ins>. 

# Section Outcomes

I can:
* Match DEs to their slope fields
* Find equilibrium solutions for autonomous equations
* Sketch a phase line
* Classify an equilibrium solution as stable, unstable, or semi-stable
* Answer questions about solution behaviors based on a phase line analysis